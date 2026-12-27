# Go

要在 TypePHP 中复用 Go 包，可以用 cgo 将函数导出为 C 接口，再用 PHPX 封装。反过来，Go 程序也可以通过 cgo 调用 TypePHP 动态库。

下面两个示例相互独立，均以 64 位 Linux 为例。请为每个示例准备一个已通过 [Composer](composer.md) 安装 TypePHP 的项目，在项目根目录操作。Go 示例需要启用 cgo，并安装 C 和 C++ 编译器。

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

### 2. 编写 TypePHP 接口和 C++ 桥接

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

### 3. 链接并运行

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

## 从 Go 调用 TypePHP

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

### 2. 用 cgo 调用动态库

在 `libtpdemo.so` 所在目录创建 `host.go`。`${SRCDIR}` 会由 cgo 展开为 Go 源文件所在的目录。

```go
package main

/*
#cgo LDFLAGS: -L${SRCDIR} -ltpdemo
#include <stdint.h>
int demo_init(void);
int64_t demo_add(int32_t a, int32_t b);
void demo_shutdown(void);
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

示例预期输出 `30`。宿主在第一次调用前初始化运行时，初始化成功后可多次调用 `demo_add()`，最后一次调用结束后再关闭运行时。

## 线程和内存管理

示例使用 [`runtime.LockOSThread()`](https://pkg.go.dev/runtime#LockOSThread) 将初始化、调用和关闭固定到同一个操作系统线程。两个 `defer` 按逆序执行，先关闭 TypePHP 再解除线程绑定。多个 goroutine 需要使用同一个运行时时，可以通过 channel 把请求交给这个 goroutine 串行处理。

传递文本或二进制数据时，先约定缓冲区长度和释放方式。跨调用保留数据时，可以将其复制到接收方管理的内存，避免长时间持有 Go 内存指针。具体限制见 [cgo 指针传递规则](https://pkg.go.dev/cmd/cgo#hdr-Passing_pointers)。

在 `.stub.php` 中只声明 TypePHP 调用的函数签名。在 [C++ 桥接文件](cxx.md)中实现对应的 `php_*` 函数，并通过 `#include` 引入库的头文件，或用 `extern "C"` 声明外部符号。
