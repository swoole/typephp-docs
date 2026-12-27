# Ecosystem

TypePHP provides language-level support for PHP, PHP extensions, C++ and Python. Other languages can interoperate with TypePHP through the C ABI.

## Language-level support

The following examples assume a full PHP runtime. Objective-C and Objective-C++ extend C and C++ respectively on Apple platforms, so both use the C/C++ integration path.

| Ecosystem | Resources you can reuse | How to use them |
| --- | --- | --- |
| PHP | Existing application code, frameworks and Composer packages | Compile project sources or load PHP scripts with `require_once` and the Composer autoloader |
| PHP extensions | PDO, cURL, Redis and Swoole | Enable the extensions in the application's PHP runtime and call their functions and classes directly |
| [C/C++](cxx.md) | Native libraries, C++ classes and Apple frameworks such as Foundation, UIKit and AppKit through [Objective-C and Objective-C++](objective-c.md) | Declare interfaces in `.stub.php` and implement the bridge with PHPX. Use `.mm` files on Apple platforms when mixing Objective-C and C++ |
| [Python](python.md) | The Python standard library and third-party packages such as NumPy | Load `phpy` and call modules through the `Python` namespace |

## Other languages through the C ABI

The C ABI defines how functions pass arguments and return values across language boundaries. A TypePHP program can call an external library through a C++ bridge. In the other direction, a TypePHP shared library can expose a C interface to the host language.

| Language | Calling from TypePHP | Calling TypePHP from another language |
| --- | --- | --- |
| [Java](java.md) | Use JNI in C++ to start a JVM and call classes in existing JARs | Load a shared library from Java and forward native method calls to TypePHP through JNI |
| [Go](go.md) | Export C functions with cgo and include the generated header in C++ | Use cgo to call the C interface exported by the TypePHP shared library |
| [Rust](rust.md) | Export functions with `extern "C"` and declare and call them from C++ | Use Rust FFI to call the C interface exported by the TypePHP shared library |

## PHP code and Composer packages

In an existing project, you can start by compiling just the entry point and application code. ZendVM can continue to run existing PHP scripts and dependencies in `vendor`. Check [AOT compatibility](compatible.md) before adding more code to `sources`.

For example, run `composer require symfony/yaml` in the project root to install Symfony YAML from [Packagist](https://packagist.org/). Create `app.php` in the same directory to read a YAML setting.

```php
<?php
use Symfony\Component\Yaml\Yaml;

function main(): void
{
    require_once __DIR__ . '/vendor/autoload.php';
    $config = Yaml::parse('port: 8080');
    echo $config['port'], "\n"; // 8080
}
```

You can ship `vendor/` alongside the application or use [embedded-files](embedded-files.md) to include the dependencies in the executable. Keep the autoloader in both cases. If a package uses `glob()` to discover plugins, keep the plugin directory on disk or use a file manifest.

## PHP extensions

Alongside the extensions bundled with PHP, you can find third-party extensions such as Redis and Swoole on [PECL](https://pecl.php.net/). Choose builds that match the PHP version and thread safety mode of your target runtime.

For example, connecting to MySQL through PDO requires the `pdo_mysql` driver. For optional features, check `extension_loaded('pdo_mysql')` before use. Declare required modules in [project.yml](project-yml.md).

```yaml
extension-dependencies:
  - pdo_mysql
  - curl
```

With host PHP, Zend checks these dependencies when it loads the module. Install and enable the extensions in the PHP runtime your application uses. The build machine's PHP CLI and the deployed application may use different `php.ini` files. When building a private runtime with [PHP Builder](php-builder.md), you can compile supported extensions into PHP.

## Python standard library and third-party packages

With [phpy](https://github.com/swoole/phpy) enabled, you can call the CPython standard library and packages from [PyPI](https://pypi.org/). For this example, run `python3 -m pip install numpy` in the Python environment that phpy uses.

```php
<?php
use Python\numpy as np;

function main(): void
{
    $values = np\array([10, 20, 30]);
    python\print($values->sum()); // 60
}
```

Here, `$values` is a Python object. You can keep calling its methods or convert supported results to PHP values with `toValue()`. Deploy the matching phpy extension, Python runtime and packages with the application. See [Python Interop](python.md) and [Generating IDE Autocomplete](python-ide-helper.md).

## C/C++ source code and libraries

TypePHP already wraps several native libraries. For example, its [arbitrary precision types](math.md) use GMP, libmpdec and MPFR in standard builds.

You can also use PHPX to wrap your own C++ classes or a third-party library. The C++ code calls the library, and TypePHP code only needs the wrapper’s function signature. This example follows the compiler repository's [SDL2 example](https://github.com/swoole/typephp/tree/master/examples/tetris-sdl). Declare the function in `api.stub.php` and call SDL2 from `api.cpp`.

```php
<?php
function SDL_GetTicks(): int {}
```

```cpp
#include <phpx.h>
#include <SDL2/SDL.h>

php::Int php_sdl_getticks()
{
    return static_cast<php::Int>(SDL_GetTicks());
}
```

Add both files and the entry point to `sources` and set `link-libs: [SDL2]` in [project.yml](project-yml.md). If the library is installed outside the default search paths, set `include-paths` for headers and `link-paths` for libraries. TypePHP code can now call `SDL_GetTicks()` directly. For dynamic linking, the shared library must also be available at runtime.

See [C++ Interoperability](cxx.md) for more examples. Use [php::Box](box.md) to keep a C++ object alive across calls.

## Nano limitations

[Nano](nano.md) runs without ZendVM. It cannot autoload PHP source files through Composer at runtime or load ordinary PHP extensions dynamically. Include compatible source files in the build and select supported native extensions at compile time. The examples above that rely on dynamic loading require the full PHP runtime.
