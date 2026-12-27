# Rust

要在 TypePHP 中复用 Rust crate，可以把需要的函数导出为 C 接口，再用 PHPX 封装。反过来，Rust 程序也可以通过 FFI 调用 TypePHP 动态库。

下面两个示例相互独立，均以 64 位 Linux 为例。请为每个示例准备一个已通过 [Composer](composer.md) 安装 TypePHP 的项目，在项目根目录操作。Rust 示例使用支持 2024 Edition 的工具链。

## 从 TypePHP 调用 Rust

### 1. 导出 Rust 函数

在 `Cargo.toml` 中指定库名和源码文件。`cdylib` 生成可供其他语言加载的动态库。若要静态链接，可以选择 `staticlib` 并按需链接系统库。详见 [Rust 链接方式](https://doc.rust-lang.org/reference/linkage.html)。

```toml
[package]
name = "rustadd"
version = "0.1.0"
edition = "2024"

[lib]
path = "add.rs"
crate-type = ["cdylib"]
```

在 `add.rs` 中用 `extern "C"` 指定调用约定，用 [`#[unsafe(no_mangle)]`](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-attributes.html) 保留符号名。确保导出符号在链接范围内唯一。

```rust
#[unsafe(no_mangle)]
pub extern "C" fn rust_add(a: i64, b: i64) -> i64 {
    a.wrapping_add(b)
}
```

执行 `cargo build --release --jobs 1`，生成 `target/release/librustadd.so`。这里用 `wrapping_add` 明确定义整数溢出时的回绕行为。

### 2. 编写 TypePHP 接口和 C++ 桥接

在 `api.stub.php` 中声明函数。

```php
<?php
function rust_add(int $a, int $b): int {}
```

在 `bridge.cpp` 中实现对应的 `php_rust_add()`。TypePHP 调用这个 PHPX 函数，后者再调用动态库导出的 `rust_add()`。

```cpp
#include <phpx.h>
#include <stdint.h>

extern "C" int64_t rust_add(int64_t a, int64_t b);

php::Int php_rust_add(php::Int a, php::Int b)
{
    return rust_add(a, b);
}
```

在 `main.php` 中调用该函数。

```php
<?php
function main(): void
{
    echo rust_add(10, 20), "\n"; // 30
}
```

### 3. 链接并运行

创建 `project.yml`。在 `link-libs` 中填写库名，省略 `lib` 前缀和 `.so` 后缀。

```yaml
name: call_rust
mode: bin
output: call_rust
sources: [main.php, api.stub.php, bridge.cpp]
link-paths: [target/release]
link-libs: [rustadd]
```

编译并运行。这里用 `LD_LIBRARY_PATH` 指定程序运行时的动态库搜索目录。

```bash
php vendor/bin/tpc.php project.yml --job 1
LD_LIBRARY_PATH="$PWD/target/release${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" ./call_rust
```

## 从 Rust 调用 TypePHP

### 1. 导出 TypePHP 动态库

在第二个项目中创建 `math.php`。库由宿主调用，无需 `main()`。

```php
<?php
function demo_add(int $a, int $b): int
{
    return $a + $b;
}
```

创建 `exports.cpp`，用 C ABI 导出初始化、加法和关闭函数。两个输入限定为 32 位有符号整数，和可以放入 64 位整数。宏中的 `tpdemo` 必须与项目名一致。

```cpp
#include <phpx.h>
#include <typephp_runtime.h>
#include <stdint.h>

TYPEPHP_RUNTIME_INIT_FUNCTION(tpdemo);
TYPEPHP_RUNTIME_SHUTDOWN_FUNCTION(tpdemo);
extern php::Int php_demo_add(php::Int a, php::Int b);

#define DEMO_API extern "C" __attribute__((visibility("default")))

DEMO_API int demo_init()
{
    static char name[] = "tpdemo";
    static char *argv[] = {name, nullptr};
    return TYPEPHP_RUNTIME_INIT(tpdemo)(1, argv);
}

DEMO_API int64_t demo_add(int32_t a, int32_t b)
{
    return php_demo_add(a, b);
}

DEMO_API void demo_shutdown()
{
    TYPEPHP_RUNTIME_SHUTDOWN(tpdemo)();
}
```

在 `project.yml` 中选择[动态库模式](library.md)。

```yaml
name: tpdemo
mode: lib
sources: [math.php, exports.cpp]
```

运行 `php vendor/bin/tpc.php project.yml --job 1`，生成 `libtpdemo.so`。宿主通过上面三个 C 函数调用该库。

### 2. 用 Rust FFI 调用动态库

创建 `host.rs`，用 [Rust 2024 的 `unsafe extern` 声明](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-extern.html)描述 C 接口。参数和返回类型必须与 `exports.cpp` 一致。

```rust
use std::ffi::c_int;

#[link(name = "tpdemo")]
unsafe extern "C" {
    fn demo_init() -> c_int;
    fn demo_add(a: i32, b: i32) -> i64;
    fn demo_shutdown();
}

fn main() {
    unsafe {
        if demo_init() != 0 {
            eprintln!("TypePHP initialization failed");
            std::process::exit(1);
        }
        let sum = demo_add(10, 20);
        demo_shutdown();
        println!("{sum}");
    }
}
```

```bash
rustc --edition 2024 -C codegen-units=1 host.rs -L native=. -o rust_host
LD_LIBRARY_PATH="$PWD${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" ./rust_host
```

示例预期输出 `30`。宿主在第一次调用前初始化运行时，初始化成功后可多次调用 `demo_add()`，最后一次调用结束后再关闭运行时。

## 接口设计

传递文本或二进制数据时，可以约定使用指针和长度，并由分配内存的一方提供释放函数。避免直接传递 Rust `String`、`Vec` 或 PHPX 对象。请在 Rust 内部处理可能发生的 panic，在 C 接口上返回明确的错误码。详见 [Rust FFI 指南](https://doc.rust-lang.org/nomicon/ffi.html)。

在 `.stub.php` 中只声明 TypePHP 调用的函数签名。在 [C++ 桥接文件](cxx.md)中实现对应的 `php_*` 函数，并通过 `#include` 引入库的头文件，或用 `extern "C"` 声明外部符号。
