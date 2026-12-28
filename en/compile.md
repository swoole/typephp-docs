# Compiling Projects

It is recommended to use the binary compiler produced by TypePHP's self-hosting build:

```text
./tpc
```

Basic format:

```bash
./tpc <PHP file, directory, or project.yml> [options]
```

If the directory containing the binary is already in `PATH`, you can also use `tpc` directly. For the Composer installation method, see [Composer Installation](composer.md).

Compile AOT sources that use [generic syntax](generics.md) or [async primitives](async.md) with `tpc`. The standard PHP parser used by `php` and `php -l` cannot parse these extensions. Async programs require a `bin` build with Embed SAPI and Swoole 6.3.0 or later in the target runtime.

## Single-file compilation

With the default Embed SAPI, the PHP file must provide a global `main()` entry point:

```php
<?php

function main(): void
{
    echo "Hello TypePHP\n";
}
```

Compile:

```bash
./tpc hello.php
```

By default, an executable named after the entry file is generated:

```bash
./hello
```

Specify the optimization level and output path:

```bash
./tpc hello.php -O2 -o build/hello
```

If a Nano or php-builder executable is too large, see
[reducing executable size](reduce-binary-size.md). The guide covers stripping
Linux/macOS release binaries and excluding development Composer packages
before embedding `vendor`.

See [environment variables](environment-variables.md) for PHP/PHPX paths,
`PHPRC`, runtime library paths, and platform toolchain settings.

Compile and run immediately:

```bash
./tpc hello.php -O2 --run
```

## Compiling a directory

When a directory is passed, the compiler recursively scans the PHP files within it:

```bash
./tpc src/ -O2 -o app
```

Directory mode suits projects with a simple structure. Use `project.yml` when you need precise control over sources, ignored files, C++ source files, and linking options.

## Using project.yml

```yaml
name: my-app
version: 1.0.0

sources:
  - src
  - main.php

ignore:
  - src/DevelopmentOnly.php

build-dir: build
```

Run:

```bash
./tpc project.yml -O2
```

The configuration file path can use any filename as long as the extension is `.yml` or `.yaml`. Relative paths are resolved relative to the directory containing the configuration file.

See [project.yml Configuration](project-yml.md) for the full set of fields.

## Build modes

The default `bin` mode generates an executable program:

```bash
./tpc project.yml -m bin
```

`lib` mode generates a dynamic library that can be linked by other TypePHP projects:

```bash
./tpc project.yml -m lib
```

See [TypePHP Dynamic Libraries](library.md) for the full steps to create, publish, and reference dynamic libraries.

`ext` mode generates a PHP extension:

```bash
./tpc extension.yml -m ext -o my_extension
```

When an extension depends on other PHP modules such as `pdo_mysql` or `curl`, you can use `extension-dependencies` (abbreviated `ext-deps`) in YAML to write the required dependencies into the Zend module metadata. The two configuration names cannot appear at the same time. This configuration does not auto-load extensions, and is different from the `link-libs` of native libraries; see [project.yml: PHP Extension Dependencies](project-yml.md#php-extension-dependencies) for the full configuration and deployment order.

`mode` describes only the artifact type. A `bin` build independently selects
`embed`, `cli`, or `fpm` through `sapi`, and `php-builder` can build a private
static runtime from php-src without depending on the host PHP runtime. The
default `sapi: embed` may still link the host `libphp`; CLI and FPM always require
`php-builder`. See [PHP Builder and SAPI Targets](php-builder.md) for entry
scripts, multi-target outputs, extension collection, and runtime caching.

Use `--nano` to produce a native executable or shared library that does not
depend on `libphp` and does not contain the Zend VM. Nano adds the PHP Nano and
PHPX C/C++ sources directly to the application build. It supports `mode: bin`
and `mode: lib`, but not `mode: ext`. See [Nano Native Compilation](nano.md) for
installation, library lifecycle, platform differences, and the capability
boundary.

If your project uses only part of a framework, pass `--tree-shaking` on a regular
`bin` build with the `embed` SAPI alone. The compiler follows dependencies from
the global `main()` function and skips unreachable PHP files. See
[file-level tree shaking](tree-shaking.md).

## Inspecting the generated code

`--dry` only generates the C++ files without invoking the C++ compiler and linker:

```bash
./tpc project.yml --dry
```

The output directory defaults to the project's `build`, but can be specified:

```bash
./tpc project.yml --dry --build-dir /tmp/typephp-build
```

## Common commands

```bash
# View help and version
./tpc --help
./tpc --version

# Release build
./tpc project.yml -O2 -j8

# Debug build
./tpc project.yml --debug

# Force recompilation, ignoring the cache
./tpc project.yml --force

# Generate and run immediately
./tpc project.yml --run
```

See [Command-line Options](options.md) for all options.
