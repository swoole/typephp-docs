# C ABI Interoperability

The C ABI defines how functions receive arguments and return results. Start by identifying which program owns the process and which library provides the functions.

| Direction | Where to define the interface | Examples |
| --- | --- | --- |
| TypePHP calls another language | Declare the PHP function in `.stub.php` and implement `php_*` in `.cpp` to call the external library | [C#](csharp.md), [JavaScript](javascript.md), [Go](go.md), [Rust](rust.md) |
| Another language calls TypePHP | Build the application logic and C++ adapter into a shared library and give the host a C header | [C client](ecosystem.md), [C#](csharp.md), [Node.js](javascript.md), [Go](go.md), [Rust](rust.md) |

When calling an external function, put `#include` and `extern "C"` declarations in the C++ file. Prefer the library's own header so the compiler can check the signature. Set `include-paths`, `link-paths` and `link-libs` in [project.yml](project-yml.md). See [C++ Interoperability](cxx.md) for a complete walkthrough.

## Build a TypePHP shared library for a native host

On 64-bit Linux, create these four files in the root of a project with TypePHP installed through [Composer](composer.md). The C#, Node.js, Go and Rust tutorials use this same library.

### 1. Write the application function

`math.php` implements addition. The host owns the entry point, so the library needs no `main()`.

```php
<?php
function demo_add(int $a, int $b): int
{
    return $a + $b;
}
```

### 2. Define the public C interface

Distribute `tpdemo.h` to callers. The example defines the three `demo_*` functions itself. Both inputs are signed 32-bit integers, so their sum always fits in a signed 64-bit integer.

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

### 3. Connect the TypePHP runtime

Implement the public interface in `exports.cpp`. TypePHP generates the C++ entry point `php_demo_add()` for the application function. The `tpdemo` argument to the runtime macros must match the project name.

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

### 4. Build and inspect the exports

Select [shared library mode](library.md) in `project.yml`.

```yaml
name: tpdemo
mode: lib
sources: [math.php, exports.cpp]
```

```bash
php vendor/bin/tpc.php project.yml --job 1
nm -D --defined-only libtpdemo.so | grep ' demo_'
```

Look for `demo_init`, `demo_add` and `demo_shutdown`. Deploy `libtpdemo.so` with its required shared libraries. C/C++ and cgo hosts also need `tpdemo.h` at build time. TPC generates `tpdemo.stub.php` for other TypePHP projects.

## Call the library from a host

Run the [C client on the Ecosystem page](ecosystem.md) to check that the library loads and returns `30`. Follow the same sequence in your host language.

1. Call `demo_init()` once. A return value of `0` means success. Stop if initialization fails.
2. Call `demo_add()` serially on the initializing thread. For example, `demo_add(10, 20)` returns `30`.
3. Stop accepting work and wait for pending calls and callbacks to finish. Call `demo_shutdown()` once and discard outstanding handles.

| C type | C# | Rust | Go / cgo | Node-API |
| --- | --- | --- | --- | --- |
| `int32_t` | `int` | `i32` | `C.int32_t` | Validate that the `Number` is an integer in range |
| `int64_t` | `long` | `i64` | `C.int64_t` | Use `BigInt` for the full range |
| `double` | `double` | `f64` | `C.double` | `Number` |

## Strings, memory and errors

The addition example only exchanges integers. For variable-length data and operations that can fail, consider a signature like this.

```c
#include <stddef.h>
#include <stdint.h>

int process_bytes(const uint8_t *input, size_t input_len,
                  uint8_t *output, size_t capacity, size_t *written);
```

- **Input** belongs to the caller. Measure lengths in bytes. Agree on UTF-8 for text and allow zero bytes in binary data. Copy input if the receiver needs it after the call returns.
- **Output** is allocated by the caller. For example, return `0` on success or `1` for insufficient capacity. In the latter case, report the required length through `written` so the caller can resize and retry. If the library allocates memory, export a matching release function.
- **Errors** should be handled in the originating language and reported through status codes. Keep exceptions and panics inside that boundary. Represent objects with opaque handles and explicit destruction functions to avoid exposing PHPX objects or managed references.
