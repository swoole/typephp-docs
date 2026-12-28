对于多文件项目，推荐使用 YAML 配置文件管理项目构建参数。配置文件通常命名为 `project.yml`，也可以使用任意 `*.yml` 文件名，例如 `myproject.yml`，编译时通过命令行参数传入对应路径即可。

命令行参数优先级最高，其次是 YAML 配置，最后是默认值。

## 完整示例

```yaml
# 输出文件路径（等价于 -o/--output）
output: build/myapp

# 若只需要指定产物名称，也可以使用 name
# name 不改变输出目录
# name: myapp

# 构建模式：bin（可执行文件）/ lib（动态库）/ ext（PHP 扩展）
# WASM 下还可使用 library，生成具有 WIT 导出接口的 Component
mode: bin

# bin 目标可选择一个或多个 PHP SAPI；默认 embed
# sapi: [embed, cli, fpm]
# CLI 必须指定由 Zend VM 执行的内嵌入口
# entry: bin/console.php
# 从 php-src 构建私有 PHP 运行时
# php-builder:
#   extensions: [swoole, mongodb]
#   zts: on

# 优化级别、并行任务和调试开关
optimize: 2
job: 8
debug: false

# 源码列表（文件或目录）
sources:
  - src/
  - lib/utils.php
  - native/helper.cpp
  - if: PHP_VERSION_ID >= 80400
    path: compat/php84.php
  - if: PHP_VERSION >= "8.4.0"
    path: compat/php84-version.php

# 忽略的文件或目录
ignore:
  - src/tests/
  - src/vendor/

# 将依赖和只读资源打包进发布用可执行文件
embedded-files:
  - vendor/
  - resources/

# 构建目录（相对路径基于当前 YAML 文件所在目录解析）
build-dir: build/out

# C++ 标准版本
cxx-std: c++20

# 目标 CPU / 交叉编译平台
march: native
target-platform: aarch64-linux-gnu

# WASI 0.2 输出：仅允许 component 或 browser
# wasm: component
# wasm-browser-dir: generated
# library 模式可配置 WIT 标识
# wasm-package: app:calculator@1.0.0
# wasm-world: calculator

# 自定义 C++ 编译器（gcc/g++/clang/clang++ 等）
cpp-compiler: clang++

# 额外的 C++ 编译选项
cxx-flags:
  - -fvisibility=hidden
  - -Wno-unused-parameter

# 额外的链接选项
ld-flags:
  - -lcurl
  - -lssl

# 额外的 C++ 头文件搜索路径（等价于 -I）
include-paths:
  - /opt/mylib/include
  - ../shared/headers

# 预处理器宏定义（等价于 -D）
defines:
  - ENABLE_LOGGING=1
  - DEBUG_LEVEL=3

# 运行时/构建行为
sanitize: address
profile: false
no-literal-strings: false
no-progress: true
no-console: false
dry: false
lto: true
format: true

# 要链接的库（等价于 -l）
link-libs:
  - curl
  - ssl

# 库搜索路径（等价于 -L）
link-paths:
  - /usr/local/lib
  - /opt/custom/lib

# 运行时 PHP 扩展依赖（写入 Zend 模块依赖表）
# 可简写为 ext-deps，但两个名称不能同时出现
extension-dependencies:
  - pdo_mysql
  - curl

# Windows 资源配置（仅 Windows 平台）
manifest: assets/app.manifest
resource:
  icon: assets/app.ico
```

## 配置项说明

| 配置项 | 类型 | 说明 |
|--------|------|------|
| `output` | `string` | 输出文件路径，等价于 `-o` / `--output`。可包含目录部分，例如 `build/myapp` |
| `name` | `string` | 仅设置输出文件名，不改变输出目录。例如 `name: myapp` 会在当前工作目录生成 `./myapp` |
| `mode` / `build-mode` / `type` | `string` | 构建模式，等价于 `-m`。Host 构建支持 `bin`/`binary`、`lib`/`library`/`shared` 和 `ext`/`extension`；`--nano` 仅支持 `bin` 与 `lib`；`cli`、`fpm` 是 SAPI，不是 mode |
| `sapi` | `string` 或 `array` | `bin` 目标的 PHP SAPI：`embed`、`cli`、`fpm`，默认 `embed`；可同时选择多个 |
| `entry` | `string` | CLI SAPI 启动时执行的 PHP 入口文件。包含 `cli` 时必填；否则不生效并输出 warning。路径相对于 YAML 文件解析 |
| `php-builder` | `object` | 从 php-src 构建私有静态 PHP 运行时；支持 `extensions` 数组和 `zts: on/off`。空配置必须写成 `{}` |
| `optimize` | `integer` | 优化级别，等价于 `-O`，取值范围 `0` ~ `3` |
| `job` | `integer` | 并行编译任务数，等价于 `-j` / `--job` |
| `debug` | `boolean` | 启用调试模式，等价于 `-d` / `--debug` |
| `profile` | `boolean` | 启用 CPU 性能分析，等价于 `--profile`。仅 Linux 支持 |
| `no-literal-strings` | `boolean` | 禁用字符串字面量优化，等价于 `--no-literal-strings` |
| `no-progress` | `boolean` | 禁用进度条输出，等价于 `--no-progress` |
| `stack-size` | `integer / string` | 设置 Windows EXE 的栈预留大小，例如 `32M` 或 `33554432`。命令行 `--stack-size` 优先。 |
| `no-console` | `boolean` | 隐藏控制台窗口，等价于 `--no-console`。仅 Windows 生效 |
| `sanitize` | `string` | 启用 Sanitizer，等价于 `--sanitize`，例如 `address`、`undefined` |
| `sources` | `array` | 源码文件或目录列表。支持 `.php`、`.cpp`、`.c`、`.s`、`.m`、`.mm`。可使用 `if` + `path` 按 PHP 版本或操作系统条件加载 |
| `ignore` | `array` | 忽略的文件或目录。每项必须是明确路径，**不支持通配符和正则表达式**；目录项会递归排除其下所有文件；不存在的路径会被静默跳过。`sources` 的优先级低于 `ignore`：只要文件命中忽略规则，即便在 `sources` 中显式列出，依然会被排除 |
| `tree-shaking` | `object` | 仅在传入 `--tree-shaking` 时生效。用 `scope` 限定裁剪范围、`keep` 指定保留项、`report` 输出分析报告。详见[文件级可达性裁剪](tree-shaking.md)。 |
| `embedded-files` | `array` | 递归打包进 `bin` 可执行文件的文件或目录。未由 `sources` 成功 AOT 编译的 PHP 文件会在构建期生成 opcode，运行时由 ZendVM 按需执行 |
| `build-dir` | `string` | 构建目录，等价于 `--build-dir`。支持相对路径和绝对路径；相对路径基于当前 YAML 文件所在目录解析 |
| `dry` | `boolean` | 干运行模式，等价于 `--dry` |
| `cxx-std` | `string` | C++ 标准版本，等价于 `--cxx-std` |
| `march` | `string` | 目标 CPU 指令集（如 `native`, `x86-64-v3`），等价于 `--march` |
| `target-platform` | `string` | 交叉编译目标平台三元组，等价于 `--target-platform` |
| `wasm` | `string` | 启用 WASI 0.2 构建。只允许 `component` 或 `browser`，不接受布尔值 |
| `wasm-browser-dir` | `string` | `wasm: browser` 时 Jco 浏览器模块的输出目录；相对路径以 YAML 所在目录为基准 |
| `wasm-package` | `string` | library component 的 WIT package，格式为 `namespace:name@major.minor.patch`；默认根据项目名称生成 |
| `wasm-world` | `string` | library component 的 WIT world 名称，使用小写连字符命名；默认使用项目名称 |
| `php-version` | `string` | 选择语法版本和条件判断使用的版本，如 `"8.5"` |
| `objects` | `array` | 交给链接器的预编译目标文件，支持条件路径 |
| `version` | `string` | 扩展版本号 |
| `info` | 映射 | 扩展在 `phpinfo()` 中展示的标签和值 |
| `c-flags` | `string` 或 `array` | C 编译参数 |
| `asm-flags` | `string` 或 `array` | 汇编参数 |
| `cpp-compiler` | `string` | 自定义 C++ 编译器（如 `g++`、`clang++`） |
| `cxx-flags` | `string` 或 `array` | 额外的 C++ 编译选项，会追加到编译命令中 |
| `ld-flags` | `string` 或 `array` | 额外的链接选项，会追加到链接命令中 |
| `include-paths` | `array` | 额外的 C++ 头文件搜索目录，等价于 `-I` |
| `defines` | `array` | 预处理器宏定义，等价于 `-D`。每项为 `name=value` 格式 |
| `lto` | `boolean` | 启用链接时优化，等价于 `--lto` |
| `format` | `boolean` | 启用 clang-format 格式化，等价于 `--format` |
| `link-libs` | `array` | 要链接的库，等价于 `-l`。每项为库名（不含 `lib` 前缀和 `.so`/`.a` 后缀） |
| `link-paths` | `array` | 库搜索路径，等价于 `-L`。每项为目录路径 |
| `extension-dependencies` / `ext-deps` | `array` | 必需的 PHP 扩展模块名。`ext-deps` 是简写别名；两者不能同时出现。编译器将其写入 `zend_module_entry.deps`，由 Zend 在加载 TypePHP 模块时检查 |
| `resource` | `object` | Windows 资源，可用 `resource.icon` 指定图标 |
| `manifest` | `string` | Windows 应用清单文件路径，例如 `assets/app.manifest` |

Windows 应用清单用顶层 `manifest` 指定，与 `resource` 同级。编译器以项目目录解析相对路径，检查文件存在后将清单嵌入可执行文件的 `RT_MANIFEST` 资源。无需同时提供图标。

## 链接预编译目标文件

将需要编译的源文件放入 `sources`。已有的目标文件放入 `objects`，路径相对于 `project.yml`，条件语法与 `sources` 相同。

```yaml
objects:
  - path: build/platform.o
    if: PHP_OS_FAMILY == "Linux"
  - path: build/platform.obj
    if: PHP_OS_FAMILY == "Windows"
```

编译器直接链接选中的文件。修改对应源码后，请先用原工具链重新生成目标文件，确保架构和 ABI 与最终目标兼容。项目自己编译的 C、汇编和 C++ 源码分别使用 `c-flags`、`asm-flags` 和 `cxx-flags`，链接参数使用 `ld-flags`。

## 设置扩展元数据

```yaml
name: my_extension
mode: ext
version: "1.0.0"
info:
  Author: Example Team
  License: Apache-2.0
```

`version` 是非空字符串，加载扩展后可用 `(new ReflectionExtension('my_extension'))->getVersion()` 读取。`info` 的键为非空标签，值为标量。`phpinfo()` 在扩展区块按配置顺序显示各项。

## 嵌入 PHP 依赖和运行时资源

`embedded-files` 可以把 Composer `vendor`、AOT 暂不支持的 PHP 文件，以及配置、模板等只读资源一起放入可执行文件。发布环境无需执行 `composer install`，也无需携带磁盘上的 `vendor` 目录。构建机必须提供与目标 PHP 匹配的 PHP CLI 和 OPcache；运行时不依赖 OPcache。

```yaml
mode: bin
sources:
  - main.php
  - src

embedded-files:
  - vendor
  - resources
```

Composer autoload 的调用方式保持不变，`vendor/autoload.php` 和后续类文件会从可执行文件的内存表中按需加载。`sources`、`ignore` 与 `embedded-files` 的关系、开发和发布配置拆分、缓存行为、性能影响及完整限制见[将依赖和资源嵌入可执行文件](embedded-files.md)。

## PHP 扩展依赖

程序依赖 `pdo_mysql`、`curl` 等 PHP 扩展时，可以通过 `extension-dependencies` 声明：

```yaml
name: database_app
mode: ext
sources:
  - src

extension-dependencies:
  - pdo_mysql
  - curl
```

也可以使用完全等价的简写名称：

```yaml
ext-deps:
  - pdo_mysql
  - curl
```

同一个项目只能选择其中一个名称。以下配置不合法，编译器会在读取 YAML 时直接报错：

```yaml
extension-dependencies:
  - pdo_mysql
ext-deps:
  - curl
```

编译器会在生成的 Zend 模块中建立必需依赖表，等价于为每一项生成 `ZEND_MOD_REQUIRED`。加载 TypePHP 扩展时，Zend 会先确认这些模块已经加载；缺少必需模块时，TypePHP 模块不会正常启动。重复名称会被去重，名称前后的空白会被移除。

用 `ext-deps` 或 `extension-dependencies` 声明必需的模块。另有一项自动依赖。使用[异步原语](async.md)时，编译器会自动加入 `swoole`，即使只调用 `std::router()` 也会生效。异步入口在运行 `main()` 前检查 Swoole 版本，最低要求为 6.3.0。

普通扩展函数、类引用和 `composer.json` 中的 `ext-*` 不会自动加入这张模块依赖表。使用可选扩展前，请通过 `extension_loaded()` 检查。

php-builder、Nano 在构建 PHP 运行时时选择扩展源码的机制仍然保留；选择编入哪些源码与 Zend 模块注册时要求哪些扩展加载，是两个独立步骤。php-builder 仍会收集源码引用和嵌入 vendor 对应的 Composer 扩展需求。

`extension-dependencies` 和 `ext-deps` 都必须是数组，每一项必须是非空字符串。当前配置中的依赖均为必需依赖，不支持 optional、conflicts 或版本关系声明。

该配置适用于 Host 平台的 `bin`、`lib` 和 `ext` 构建：三种模式都会生成 TypePHP 的 Zend 模块入口，其中 `ext` 由 PHP 直接加载，`bin`/`lib` 由嵌入式运行时注册。WASM Runtime 的扩展集合在构建运行时组件时已经固定，不能通过该配置动态加入缺失的 PHP 扩展。

这里填写的是 **PHP 模块名**，通常与 `extension_loaded()` 使用的名称一致，例如：

```php
extension_loaded('pdo_mysql');
extension_loaded('curl');
```

不要填写操作系统软件包名、动态库文件名或链接参数，例如 `php8.4-curl`、`libcurl.so`、`-lcurl` 都不是 PHP 模块名。

普通宿主 PHP 构建中，`extension-dependencies` 只声明加载顺序和运行时必需关系，
不会安装、启用或静态链接扩展。启用 `php-builder` 时，这些名称还会加入私有运行时的
扩展需求集合并静态编入 PHP。完整规则见 [PHP Builder 与 SAPI](php-builder.md)。

使用宿主 PHP 时，部署仍需通过 `php.ini` 或 SAPI 配置提前加载相应扩展：

```ini
extension=pdo_mysql
extension=curl
extension=database_app
```

`extension-dependencies` 与原生 C/C++ 链接配置是两套独立机制：

| 配置 | 作用对象 | 发生阶段 | 示例 |
|------|----------|----------|------|
| `extension-dependencies` | PHP/Zend 扩展模块 | Zend 模块加载与启动 | `pdo_mysql`、`curl` |
| `link-libs` | 原生链接库 | C/C++ 链接 | `curl`、`ssl` |
| `link-paths` | 原生库搜索目录 | C/C++ 链接 | `/usr/local/lib` |

如果项目既直接调用 PHP 的 `curl` 扩展，又在自定义 C++ 源码中链接 libcurl，可能需要同时配置 `extension-dependencies: [curl]` 和 `link-libs: [curl]`；两者不会互相替代。

## WASM 项目

使用 Wasmtime 运行的项目配置为 Component：

```yaml
name: hello
mode: bin
wasm: component
sources:
  - src
build-dir: build
output: dist/hello.wasm
```

使用浏览器运行时显式选择 browser profile：

```yaml
name: browser-app
mode: bin
wasm: browser
sources:
  - src
output: component/browser-app.wasm
wasm-browser-dir: generated
```

需要从 JavaScript 或其他 Component Host 多次调用 TypePHP 函数时，使用 library 模式：

```yaml
name: calculator
mode: library
wasm: browser
wasm-package: app:calculator@1.0.0
wasm-world: calculator

sources:
  - src

output: component/calculator.wasm
wasm-browser-dir: generated
```

library 模式至少需要一个 [`#[WasmExport]`](wasm-export.md) 函数，不使用 `main()` 作为自动入口。

`wasm` 不是 boolean 开关，`wasm: true` 和 `wasm: false` 都是无效配置。WASM 项目省略 `target-platform` 时默认使用 `wasm32-wasip2`。详细的工具链安装、运行方法、浏览器 Host 和平台限制见[编译到 WebAssembly](wasm.md)。

## name 与 output 的差异

`name` 和 `output` 都可以影响最终产物名称，但语义不同：

- `name` 只设置产物文件名，不设置输出目录。
- `output` 设置完整输出路径，等价于命令行 `-o` / `--output`。
- `name` 不会按 YAML 文件所在目录解析；产物默认生成在执行编译命令时的当前工作目录。
- `output` 如果包含目录部分，会同时设置输出目录和文件名；相对路径按 YAML 文件所在目录解析。
- 同时配置 `output` 和 `name` 时，以 `output` 为准。

例如：

```yaml
name: tetris
sources:
  - main.php
```

执行：

```bash
./tpc examples/tetris-sdl/project.yml
```

会生成：

```text
./tetris
```

而不是：

```text
examples/tetris-sdl/tetris
```

如果希望显式输出到 YAML 目录下，应使用 `output`：

```yaml
output: tetris
sources:
  - main.php
```

## 优先级

命令行参数 > YAML 配置 > 默认值。

例如，YAML 中设置了 `cxx-std: c++17`，但命令行传入 `--cxx-std=c++20`，最终使用 `c++20`。

## 条件 sources

`PHP_VERSION` 和 `PHP_VERSION_ID` 根据项目的 `php-version` 判断，命令行 `--php-version` 可以覆盖它。选择目标语法版本不会切换宿主 PHP 路径。启用 [PHP Builder](php-builder.md) 时，此值还用于选择 php-src 分支。

`sources` 支持按条件加载。字符串写法保持兼容；需要条件时使用 `if` 和 `path`。`if` 与 `path` 是同一条 source 的映射字段，顺序无关；推荐将 `if` 写在前面，便于先看到加载条件。

```yaml
sources:
  - main.php
  - if: PHP_VERSION_ID >= 80400
    path: compat/php84.php
  - if: PHP_VERSION >= "8.4.0"
    path: compat/php84-version.php
  - if: PHP_VERSION_ID >= 80200 && PHP_VERSION_ID < 80400
    path: compat/php82.php
  - if: PHP_OS_FAMILY == "Linux"
    path: platform/linux.php
```

条件左值仅支持 `PHP_VERSION_ID`、`PHP_VERSION`、`PHP_OS_FAMILY` 3 种常量。支持使用 `&&`、`||`、`!` 和括号组合多个条件。
条件为 `false` 时该 `source` 会被跳过，跳过项不要求文件存在。此能力仅适用于 `YAML` 配置文件，不提供对应命令行参数。

### PHP_VERSION_ID
条件右值必须是合法的 PHP 版本 ID 数字。`PHP_VERSION_ID` 会先转换为 `PHP_VERSION` 字符串再进行比较，例如 `80400` 转为 `8.4.0`。

### PHP_VERSION
条件右值必须是合法的 PHP 版本号字符串。操作符支持：`<`、`lt`、`<=`、`le`、`>`、`gt`、`>=`、`ge`、`==`、`=`、`eq`、`!=`、`<>`、`ne`。
内部使用 `version_compare()` 处理。

### PHP_OS_FAMILY
条件右值必须是合法的操作系统族名字符串：`Windows`、`BSD`、`Darwin`、`Solaris`、`Linux`、`Unknown`。操作符仅支持：`==`、`!=`。

## 不使用 YAML 配置文件

也可以直接编译单个 PHP 文件或目录，无需创建 YAML 配置文件：

```shell
# 编译单个文件
./tpc hello.php -O2

# 使用自定义 YAML 文件名
./tpc myproject.yml -O2

# 编译整个目录
./tpc myproject/ -O2 -o myapp
```
