# C++ Interoperability

To check whether text fits a byte limit, start with a function that takes two integers. Then store the limit in an object. The first two examples expose ordinary PHP functions and classes through Zend. The next two use `#[Native]` for direct calls to C++.

## 1. Zend Functions

Create a `mixed/` directory with the following three files. Start with the PHP caller. `fitsBytes(7)` uses the default limit of 16, while `fitsBytes(7, 5)` sets the limit to 5.

**`mixed/main.php`**

```php
<?php
function main(): void
{
    var_dump(fitsBytes(7));    // bool(true)
    var_dump(fitsBytes(7, 5)); // bool(false)
}
```

**`mixed/api.stub.php`** declares the name, parameters and return type. Leave the body empty and specify the default value here only.

```php
<?php
function fitsBytes(int $size, int $limit = 16): bool {}
```

**`mixed/api.cpp`** implements the check. When calling a C function, include its header or declare it with `extern "C"` in this file. Lowercase the PHP function name and prefix it with `php_`. Both calls pass two integers to C++.

```cpp
#include <phpx.h>

php::Bool php_fitsbytes(php::Int size, php::Int limit)
{
    return size <= limit;
}
```

Run this command from the parent of `mixed/`. TPC reads the stub, compiles the PHP and C++ sources, links the program and runs it.

```bash
tpc mixed --output mixed-app --job 1 --run
```

Reuse these files and the same command for the next steps. Insert PHP calls inside `main()`, append declarations to `api.stub.php` and append implementations to `api.cpp`.

## 2. Zend Classes

To check several strings against one limit, store it in an ordinary PHP object. The `ByteLimit` constructor sets a property. The `allows()` method reads it and reuses the check from step 1.

```php
$limit = new ByteLimit(10);
var_dump($limit->allows(7));  // bool(true)
$limit->maxBytes = 5;
var_dump($limit->allows(7));  // bool(false)
```

Declare the property and methods in `api.stub.php`. The stub can also declare constants, static properties and static methods.

```php
class ByteLimit
{
    public int $maxBytes = 0;

    public function __construct(int $limit) {}
    public function allows(int $size): bool {}
}
```

In `api.cpp`, join the lowercase class and method names with two underscores. The name `__construct` already starts with two underscores, giving four after `bytelimit`. The first argument of each instance method, `php::Object &this_`, represents PHP’s `$this`.

```cpp
void php_bytelimit____construct(php::Object &this_, php::Int limit)
{
    this_.setProperty(php::Str("maxBytes", 8), limit);
}

php::Bool php_bytelimit__allows(php::Object &this_, php::Int size)
{
    auto limit = this_.getProperty(php::Str("maxBytes", 8)).toInt();
    return php_fitsbytes(size, limit);
}
```

The second argument of `php::Str("maxBytes", 8)` is the byte length of the property name. `setProperty()` and `getProperty()` access the same property that the PHP caller updates.

## 3. Native Functions

If only compiled TypePHP code calls a function, you can declare it as a [native function](native-class.md). Keep the first function and add `nativeFitsBytes()` to compare the two side by side.

```php
var_dump(nativeFitsBytes(7));    // bool(true)
var_dump(nativeFitsBytes(7, 5)); // bool(false)
```

Apply `#[Native]` to the named function in `api.stub.php`. Leave `main()` unannotated because it initializes the Zend call stack.

```php
#[Native]
function nativeFitsBytes(int $size, int $limit = 16): bool {}
```

In `api.cpp`, the function name and scalar types follow the same mapping as in step 1.

```cpp
php::Bool php_nativefitsbytes(php::Int size, php::Int limit)
{
    return size <= limit;
}
```

TPC can call both functions directly. Only `fitsBytes()` also has a Zend wrapper. `function_exists('nativeFitsBytes')` returns `false`. Use the Zend function from step 1 if a PHP framework needs to invoke the function by name.

## 4. Native Classes

### Start with an ordinary native property

Store the limit from step 2 in an integer property on a [native class](native-class.md). Callers still use `new` and `->`.

```php
$nativeLimit = new NativeLimit();
$nativeLimit->maxBytes = 5;
var_dump($nativeLimit->allows(7)); // bool(false)
```

Mark the class in `api.stub.php`. The attribute covers both instance and static methods.

```php
#[Native]
class NativeLimit
{
    public int $maxBytes = 16;

    public function allows(int $size): bool {}
}
```

TPC generates `php_nativelimit.h` for this class. Include it in `api.cpp` and implement the C++ member function declared in the header. The method reads `maxBytes` directly, avoiding the property lookup from step 2.

```cpp
#include <php_nativelimit.h>

php::Bool php_nativelimit::allows(php::Int size)
{
    return size <= maxBytes;
}
```

This class has ordinary properties and methods implemented in C++. It follows the usual native inheritance and cloning rules. TPC generates only a header for this class.

### Store text in a C++ native class

Let `Label` own its text. The instance method `length()` returns its byte length, the static method `maxBytes()` supplies the limit, and the native function `labelFits()` checks a label object.

The following three files also work as a standalone example. Use a fresh `mixed/` directory. If you continue the previous project, append only the new declarations and definitions, and insert the calls inside the existing `main()`. Omit the extra `<?php` tags and the second `main()` declaration.

**`mixed/main.php`**

```php
<?php
function main(): void
{
    $label = new Label();
    echo $label->length(), "\n";  // 7
    echo Label::maxBytes(), "\n"; // 16
    var_dump(labelFits($label));  // bool(true)
}
```

**`mixed/api.stub.php`** uses `#[CxxInclude]` to include a header. `#[CxxType]` specifies a field managed by C++. Omit the PHP type on that field. PHP cannot read or write it directly.

```php
<?php
#[CxxInclude(["<string>"])]
class Label
{
    #[CxxType("std::string")]
    private $text = "TypePHP";

    public function length(): int {}
    public static function maxBytes(): int {}
}

#[Native]
function labelFits(Label $label): bool {}
```

**`mixed/api.cpp`** includes the generated `php_label.h`. A C++ native class needs a default constructor definition even when the stub omits `__construct`. Omit `static` when defining a static method outside the class.

```cpp
#include <php_label.h>

php_label::php_label() = default;

php::Int php_label::length()
{
    return static_cast<php::Int>(text.size());
}

php::Int php_label::maxbytes()
{
    return 16;
}

php::Bool php_labelfits(php_label *label)
{
    return label->length() <= php_label::maxbytes();
}
```

Run the command from step 1 in the parent of `mixed/`. `std::string::size()` counts bytes, so `TypePHP` takes 7 bytes and fits the 16-byte limit. The `php_label *` passed to `php_labelfits()` points to the original object. The native GC owns it. Never `delete` it.

### C++ bases and resource management

In `.stub.php`, either `#[CxxInclude]` or `#[CxxExtends]` on a class implies `#[Native]`. An explicit `#[Native]` is still valid. With `#[CxxInclude]` alone, ordinary native inheritance and cloning rules apply. A `#[CxxType]` field or `#[CxxExtends]` selects the C++ native class model. A C++ native class is implicitly `final` and cannot be cloned. TPC also generates a `.gc.cc` file for the garbage collector.

Use `#[CxxInclude(["reader.h"])]` for a header next to the stub and `#[CxxExtends("lib::Reader")]` to publicly inherit from one C++ base. Initialize the base in the constructor initializer list and declare the methods PHP needs in the stub.

Let C++ fields release their own resources. The GC cannot trace native object pointers hidden in C++ fields or bases. Use an ordinary native property with an explicit PHP type to hold another native object. Expose a `close()` method when a file or connection needs prompt cleanup.

### Returning a container of native objects

In the `Label` example, insert the following calls in `main()` after creating `$label`. The copy still contains the original object after you clear the first map.

```php
$items = std::map<string, Label>();
$items['name'] = $label;
$copy = copyLabels($items);
$items->clear();
var_dump($copy['name'] === $label); // bool(true)
```

Declare the full parameter and return types in `api.stub.php`.

```php
#[Native]
function copyLabels(std::map<string, Label> $items): std::map<string, Label> {}
```

In `api.cpp`, the caller passes a result container registered as a GC root as the first argument. The C++ return type is therefore `void`.

```cpp
void php_copylabels(php::StdMap<php::Str, php_label *> &result,
                    php::StdMap<php::Str, php_label *> &items)
{
    result = items;
}
```

PHP receives a map by value. `result = items` copies the entries and preserves object identity. Both references are valid only during the call. Instance and static methods follow the same convention.

## Type and naming reference

### PHP and C++ types

| PHP type   | C++ type        |
| -------- | ------------- |
| int      | php::Int      |
| bool     | php::Bool     |
| array    | php::Array    |
| mixed    | php::Var      |
| float    | php::Float    |
| string   | php::Str      |
| object   | php::Object   |
| resource | php::Resource |
| void     | void          |

In C++, `using namespace php;` lets you omit `php::`. Use the table for scalar types. A native object uses a pointer to its concrete class, such as `php_label *` for `Label`.

### Namespaces

Join namespace components with double underscores. For example, `Foo\Bar\baz()` maps to `php_foo__bar__baz()`. Check the generated declarations for exact names.

## Calling PHP from C++

### Calling a compiled function directly

Given the following PHP function, include the target's generated declarations to call it directly from C++.

```php
function doubleSize(int $size): int
{
    return $size * 2;
}
```

For a target named `mixed-app`, the combined declaration header is `php_mixed_app_all_decl.h`. Put the call inside a C++ function.

```cpp
#include <php_mixed_app_all_decl.h>

php::Int doubledLimit()
{
    return php_doublesize(16);
}
```

### Calling built-in and dynamic functions

Use PHPX to call built-in PHP functions. `php::call()` looks up a function by name in ZendVM and works with built-ins and registered user functions. Native functions have no Zend wrappers. Call them directly using their C++ names.

```cpp
php::call("var_dump", {php::Int(7)});
```

## FFI

Compiled programs can use the PHP `FFI` extension, but the extension capability must be enabled in the runtime environment, for example by setting in `php.ini`:

```ini
ffi.enable=1
```

Objects such as `FFI::cdef()`, `FFI::new()`, and `FFI\CData` are still managed by the PHP FFI extension at runtime. The TypePHP compiler does not translate FFI calls directly into C/C++ static calls, so this kind of code mainly follows the runtime semantics of ZendPHP and the FFI extension itself.

Suggestions:

- FFI header files and dynamic library paths should be configured per the runtime environment, avoiding absolute paths that depend on the build machine.
- Reading `FFI\CData` array elements as rvalues should keep ordinary read semantics; writable access is triggered only when they are written as lvalues.
- For performance-sensitive interfaces with a fixed ABI, prefer the `.stub.php` + C++ implementation approach to avoid runtime FFI parsing and dynamic call overhead.

## Native projects with project.xml

To build a [Nano](nano.md) program from PHP, C and C++ sources, pass `project.xml` directly to the compiler. The PHP process running the compiler requires `ext-dom`. PHP sources follow the Nano runtime restrictions.

For example, place an entry point in `main.php` and helper functions in `helper.c` alongside this `project.xml`.

```xml
<project mode="native" name="demo">
  <target>native</target>
  <build-type>release</build-type>
  <sources>
    <source>main.php</source>
    <source>helper.c</source>
  </sources>
  <output>demo</output>
</project>
```

```shell
php vendor/bin/tpc.php project.xml --build-dir build/demo --run
```

- The root must be `<project mode="native">`. Provide at least one existing `<source>` relative to the XML file. Accepted extensions are `.php`, `.c`, `.cc`, `.cpp` and `.cxx`. Omit the `helper.c` line for a PHP-only project.
- Set `target` to `native` (default) or `wasip2` and `build-type` to `release` (default) or `debug`. The `compiler` and `c-compiler` elements select the C++ and C compilers respectively.
- The default `build-dir` is `build/native-<target>`. Relative `output` paths start in the build directory. The example produces `build/demo/demo`.
- Put the XML path first. This entry point accepts one project file and supports `--build-dir`, `--proxy` and `--run` (`-r`). Running a `wasip2` artifact requires Wasmtime. Other options for YAML builds are rejected.
