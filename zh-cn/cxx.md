# C++ 互操作性

用 C++ 判断一段文本是否超过字节上限，可以先写一个接收两个整数的函数，再把上限保存在对象里。四个示例都用 PHP 声明接口、用 C++ 实现。前两个示例将函数和类注册到 ZendVM，后两个示例使用 `#[Native]`，仅供编译后的 TypePHP 代码直接调用。

## 1. Zend 函数

新建 `mixed/` 目录，放入以下三个文件。先看 PHP 调用方。`fitsBytes(7)` 使用默认上限 16，`fitsBytes(7, 5)` 把上限改为 5。

**`mixed/main.php`**

```php
<?php
function main(): void
{
    var_dump(fitsBytes(7));    // bool(true)
    var_dump(fitsBytes(7, 5)); // bool(false)
}
```

**`mixed/api.stub.php`** 声明函数名、参数和返回类型。函数体留空，默认参数只在这里写一次。

```php
<?php
function fitsBytes(int $size, int $limit = 16): bool {}
```

**`mixed/api.cpp`** 实现判断逻辑。调用外部 C 函数时，在此文件中包含对应的头文件或写出 `extern "C"` 声明。将 PHP 函数名转为小写并加上 `php_` 前缀。两次调用都会向 C++ 传入两个整数。

```cpp
#include <phpx.h>

php::Bool php_fitsbytes(php::Int size, php::Int limit)
{
    return size <= limit;
}
```

在 `mixed/` 的上级目录执行下面的命令。TPC 会读取 stub、编译 PHP 和 C++ 源码，链接后运行程序。

```bash
tpc mixed --output mixed-app --job 1 --run
```

后续示例沿用这三个文件和同一条命令。将 PHP 调用放进已有的 `main()`，将函数或类声明追加到 `api.stub.php`，将 C++ 实现追加到 `api.cpp`。

## 2. Zend 类

如果要用同一个上限检查多段文本，可以用普通 PHP 对象保存上限。`ByteLimit` 的构造函数写入属性，`allows()` 读取它并复用第一节的判断逻辑。

```php
$limit = new ByteLimit(10);
var_dump($limit->allows(7));  // bool(true)
$limit->maxBytes = 5;
var_dump($limit->allows(7));  // bool(false)
```

在 `api.stub.php` 中声明属性和方法。常量、静态属性和静态方法也可以在 stub 中声明。

```php
class ByteLimit
{
    public int $maxBytes = 0;

    public function __construct(int $limit) {}
    public function allows(int $size): bool {}
}
```

在 `api.cpp` 中，用双下划线连接小写的类名和方法名。构造方法 `__construct` 本身以两个下划线开头，所以 `bytelimit` 后面共有四个下划线。实例方法的首个参数 `php::Object &this_` 对应 PHP 的 `$this`。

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

`php::Str("maxBytes", 8)` 的第二个参数是属性名的字节数。`setProperty()` 和 `getProperty()` 操作的就是 PHP 端读写的那个属性。

## 3. Native 函数

如果只有编译后的 TypePHP 代码会调用这个函数，可以把它声明为[原生函数](native-class.md)。保留第一节的函数，另加一个 `nativeFitsBytes()`，方便比较两种写法。

```php
var_dump(nativeFitsBytes(7));    // bool(true)
var_dump(nativeFitsBytes(7, 5)); // bool(false)
```

在 `api.stub.php` 中给具名函数加上 `#[Native]`。入口 `main()` 要初始化 Zend 调用栈，不能加这个注解。

```php
#[Native]
function nativeFitsBytes(int $size, int $limit = 16): bool {}
```

在 `api.cpp` 中，函数名和标量类型的映射规则与第一节相同。

```cpp
php::Bool php_nativefitsbytes(php::Int size, php::Int limit)
{
    return size <= limit;
}
```

TPC 可以直接调用这两个函数。区别在于 `fitsBytes()` 还注册了 Zend 包装函数，`nativeFitsBytes()` 只能由编译后的代码直接调用。`function_exists('nativeFitsBytes')` 返回 `false`。如果需要用字符串函数名交给 PHP 框架回调，请使用第一节的 Zend 函数。

## 4. Native 类

### 先用普通原生属性

把第二节的上限改为[原生类](native-class.md)的整型属性。调用方仍然使用 `new` 和 `->`。

```php
$nativeLimit = new NativeLimit();
$nativeLimit->maxBytes = 5;
var_dump($nativeLimit->allows(7)); // bool(false)
```

在 `api.stub.php` 中标注整个类。实例方法和静态方法都随类生效。

```php
#[Native]
class NativeLimit
{
    public int $maxBytes = 16;

    public function allows(int $size): bool {}
}
```

TPC 为这个类生成 `php_nativelimit.h`。在 `api.cpp` 中包含它，按头文件的声明实现 C++ 成员方法。现在可以直接读字段 `maxBytes`，省去第二节的按名称查找。

```cpp
#include <php_nativelimit.h>

php::Bool php_nativelimit::allows(php::Int size)
{
    return size <= maxBytes;
}
```

这个类只有普通属性，方法由 C++ 实现。它沿用普通原生类的继承和克隆规则。TPC 只为该类生成头文件。

### 再用 C++ 原生类保存文本

现在让 `Label` 自己保存文本。实例方法 `length()` 返回字节数，静态方法 `maxBytes()` 给出上限，原生函数 `labelFits()` 接收对象并检查长度。

下面是独立示例。可以在新目录里使用这三个完整文件。沿用前面的项目时，只追加新的声明、实现和 `main()` 内的调用，不要重复写 `<?php` 或定义第二个 `main()`。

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

**`mixed/api.stub.php`** 用 `#[CxxInclude]` 引入头文件。`#[CxxType]` 指定由 C++ 管理的字段，该字段不写 PHP 类型，PHP 端也不能直接读写。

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

**`mixed/api.cpp`** 包含 TPC 生成的 `php_label.h`。即使 stub 省略了 `__construct`，C++ 原生类也要定义默认构造函数。静态方法在类外定义时省略 `static`。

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

在 `mixed/` 的上级目录运行第一节的命令。`std::string::size()` 返回字节数，所以 `TypePHP` 占 7 字节，符合 16 字节的上限。`php_labelfits()` 接收的 `php_label *` 指向原对象，由原生 GC 管理，不能对它执行 `delete`。

### C++ 基类和资源管理

在 `.stub.php` 中，类上有 `#[CxxInclude]` 或 `#[CxxExtends]` 就隐含 `#[Native]`，也可以保留显式标注。只有 `#[CxxInclude]` 时，类沿用普通原生类的继承与克隆规则。有 `#[CxxType]` 字段或 `#[CxxExtends]` 时，才启用 C++ 原生类模型。C++ 原生类隐式为 `final`，不能克隆。TPC 还会为它生成 GC 所需的 `.gc.cc` 文件。

可以用 `#[CxxInclude(["reader.h"])]` 引入 stub 同目录的头文件，用 `#[CxxExtends("lib::Reader")]` 公开继承一个 C++ 基类。在构造函数初始化列表中初始化基类，在 stub 中声明需要提供给 PHP 的方法。

让 C++ 字段自己释放资源。GC 无法追踪藏在 C++ 字段和基类中的原生对象指针。要保存另一个原生对象，请使用有明确 PHP 类型的普通原生属性。需要及时释放文件或连接时，提供显式 `close()`。

### 返回含原生对象的容器

在 `Label` 示例中，将下面的代码放在 `main()` 里创建 `$label` 之后。复制 Map 后清空原 Map，副本仍保留原来的对象。

```php
$items = std::map<string, Label>();
$items['name'] = $label;
$copy = copyLabels($items);
$items->clear();
var_dump($copy['name'] === $label); // bool(true)
```

在 `api.stub.php` 中显式声明参数和返回值的完整类型。

```php
#[Native]
function copyLabels(std::map<string, Label> $items): std::map<string, Label> {}
```

在 `api.cpp` 中，调用方提供已登记为 GC 根的结果容器，作为第一个参数传入，所以函数的 C++ 返回类型为 `void`。

```cpp
void php_copylabels(php::StdMap<php::Str, php_label *> &result,
                    php::StdMap<php::Str, php_label *> &items)
{
    result = items;
}
```

PHP 按值接收 Map。`result = items` 复制条目，保留元素的对象身份。输入和输出引用仅在这次调用中有效。实例方法和静态方法也遵循这一规则。

## 类型和命名速查

### PHP 与 C++ 类型映射

| PHP 类型   | C++ 类型        |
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

在 C++ 中写 `using namespace php;` 可以省略 `php::`。标量类型按上表映射。原生对象使用具体类指针，例如 `Label` 对应 `php_label *`。

### 命名空间

命名空间各段之间用双下划线连接。例如，`Foo\Bar\baz()` 对应 `php_foo__bar__baz()`。以 TPC 生成的声明为准。

## 从 C++ 调用 PHP

### 直接调用已编译函数

如果 PHP 源码中有下面的函数，可以在 C++ 中包含目标的声明头文件后直接调用。

```php
function doubleSize(int $size): int
{
    return $size * 2;
}
```

例如，目标名为 `mixed-app` 时，声明汇总头文件为 `php_mixed_app_all_decl.h`。下面的调用放在 C++ 函数体内。

```cpp
#include <php_mixed_app_all_decl.h>

php::Int doubledLimit()
{
    return php_doublesize(16);
}
```

### 调用内置函数和动态函数

可通过 PHPX 调用 PHP 内置函数。`php::call()` 按名称查找已注册到 ZendVM 的函数，适用于内置函数和已注册的用户函数。原生函数没有 Zend 包装函数，请直接使用生成的 C++ 名称。

```cpp
php::call("var_dump", {php::Int(7)});
```

## FFI

编译后的程序可以使用 PHP `FFI` 扩展，但需要在运行环境中启用扩展能力，例如在 `php.ini` 中设置：

```ini
ffi.enable=1
```

`FFI::cdef()`、`FFI::new()`、`FFI\CData` 等对象仍由 PHP FFI 扩展在运行时管理。TypePHP 编译器不会把 FFI 调用直接翻译为 C/C++ 静态调用，因此这类代码主要遵循 ZendPHP 与 FFI 扩展自身的运行时语义。

建议：

- FFI 头文件、动态库路径应按运行环境配置，避免依赖编译机上的绝对路径。
- `FFI\CData` 数组元素作为右值读取时应保持普通读取语义；只有作为左值写入时才会触发可写访问。
- 对性能敏感且 ABI 固定的接口，优先使用 `.stub.php` + C++ 实现方式，避免运行时 FFI 解析和动态调用开销。

## 原生项目 project.xml

将 PHP、C 和 C++ 源文件一起构建为 [Nano](nano.md) 程序时，可把 `project.xml` 直接交给编译器。运行编译器的 PHP 需要 `ext-dom`。PHP 源文件遵循 Nano 的能力限制。

例如，把入口 `main.php` 和辅助函数文件 `helper.c` 放在项目目录中，再创建以下 `project.xml`。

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

- 根元素须为 `<project mode="native">`。至少提供一个存在的 `<source>`，路径相对于 XML 文件，扩展名可以是 `.php`、`.c`、`.cc`、`.cpp` 或 `.cxx`。只用 PHP 时删掉示例中的 `helper.c` 行。
- `target` 可选 `native`（默认）或 `wasip2`。`build-type` 可选 `release`（默认）或 `debug`。`compiler` 和 `c-compiler` 分别指定 C++ 和 C 编译器。
- `build-dir` 默认是 `build/native-<target>`。相对的 `output` 路径以构建目录为基准，示例生成 `build/demo/demo`。
- 请把 XML 路径放在选项前。这个入口只接受一个项目文件，支持 `--build-dir`、`--proxy` 和 `--run`（`-r`）。运行 `wasip2` 产物需要 Wasmtime。不要混用普通 YAML 项目的其他选项。
