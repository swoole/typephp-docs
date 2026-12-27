# 生态系统

TypePHP 在语言层面直接支持 PHP、PHP 扩展、C++ 和 Python。其他编程语言可以通过 C ABI 与 TypePHP 互调用。

## 按应用场景选择技术

| 应用场景 | 推荐技术 | 从这里开始 |
| --- | --- | --- |
| Web 应用 | PHP-FPM、Nginx、Caddy、Swoole | 通过 [Web 应用开发](web-development.md) 构建独立 PHP-FPM 程序或常驻协程 HTTP 服务 |
| TCP 通信 | Swoole Server | 跟随 [TCP 通信服务器开发](tcp-server.md) 编写 Echo 服务，验证连续请求和二进制回显 |
| 跨平台桌面软件 | Qt 6 Widgets、SQLite | 跟随 [Qt 桌面软件开发](qt.md) 构建任务看板，处理搜索、筛选和保存 |
| Windows 原生应用 | Win32 API、Windows SDK | 通过 [Windows 原生开发](windows-native.md) 学习调用系统对话框、处理 Unicode 文本和用户选择 |
| 2D 游戏或 3D 场景 | SDL2、Godot | 在[游戏开发](game-development.md)中选择由 TypePHP 还是引擎驱动主循环 |
| 训练模型和部署推理 | scikit-learn、ONNX Runtime、LibTorch | 用 [AI 与机器学习](ai.md)示例完成一次预测，再接入已有模型 |
| 复用现有 PHP 项目 | Composer、PHP 扩展 | 用 [Composer](composer.md) 管理依赖，检查 [AOT 兼容性](compatible.md) |
| Android 和 Apple 原生应用 | JNI、Objective-C++ | 从[移动与原生应用](mobile-native.md)开始，接入 [Java 与 Kotlin](java.md) 或 [Objective-C 与 Swift](objective-c.md) |
| 浏览器与 Node.js | WebAssembly、Node-API | 浏览器使用 [WebAssembly](wasm.md)，Node.js 通过[原生扩展](javascript.md)调用动态库 |
| 已有程序调用 TypePHP | C ABI、动态库 | 按 [C ABI 互操作指南](c-abi.md) 导出函数，再从宿主语言调用 |

## 语言层面直接支持的生态

下表以使用完整 PHP 运行时的项目为例。Objective-C 和 Objective-C++ 是 Apple 平台上 C 和 C++ 的扩展，归入 C/C++ 互操作。

| 生态 | 可复用的资源 | 接入方式 |
| --- | --- | --- |
| PHP | 现有业务代码、框架和 Composer 包 | 编译项目源码，或通过 `require_once` 和 Composer 自动加载器加载 PHP 脚本 |
| PHP 扩展 | PDO、cURL、Redis、Swoole 等 | 在程序使用的 PHP 运行时中启用扩展，直接调用其函数和类 |
| [C/C++](cxx.md) | 原生库、已有 C++ 类，以及 [Objective-C 和 Objective-C++](objective-c.md) 可用的 Foundation、UIKit、AppKit 等框架 | 在 `.stub.php` 中声明接口，用 PHPX 实现桥接，Apple 平台可用 `.mm` 文件调用 Objective-C 接口，包括 Swift 暴露给 Objective-C 的接口 |
| [Python](python.md) | Python 标准库、NumPy 等第三方包 | 加载 `phpy` 扩展，通过 `Python` 命名空间调用模块 |

## 通过 C ABI 接入其他编程语言

C ABI 约定了跨语言调用时如何传递参数和返回值。TypePHP 端可以用 C++ 桥接代码调用外部库，也可以将 TypePHP 编译成动态库，导出 C 接口供其他语言调用。

| 语言 | 从 TypePHP 调用 | 从其他语言调用 TypePHP |
| --- | --- | --- |
| [Java 与 Kotlin](java.md) | 通过 JNI 调用 JVM 上的 Java 类或 Kotlin/JVM 类 | Android 应用通过 JNI 将原生方法调用转给 TypePHP |
| [C# 与 .NET](csharp.md) | 调用 .NET Native AOT 动态库导出的 C 函数 | 用 P/Invoke 调用 TypePHP 动态库 |
| [JavaScript 与 TypeScript](javascript.md) | 嵌入 Duktape 执行 JavaScript，TypeScript 需先转成兼容的 JavaScript | 在 Node.js 中通过 Node-API 扩展调用 TypePHP 动态库 |
| [Rust 与 Go](rust-go.md) | 用 Rust 的 `extern "C"` 或 Go 的 cgo 导出 C 函数，通过 PHPX 调用 | 用 Rust FFI 或 cgo 调用同一份 TypePHP 动态库 |

### 调用 TypePHP 动态库的通用示例

在相同平台和架构上，支持调用 C 函数的语言可以复用同一份 TypePHP 动态库。按 [C ABI 互操作指南](c-abi.md) 在 64 位 Linux 上构建 `libtpdemo.so`。示例的头文件 `tpdemo.h` 声明了三个函数。

```c
#include <stdint.h>

int demo_init(void);
int64_t demo_add(int32_t a, int32_t b);
void demo_shutdown(void);
```

下面用一个最小的 C 程序 `client.c` 演示调用顺序。`demo_init()` 返回 `0` 后，就可以在当前线程多次调用 `demo_add()`。最后调用一次 `demo_shutdown()`。

```c
#include "tpdemo.h"
#include <inttypes.h>
#include <stdio.h>

int main(void)
{
    if (demo_init() != 0) {
        return 1;
    }
    int64_t result = demo_add(10, 20);
    demo_shutdown();
    printf("%" PRId64 "\n", result);
    return 0;
}
```

在头文件和动态库所在目录编译并运行，程序输出 `30`。

```bash
cc client.c -L. -ltpdemo -o client
LD_LIBRARY_PATH="$PWD${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" ./client
```

换用其他语言时，可以直接导入头文件，或用该语言的外部函数接口（FFI）声明这三个函数。将 `int32_t` 和 `int64_t` 分别映射为有符号 32 位和 64 位整数，按相同顺序调用即可。无需为每种语言重新编译 TypePHP 业务代码。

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

也可以用 PHPX 封装项目已有的 C++ 类或第三方库。C++ 代码负责调用库的接口，TypePHP 代码只需要知道封装后的函数签名。以编译器仓库的 [SDL2 示例](https://github.com/swoole/typephp/tree/master/examples/tetris-sdl) 为例，在 `php-src/tetris.stub.php` 中声明函数，在 `cpp-src/tetris.cc` 中调用 SDL2。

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
