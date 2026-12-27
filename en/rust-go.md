# Rust and Go

TypePHP can reuse Rust crates and Go packages through the C ABI. Rust and Go programs can also call the same TypePHP shared library. Choose an example based on which program makes the call.

| Direction | Rust | Go |
| --- | --- | --- |
| TypePHP calls a library | Build a `cdylib` and declare the `extern "C"` function in C++ | Build a `c-shared` library with cgo and include the generated header in C++ |
| A host calls TypePHP | Declare the functions from `tpdemo.h` using Rust FFI | Include `tpdemo.h` directly with cgo |

The examples target 64-bit Linux. Install C and C++ compilers and either a Rust toolchain supporting the 2024 edition or a Go toolchain with cgo enabled. Run commands from each project root. The first two examples both use `main.php`, `api.stub.php` and `bridge.cpp`, so install TypePHP with [Composer](composer.md) in separate directories for them.

## Calling Rust from TypePHP

### 1. Export a Rust function

Set the library name and source file in `Cargo.toml`. Use `cdylib` for a shared library that other languages can load. For static linking, use `staticlib` and link any required system libraries. See [Rust linkage](https://doc.rust-lang.org/reference/linkage.html).

```toml
[package]
name = "rustadd"
version = "0.1.0"
edition = "2024"

[lib]
path = "add.rs"
crate-type = ["cdylib"]
```

In `add.rs`, use `extern "C"` for the calling convention and [`#[unsafe(no_mangle)]`](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-attributes.html) to preserve the symbol name. Ensure the exported symbol is unique across linked libraries.

```rust
#[unsafe(no_mangle)]
pub extern "C" fn rust_add(a: i64, b: i64) -> i64 {
    a.wrapping_add(b)
}
```

Run `cargo build --release --jobs 1` to produce `target/release/librustadd.so`. The example uses `wrapping_add` to wrap on integer overflow.

### 2. Write the PHPX bridge for the Rust library

Declare the function in `api.stub.php`.

```php
<?php
function rust_add(int $a, int $b): int {}
```

Implement `php_rust_add()` in `bridge.cpp`. TypePHP calls this PHPX function, which calls the `rust_add()` symbol exported by the shared library.

```cpp
#include <phpx.h>
#include <stdint.h>

extern "C" int64_t rust_add(int64_t a, int64_t b);

php::Int php_rust_add(php::Int a, php::Int b)
{
    return rust_add(a, b);
}
```

Call the function in `main.php`.

```php
<?php
function main(): void
{
    echo rust_add(10, 20), "\n"; // 30
}
```

### 3. Link and run `call_rust`

Create `project.yml`. Use the library name without the `lib` prefix or `.so` suffix in `link-libs`.

```yaml
name: call_rust
mode: bin
output: call_rust
sources: [main.php, api.stub.php, bridge.cpp]
link-paths: [target/release]
link-libs: [rustadd]
```

Build and run the application. Set `LD_LIBRARY_PATH` so the loader can find the shared library at runtime.

```bash
php vendor/bin/tpc.php project.yml --job 1
LD_LIBRARY_PATH="$PWD/target/release${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" ./call_rust
```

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

### 2. Write the PHPX bridge for the Go library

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

### 3. Link and run `call_go`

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

## Calling TypePHP from Rust or Go

Follow the [C ABI guide](c-abi.md) in a fresh directory to build `libtpdemo.so`. Both hosts below can use this library and the same `tpdemo.h`. Once initialization succeeds, call `demo_add()` as often as needed and shut down the runtime after the last call. Both examples should print `30`.

### Rust

Create `host.rs` and declare the C interface in a [Rust 2024 `unsafe extern` block](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-extern.html). Match the argument and return types in `tpdemo.h`.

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

Create `host.go` next to `libtpdemo.so`. cgo expands `${SRCDIR}` to the directory containing the Go source file.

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

## Threads, memory and errors

For text or binary data, pass a pointer and length and provide a release function on the allocating side. Avoid passing Rust `String`, `Vec` or PHPX objects directly. Handle potential panics on the Rust side and return explicit error codes through the C interface. See the [Rust FFI guide](https://doc.rust-lang.org/nomicon/ffi.html).

The example uses [`runtime.LockOSThread()`](https://pkg.go.dev/runtime#LockOSThread) to keep initialization, calls and shutdown on the same OS thread. The two deferred calls run in reverse order, shutting down TypePHP before unlocking the thread. If several goroutines share one runtime, send requests through a channel to this goroutine for sequential processing.

For text and binary data, agree on buffer lengths and ownership. If data must survive a call, copy it into memory owned by the receiver to avoid retaining pointers to Go memory. See the [cgo pointer rules](https://pkg.go.dev/cmd/cgo#hdr-Passing_pointers).

Declare only the TypePHP function signature in `.stub.php`. Implement the matching `php_*` function in the [C++ bridge](cxx.md) and include the library header with `#include` or declare the external symbol with `extern "C"`.
