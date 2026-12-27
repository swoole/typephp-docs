# Rust 与 Go

TypePHP 可以通过 C ABI 复用 Rust crate 和 Go 包。反过来，Rust 和 Go 程序也能调用同一份 TypePHP 动态库。先根据调用方向选择示例。

| 调用方向 | Rust | Go |
| --- | --- | --- |
| TypePHP 调用外部库 | 构建 `cdylib`，在 C++ 中声明 `extern "C"` 函数 | 用 cgo 构建 `c-shared` 库，在 C++ 中包含生成的头文件 |
| 外部程序调用 TypePHP | 用 Rust FFI 声明 `tpdemo.h` 中的函数 | 用 cgo 直接包含 `tpdemo.h` |

示例面向 64 位 Linux。准备 C 和 C++ 编译器，以及支持 2024 Edition 的 Rust 工具链或启用 cgo 的 Go 工具链。请在各自的项目根目录执行命令。前两个示例都使用 `main.php`、`api.stub.php` 和 `bridge.cpp`，请分别在独立目录中通过 [Composer](composer.md) 安装 TypePHP。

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

### 2. 为 Rust 库编写 PHPX 桥接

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

### 3. 链接并运行 `call_rust`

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

## 从 TypePHP 调用 Go

### 1. 用 cgo 导出 Go 函数

创建 `add.go`。在 `package main` 中导入 `"C"`，紧贴函数声明写 `//export go_add`。已有的 Go 包可以在函数体内调用。

```go
package main

// #include <stdint.h>
import "C"

//export go_add
func go_add(a, b C.int64_t) C.int64_t {
	return a + b
}

func main() {}
```

将动态库和头文件生成到同一个目录。

```bash
mkdir -p native-lib
CGO_ENABLED=1 go build -p 1 -buildmode=c-shared -o native-lib/libgoadd.so add.go
```

产物为 `libgoadd.so` 和 `libgoadd.h`。桥接代码直接包含生成的头文件。需要静态归档时可使用 `c-archive`，详见 [Go 构建模式](https://pkg.go.dev/cmd/go#hdr-Build_modes)。

### 2. 为 Go 库编写 PHPX 桥接

在 `api.stub.php` 中声明函数。

```php
<?php
function go_add(int $a, int $b): int {}
```

在 `bridge.cpp` 中实现对应的 `php_go_add()`。TypePHP 调用这个 PHPX 函数，后者再调用动态库导出的 `go_add()`。

```cpp
#include <phpx.h>
#include "libgoadd.h"

php::Int php_go_add(php::Int a, php::Int b)
{
    return go_add(a, b);
}
```

在 `main.php` 中调用该函数。

```php
<?php
function main(): void
{
    echo go_add(10, 20), "\n"; // 30
}
```

### 3. 链接并运行 `call_go`

创建 `project.yml`。在 `link-libs` 中填写库名，省略 `lib` 前缀和 `.so` 后缀。

```yaml
name: call_go
mode: bin
output: call_go
sources: [main.php, api.stub.php, bridge.cpp]
include-paths: [native-lib]
link-paths: [native-lib]
link-libs: [goadd]
```

编译并运行。这里用 `LD_LIBRARY_PATH` 指定程序运行时的动态库搜索目录。

```bash
php vendor/bin/tpc.php project.yml --job 1
LD_LIBRARY_PATH="$PWD/native-lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" ./call_go
```

## 从 Rust 或 Go 调用 TypePHP

在新目录中按 [C ABI 互操作指南](c-abi.md) 构建 `libtpdemo.so`。下面两个宿主程序可以共用这个动态库和 `tpdemo.h`。初始化成功后可多次调用 `demo_add()`，最后一次调用结束后再关闭运行时。两个示例的预期输出均为 `30`。

### Rust

创建 `host.rs`，用 [Rust 2024 的 `unsafe extern` 声明](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-extern.html)描述 C 接口。参数和返回类型必须与 `tpdemo.h` 一致。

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

### Go

在 `libtpdemo.so` 所在目录创建 `host.go`。`${SRCDIR}` 会由 cgo 展开为 Go 源文件所在的目录。

```go
package main

/*
#cgo LDFLAGS: -L${SRCDIR} -ltpdemo
#include "tpdemo.h"
*/
import "C"

import (
	"fmt"
	"runtime"
)

func main() {
	runtime.LockOSThread()
	defer runtime.UnlockOSThread()

	if C.demo_init() != 0 {
		panic("TypePHP initialization failed")
	}
	defer C.demo_shutdown()
	fmt.Println(int64(C.demo_add(10, 20)))
}
```

```bash
CGO_ENABLED=1 go build -p 1 -o go_host host.go
LD_LIBRARY_PATH="$PWD${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" ./go_host
```

## 线程、内存和错误处理

传递文本或二进制数据时，可以约定使用指针和长度，并由分配内存的一方提供释放函数。避免直接传递 Rust `String`、`Vec` 或 PHPX 对象。请在 Rust 内部处理可能发生的 panic，在 C 接口上返回明确的错误码。详见 [Rust FFI 指南](https://doc.rust-lang.org/nomicon/ffi.html)。

示例使用 [`runtime.LockOSThread()`](https://pkg.go.dev/runtime#LockOSThread) 将初始化、调用和关闭固定到同一个操作系统线程。两个 `defer` 按逆序执行，先关闭 TypePHP 再解除线程绑定。多个 goroutine 需要使用同一个运行时时，可以通过 channel 把请求交给这个 goroutine 串行处理。

传递文本或二进制数据时，先约定缓冲区长度和释放方式。跨调用保留数据时，可以将其复制到接收方管理的内存，避免长时间持有 Go 内存指针。具体限制见 [cgo 指针传递规则](https://pkg.go.dev/cmd/cgo#hdr-Passing_pointers)。

在 `.stub.php` 中只声明 TypePHP 调用的函数签名。在 [C++ 桥接文件](cxx.md)中实现对应的 `php_*` 函数，并通过 `#include` 引入库的头文件，或用 `extern "C"` 声明外部符号。
