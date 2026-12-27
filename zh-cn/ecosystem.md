# 生态系统

TypePHP 在语言层面直接支持 PHP、PHP 扩展、C++ 和 Python。其他编程语言可以通过 C ABI 与 TypePHP 互调用。

## 语言层面直接支持的生态

下表以使用完整 PHP 运行时的项目为例。Objective-C 和 Objective-C++ 是 Apple 平台上 C 和 C++ 的扩展，归入 C/C++ 互操作。

| 生态 | 可复用的资源 | 接入方式 |
| --- | --- | --- |
| PHP | 现有业务代码、框架和 Composer 包 | 编译项目源码，或通过 `require_once` 和 Composer 自动加载器加载 PHP 脚本 |
| PHP 扩展 | PDO、cURL、Redis、Swoole 等 | 在程序使用的 PHP 运行时中启用扩展，直接调用其函数和类 |
| [C/C++](cxx.md) | 原生库、已有 C++ 类，以及 [Objective-C 和 Objective-C++](objective-c.md) 可用的 Foundation、UIKit、AppKit 等框架 | 在 `.stub.php` 中声明接口，用 PHPX 实现桥接，Apple 平台可使用 `.mm` 文件 |
| [Python](python.md) | Python 标准库、NumPy 等第三方包 | 加载 `phpy` 扩展，通过 `Python` 命名空间调用模块 |

## 通过 C ABI 接入其他编程语言

C ABI 约定了跨语言调用时如何传递参数和返回值。TypePHP 端可以用 C++ 桥接代码调用外部库，也可以将 TypePHP 编译成动态库，导出 C 接口供其他语言调用。

| 语言 | 从 TypePHP 调用 | 从其他语言调用 TypePHP |
| --- | --- | --- |
| [Java](java.md) | 在 C++ 中通过 JNI 启动 JVM，调用已有 JAR 中的 Java 类 | Java 通过 JNI 加载共享库，将原生方法调用转给 TypePHP |
| [Go](go.md) | 用 cgo 导出 C 函数，在 C++ 中包含生成的头文件 | 用 cgo 调用 TypePHP 动态库导出的 C 接口 |
| [Rust](rust.md) | 用 `extern "C"` 导出函数，在 C++ 中声明并调用 | 通过 Rust FFI 调用 TypePHP 动态库导出的 C 接口 |

## PHP 代码与 Composer 包

已有项目可以先只编译入口和业务代码，让 ZendVM 继续执行原有的 PHP 脚本和 `vendor` 中的依赖。要把更多源码加入 `sources` 时，请先检查 [AOT 语法兼容性](compatible.md)。

例如，在项目根目录运行 `composer require symfony/yaml`，从 [Packagist](https://packagist.org/) 安装 Symfony YAML。然后在同一目录创建 `app.php`，用它读取 YAML 配置。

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

发布时可以随程序分发 `vendor/`，也可以用 [embedded-files](embedded-files.md) 将依赖嵌入可执行文件。两种方式都要保留自动加载入口。如果库用 `glob()` 扫描插件目录，需要把目录保留在磁盘上，或改用文件清单。

## PHP 扩展

除了 PHP 自带的扩展，还可以从 [PECL](https://pecl.php.net/) 查找 Redis、Swoole 等第三方扩展。请选用与目标 PHP 版本和线程安全模式匹配的扩展。

例如，使用 PDO 连接 MySQL 还需要 `pdo_mysql` 驱动。对于可选功能，可以先用 `extension_loaded('pdo_mysql')` 检查。必需模块可以在 [project.yml](project-yml.md) 中声明。

```yaml
extension-dependencies:
  - pdo_mysql
  - curl
```

在宿主 PHP 环境中，Zend 加载模块时会检查这些依赖。请预先安装扩展并在程序实际使用的 PHP 配置中启用它们。构建机的 PHP CLI 和部署后的程序可能使用不同的 `php.ini`。使用 [PHP Builder](php-builder.md) 构建私有运行时时，可将支持的扩展静态编入 PHP。

## Python 标准库与第三方包

启用 [phpy](https://github.com/swoole/phpy) 后，可以直接调用 CPython 标准库，也可以从 [PyPI](https://pypi.org/) 安装第三方包。以 NumPy 为例，先在 phpy 使用的 Python 环境中运行 `python3 -m pip install numpy`。

```php
<?php
use Python\numpy as np;

function main(): void
{
    $values = np\array([10, 20, 30]);
    python\print($values->sum()); // 60
}
```

这里的 `$values` 是 Python 对象。可以继续调用它的方法，或用 `toValue()` 将支持的结果转换为 PHP 值。部署时需提供匹配的 phpy 扩展、Python 运行时及所用的包。详见 [Python 互调用](python.md)和 [IDE 自动提示](python-ide-helper.md)。

## C/C++ 源码与库

TypePHP 已经封装了部分原生库。例如，普通模式下的[高精度数值类型](math.md)使用 GMP、libmpdec 和 MPFR。

也可以用 PHPX 封装项目已有的 C++ 类或第三方库。C++ 代码负责调用库的接口，TypePHP 代码只需要知道封装后的函数签名。以编译器仓库的 [SDL2 示例](https://github.com/swoole/typephp/tree/master/examples/tetris-sdl) 为例，在 `api.stub.php` 中声明函数，在 `api.cpp` 中调用 SDL2。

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

把这两个文件和入口文件一起加入 `sources`，在 [project.yml](project-yml.md) 中设置 `link-libs: [SDL2]`。如果库安装在非标准目录，用 `include-paths` 和 `link-paths` 指定头文件和库的搜索目录。编译后，TypePHP 代码可以直接调用 `SDL_GetTicks()`。使用动态链接时，部署环境也需要相应的共享库。

更多接口示例见 [C++ 互操作性](cxx.md)。需要跨多次调用保存 C++ 对象时，可以使用 [php::Box](box.md)。

## Nano 模式下的限制

[Nano](nano.md) 不包含 ZendVM，无法在运行时通过 Composer 自动加载 PHP 源码，也不能动态加载普通 PHP 扩展。选择 Nano 时，需将兼容的源码加入构建，并在编译期选定支持的原生扩展。上面依赖动态加载的示例适用于完整 PHP 运行时。
