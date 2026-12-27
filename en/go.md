# Go

To reuse a Go package in TypePHP, export the functions you need through a C interface with cgo and wrap them with PHPX. A Go program can also use cgo to call a TypePHP shared library.

The two examples are independent and target 64-bit Linux. For each example, start in the root of a separate project with TypePHP installed through [Composer](composer.md). Enable cgo and install C and C++ compilers.

## Calling Go from TypePHP

### 1. Export a Go function with cgo

Create `add.go`. Import `"C"` in `package main` and put `//export go_add` immediately above the function declaration. The function body can call an existing Go package.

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

Generate the shared library and header in the same directory.

```bash
mkdir -p native-lib
CGO_ENABLED=1 go build -p 1 -buildmode=c-shared -o native-lib/libgoadd.so add.go
```

This produces `libgoadd.so` and `libgoadd.h`. Include the generated header in the bridge. For a static archive, use `c-archive`. See [Go build modes](https://pkg.go.dev/cmd/go#hdr-Build_modes).

### 2. Write the TypePHP interface and C++ bridge

Declare the function in `api.stub.php`.

```php
<?php
function go_add(int $a, int $b): int {}
```

Implement `php_go_add()` in `bridge.cpp`. TypePHP calls this PHPX function, which calls the `go_add()` symbol exported by the shared library.

```cpp
#include <phpx.h>
#include "libgoadd.h"

php::Int php_go_add(php::Int a, php::Int b)
{
    return go_add(a, b);
}
```

Call the function in `main.php`.

```php
<?php
function main(): void
{
    echo go_add(10, 20), "\n"; // 30
}
```

### 3. Link and run

Create `project.yml`. Use the library name without the `lib` prefix or `.so` suffix in `link-libs`.

```yaml
name: call_go
mode: bin
output: call_go
sources: [main.php, api.stub.php, bridge.cpp]
include-paths: [native-lib]
link-paths: [native-lib]
link-libs: [goadd]
```

Build and run the application. Set `LD_LIBRARY_PATH` so the loader can find the shared library at runtime.

```bash
php vendor/bin/tpc.php project.yml --job 1
LD_LIBRARY_PATH="$PWD/native-lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" ./call_go
```

## Calling TypePHP from Go

### 1. Export a TypePHP shared library

Create `math.php` in the second project. The host calls the library, so it needs no `main()` function.

```php
<?php
function demo_add(int $a, int $b): int
{
    return $a + $b;
}
```

Create `exports.cpp` to expose startup, addition and shutdown through the C ABI. Two signed 32-bit inputs have a sum that fits in a 64-bit integer. The `tpdemo` argument to the runtime macros must match the project name.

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

Select [shared library mode](library.md) in `project.yml`.

```yaml
name: tpdemo
mode: lib
sources: [math.php, exports.cpp]
```

Run `php vendor/bin/tpc.php project.yml --job 1` to build `libtpdemo.so`. The host calls the library through the three C functions above.

### 2. Call the library with cgo

Create `host.go` next to `libtpdemo.so`. cgo expands `${SRCDIR}` to the directory containing the Go source file.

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

The expected output is `30`. Initialize the runtime before the first call. After successful initialization, you can call `demo_add()` repeatedly. Shut down the runtime after the last call.

## Threads and memory

The example uses [`runtime.LockOSThread()`](https://pkg.go.dev/runtime#LockOSThread) to keep initialization, calls and shutdown on the same OS thread. The two deferred calls run in reverse order, shutting down TypePHP before unlocking the thread. If several goroutines share one runtime, send requests through a channel to this goroutine for sequential processing.

For text and binary data, agree on buffer lengths and ownership. If data must survive a call, copy it into memory owned by the receiver to avoid retaining pointers to Go memory. See the [cgo pointer rules](https://pkg.go.dev/cmd/cgo#hdr-Passing_pointers).

Declare only the TypePHP function signature in `.stub.php`. Implement the matching `php_*` function in the [C++ bridge](cxx.md) and include the library header with `#include` or declare the external symbol with `extern "C"`.
