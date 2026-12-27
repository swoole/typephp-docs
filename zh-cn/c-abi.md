# C ABI 互操作指南

C ABI 规定函数如何传参和返回结果。要把已有库接入 TypePHP，先确定由谁启动进程、谁提供函数。

| 调用方向 | 接口放在哪里 | 示例 |
| --- | --- | --- |
| TypePHP 调用其他语言 | 在 `.stub.php` 中声明 PHP 函数，在 `.cpp` 中实现 `php_*` 并调用外部库 | [C#](csharp.md)、[JavaScript](javascript.md)、[Go](go.md)、[Rust](rust.md) |
| 其他语言调用 TypePHP | 将业务代码和 C++ 适配层编译为动态库，向宿主提供 C 头文件 | [C 客户端](ecosystem.md)、[C#](csharp.md)、[Node.js](javascript.md)、[Go](go.md)、[Rust](rust.md) |

调用外部函数时，把 `#include` 和 `extern "C"` 声明写在 C++ 文件里。优先使用库提供的头文件，这样编译器能检查函数签名。用 [project.yml](project-yml.md) 的 `include-paths`、`link-paths` 和 `link-libs` 指定头文件、库目录和库名。完整流程见 [C++ 互操作性](cxx.md)。

## 构建供其他语言调用的 TypePHP 动态库

以下示例面向 64 位 Linux。请在已通过 [Composer](composer.md) 安装 TypePHP 的项目根目录创建下面四个文件。C#、Node.js、Go 和 Rust 教程共用这份库。

### 1. 编写业务函数

`math.php` 实现加法。宿主负责启动程序，库中无需定义 `main()`。

```php
<?php
function demo_add(int $a, int $b): int
{
    return $a + $b;
}
```

### 2. 定义公共 C 接口

`tpdemo.h` 是交给宿主的头文件。这三个 `demo_*` 函数由示例自行定义。输入限定为两个有符号 32 位整数，和一定能放进有符号 64 位整数。

```c
#pragma once
#include <stdint.h>

#ifdef __cplusplus
extern "C" {
#endif

int demo_init(void);
int64_t demo_add(int32_t a, int32_t b);
void demo_shutdown(void);

#ifdef __cplusplus
}
#endif
```

### 3. 连接 TypePHP 运行时

在 `exports.cpp` 中实现公共接口。`php_demo_add()` 是 TypePHP 为业务函数生成的 C++ 入口。宏里的 `tpdemo` 必须与项目名相同。

```cpp
#include "tpdemo.h"
#include <phpx.h>
#include <typephp_runtime.h>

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

### 4. 编译并检查导出符号

在 `project.yml` 中选择[动态库模式](library.md)。

```yaml
name: tpdemo
mode: lib
sources: [math.php, exports.cpp]
```

```bash
php vendor/bin/tpc.php project.yml --job 1
nm -D --defined-only libtpdemo.so | grep ' demo_'
```

应能看到 `demo_init`、`demo_add` 和 `demo_shutdown`。部署时提供 `libtpdemo.so` 及其依赖的共享库。C/C++ 和 cgo 宿主在编译时还需要 `tpdemo.h`。TPC 生成的 `tpdemo.stub.php` 供其他 TypePHP 项目使用。

## 宿主如何调用

可以先运行[生态系统页面中的通用 C 示例](ecosystem.md)，确认动态库能加载且加法结果为 `30`。换用其他语言时，遵循相同的调用顺序。

1. 调用 `demo_init()` 一次。返回 `0` 表示成功，失败时停止调用。
2. 在初始化线程上串行调用 `demo_add()`。例如 `demo_add(10, 20)` 返回 `30`。
3. 停止接收新请求，等已有调用和回调结束，再调用一次 `demo_shutdown()`。关闭后不要继续使用旧句柄。

| C 类型 | C# | Rust | Go / cgo | Node-API |
| --- | --- | --- | --- | --- |
| `int32_t` | `int` | `i32` | `C.int32_t` | 先检查 `Number` 是范围内的整数 |
| `int64_t` | `long` | `i64` | `C.int64_t` | 完整范围使用 `BigInt` |
| `double` | `double` | `f64` | `C.double` | `Number` |

## 字符串、内存和错误处理

加法示例只传递整数。实际项目可以用下列接口约定处理可变长度数据和失败情况。

```c
#include <stddef.h>
#include <stdint.h>

int process_bytes(const uint8_t *input, size_t input_len,
                  uint8_t *output, size_t capacity, size_t *written);
```

- **输入**由调用方持有，长度按字节计算。文本双方约定 UTF-8，二进制数据允许包含零字节。函数返回后仍需使用输入时，接收方先复制数据。
- **输出**由调用方分配。可以约定 `0` 表示成功、`1` 表示容量不足。后者通过 `written` 返回所需长度，调用方扩容后重试。若改由库分配内存，应同时导出配套的释放函数。
- **错误**在各自语言内部处理，跨 C 接口传递状态码。不要让异常或 panic 穿过调用边界。若需要返回对象，使用带有明确销毁操作的不透明句柄，避免直接暴露 PHPX 对象或托管引用。
