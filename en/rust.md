# Rust

To reuse a Rust crate in TypePHP, export the functions you need through a C interface and wrap them with PHPX. A Rust program can also call a TypePHP shared library through FFI.

The two examples are independent and target 64-bit Linux. For each example, start in the root of a separate project with TypePHP installed through [Composer](composer.md). Use a Rust toolchain with support for the 2024 edition.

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

### 2. Write the TypePHP interface and C++ bridge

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

### 3. Link and run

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

## Calling TypePHP from Rust

In the second project, follow the [C ABI guide](c-abi.md) to build `libtpdemo.so`. This example uses the three functions declared in the accompanying `tpdemo.h`.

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

The expected output is `30`. Initialize the runtime before the first call. After successful initialization, you can call `demo_add()` repeatedly. Shut down the runtime after the last call.

## Interface design

For text or binary data, pass a pointer and length and provide a release function on the allocating side. Avoid passing Rust `String`, `Vec` or PHPX objects directly. Handle potential panics on the Rust side and return explicit error codes through the C interface. See the [Rust FFI guide](https://doc.rust-lang.org/nomicon/ffi.html).

Declare only the TypePHP function signature in `.stub.php`. Implement the matching `php_*` function in the [C++ bridge](cxx.md) and include the library header with `#include` or declare the external symbol with `extern "C"`.
