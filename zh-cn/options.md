## 编译参数

TypePHP 编译器支持命令行参数和 [YAML 配置文件](project-yml.md) 两种方式指定编译选项。命令行参数优先级最高，其次是 YAML 配置，最后是默认值。

`PHP_HOME`、`PHPRC` 等进程环境设置见[环境变量](environment-variables.md)。

### 用法

```shell
php vendor/bin/tpc.php <file/dir/config.yml> [options]
```

原生项目也可直接传入 [`project.xml`](cxx.md)。该入口有独立的参数规则。

### Bash 自动补全

目前只支持 Bash。单独运行 `--generate-completion=bash` 可输出补全脚本。以下命令在当前会话中加载脚本。

```bash
source <(php vendor/bin/tpc.php --generate-completion=bash)
```

脚本为 `tpc`、`./tpc`、`tpc.php`、`bin/tpc.php` 和 `./bin/tpc.php` 注册补全。在 `php vendor/bin/tpc.php` 命令行上，Bash 识别的命令名是 `php`，不会自动使用这套补全。

其他独立子命令见 [Python IDE 辅助文件](python-ide-helper.md)和 [Python 转换](python-convert.md)。

### 在编辑器中使用 TypePHP MCP

[TypePHP MCP 服务](https://github.com/swoole/typephp/tree/master/tools/typephp-mcp) 可通过标准输入输出连接 MCP 客户端。按仓库说明构建服务后，将客户端启动命令指向 `typephp_mcp`（Windows 为 `typephp_mcp.exe`），把 `TYPEPHP_MCP_ROOT` 设为含 `bin/tpc.php` 和 `docs/` 的编译器源码根目录。

用 `search_docs` 查阅编译器文档，用 `get_example` 查看示例。`check_code` 使用 `--dry` 检查到 C++ 代码生成阶段。要确认编译、链接和运行结果，还需实际构建和测试项目。

## 命令行参数

### `-O, --optimize <level>` — 优化级别

- 取值范围：`0` ~ `3`，默认 `0`
- `-O0`：不优化，编译速度最快，适合调试
- `-O2`：常用的发布优化级别，平衡编译时间和运行性能
- `-O3`：最高优化级别，激进的函数内联和向量化

```shell
./tpc app.php -O2
```

### `-o, --output <file>` — 输出文件路径

默认使用入口文件或目录的基本名。构建二进制时生成可执行文件，构建扩展时生成 `.so`/`.dll`。

`--output` 可以只指定文件名，也可以包含目录。YAML 配置中的 `output` 与该参数等价；`name` 只设置文件名，不改变输出目录。

```shell
./tpc src/ -o myapp
./tpc src/ -o build/myapp
```

### `-m, --mode <mode>` — 构建模式

- `bin`（默认）：编译为独立的可执行文件
- `lib`：编译为可供其他 TypePHP 项目链接的动态库
- `ext`：编译为 PHP 扩展（`.so`/`.dll`）

```shell
./tpc myext/ -m ext -o myext
./tpc project.yml -m lib
```

### `-r, --run` — 构建成功后运行

在 `--` 后传入程序参数。例如 `php vendor/bin/tpc.php hello.php --job 1 --run -- Alice` 会把 `Alice` 传给生成的程序。

### `--php-version <8.4|8.5>` — 目标 PHP 语法版本

默认使用 `8.5`。此参数控制可接受的源码语法和项目配置中 `PHP_VERSION`、`PHP_VERSION_ID` 的条件判断。它不会切换宿主 PHP 安装路径。启用 [PHP Builder](php-builder.md) 后，它也选择 php-src 分支，此时主次版本必须与运行编译器的 PHP 一致。

### `--compiler <command>` — 选择 C++ 编译器

可以传入命令名或绝对路径，例如 `--compiler clang++`。对应的 YAML 键是 `cpp-compiler`。Windows 下使用 `--compiler clang-cl` 可保留 MSVC ABI，详见 [Windows 环境](windows.md)。

### `--no-progress` — 逐行显示进度

关闭动态进度条，逐文件输出构建进度，适合 CI 和日志重定向。例如 `php vendor/bin/tpc.php project.yml --job 1 --no-progress`。

### `--full-static` — 完全静态链接

仅支持 `bin`，不能与 Nano 一起使用。需要 PHPX 目录下的 `full-static/sdk`（含静态 PHP、PHPX、头文件和 musl 启动文件）以及支持目标架构的 Clang。准备好 SDK 后可运行 `./tpc hello.php --full-static --job 1`。若只想构建私有 PHP 运行时，参见 [PHP Builder](php-builder.md)。

### `--sapi <embed|cli|fpm>` — PHP SAPI

选择 `mode: bin` 可执行文件使用的 PHP SAPI，默认是 `embed`。多个目标使用逗号分隔：

```shell
./tpc project.yml --sapi=embed,cli,fpm --php-builder
```

`cli` 和 `fpm` 不是 mode，并且必须配合 `php-builder`。多个目标会分别生成带
`-embed`、`-cli`、`-fpm` 后缀的程序。

### `--entry <file>` — CLI 入口脚本

指定 CLI SAPI 启动时由 Zend VM 执行的内嵌 PHP 主脚本。只要 `sapi` 包含 `cli`
就必须设置；未选择 `cli` 时该参数不生效，并输出 warning。

```shell
./tpc src/functions.php --sapi=cli --entry=bin/app.php --php-builder
```

### `--php-builder[=<config>]` — 从 php-src 构建 PHP

启用不依赖宿主机 PHP 运行时的私有静态 PHP 构建。不带值时使用默认配置 `{}`：

```shell
./tpc hello.php --php-builder
```

显式配置使用 YAML 字段和分号分隔，必须整体加引号：

```shell
./tpc project.yml \
    --sapi=cli \
    --entry=bin/app.php \
    --php-builder='extensions: [swoole, mongodb]; zts: on'
```

`sapi` 不属于 `php-builder`，应始终通过独立的 `--sapi` 设置。完整语义、平台限制、
缓存和扩展收集规则见 [PHP Builder 与 SAPI](php-builder.md)。

### `--proxy <url>` — 网络代理

为下载 PHP、PECL 扩展及其他网络操作设置 HTTP(S) 或 SOCKS 代理。它是全局选项，
不属于 `php-builder`：

```shell
./tpc project.yml --proxy=socks5h://127.0.0.1:1080 --php-builder
```

### `-d, --debug` — 调试模式

自动禁用优化并添加调试符号（`-g`），便于使用 GDB/LLDB 调试生成的二进制文件。

```shell
./tpc app.php -d
```

### `--sanitize <type>` — Sanitizer

在生成的 C++ 代码中启用编译器 Sanitizer，用于检测内存错误和未定义行为。

- `address` — AddressSanitizer（内存越界、use-after-free 等）
- `undefined` — UndefinedBehaviorSanitizer（整数溢出、空指针等）

```shell
./tpc app.php --sanitize=address
```

### `--profile` — CPU 性能分析

基于 gperftools（仅 Linux）。在生成的二进制中插入性能分析探针并自动链接 `-lprofiler`，运行后生成 `{target}.prof` 数据文件。启用后自动强制重编译 misc 文件以确保编译宏生效。

```shell
./tpc app.php --profile
./app                                    # 运行后生成 app.prof
```

使用编译器内置的 pprof 分析功能（默认 web 模式，自动打开浏览器）：

```shell
./tpc app.prof
```

### `-j, --job <num>` — 并行编译任务数

控制同时编译的 C++ 文件数量，类似 `make -j`。默认值为 `4`。在 CPU 核心数较多的机器上可适当增大。

```shell
./tpc app.php -j8
```

### `--no-literal-strings` — 禁用字符串字面量优化

默认情况下，编译器将字面量字符串优化为 `const char*` 指针以提升性能。某些场景下（如需要 `zend_string` 兼容性）可能需要关闭此优化。

```shell
./tpc app.php --no-literal-strings
```

### `-I <dir>, --include-path <dir>` — C++ 头文件搜索路径（可重复）

将指定目录追加到 C++ 编译器的 include 搜索路径末尾。系统默认路径（PHP 头文件、PHPX 头文件）始终优先，用户路径追加在其后。

允许多次指定以添加多个目录：

```shell
# 添加多个 include 目录
./tpc app.php -I /opt/mylib/include -I ../shared/headers -O2

# 长格式等价写法
./tpc app.php --include-path /opt/mylib/include --include-path ../shared/headers
```

### `-D <macro>, --define <macro>` — C++ 预处理器宏（可重复）

等价于在 C++ 代码中使用 `#define`，用于条件编译、功能开关等场景。使用 `name=value` 格式，`=` 后的值可选。

编译时自动适配编译器：GCC/Clang 使用 `-D<macro>`，MSVC 使用 `/D<macro>`。

```shell
# 定义宏控制功能开关
./tpc app.php -D ENABLE_LOGGING=1 -D DEBUG_LEVEL=3 -O2

# 长格式等价写法
./tpc app.php --define ENABLE_LOGGING=1 --define DEBUG_LEVEL=3
```

### `--march <arch>` — 目标 CPU 指令集

指定生成代码的目标 CPU 指令集，等价于 GCC 的 `-march=<arch>`。

常用：
  - `native` — 自动优化为当前 CPU
  - `x86-64-v3` / `x86-64-v4` — x86-64 微架构级别
  - `armv8-a` / `armv9-a` — ARM 架构

```shell
# 优化当前机器
./tpc app.php --march=native -O2

# 指定目标架构
./tpc app.php --march=x86-64-v3 -O2
```

> 仅适用 GCC/Clang，MSVC 请使用 `--cxx-flags`。

### `--target-platform <triple>` — 交叉编译目标平台

交叉编译，在编译和链接命令中追加 `--target=<triple>` 标志。适用于生成与当前主机不同架构/平台的二进制文件。

常用目标三元组示例：
  - `aarch64-linux-gnu` — ARM64 Linux
  - `aarch64-linux-android24` — Android API 24+，arm64-v8a
  - `arm64-apple-ios15.0` — iPhoneOS arm64，iOS 15+
  - `x86_64-w64-mingw32` — Windows x86-64 (MinGW)
  - `arm-linux-gnueabihf` — ARM32 Linux (hard float)

```shell
# 在 x86-64 主机上编译 ARM64 Linux 二进制
./tpc app.php --target-platform aarch64-linux-gnu -O2

# 交叉编译到 Windows (MinGW)
./tpc app.php --target-platform x86_64-w64-mingw32 -O2
```

> **注意**：GCC 交叉编译通常还需要安装对应的交叉编译工具链（如 `g++-aarch64-linux-gnu`）。Clang 自带交叉编译支持，只需指定 `--target` 即可。可通过 YAML 配置 `cpp-compiler` 指定交叉编译器路径。

Android 与 iPhoneOS 还需要对应平台 SDK、匹配的 PHPX SDK、sysroot 与链接参数，详见 [Android、iOS 与 macOS 原生应用](mobile-native.md)。

### `--nano` — 编译无 ZendVM 的原生程序

在 Linux、macOS、iOS 和 Android 目标上，将 PHP Nano、PHPX 与生成代码作为同一
个 C11/C++17 工程编译，最终程序不链接 `libphp`。Windows 仍链接完整的 PHP/PHPX
DLL，但会应用同样的 Nano 语言与能力限制。

```shell
vendor/bin/tpc.php --nano hello.php
./hello
```

非 Windows 的 Nano 支持 `bin` 和 `lib`：`bin` 生成包含 `main` 的可执行文件，
`lib` 生成由原生宿主初始化的共享库；不支持 `ext`。Nano 不能与 `--full-static`、
`-l` 或 `-L` 组合使用，C++ 标准必须为 C++17。依赖安装、库生命周期、受支持
API、静态扩展和 WASI 用法见 [Nano 原生编译](nano.md)。

### `--wasm[=profile]` — 编译到 WASI 0.2

将 TypePHP 程序编译为 WASI 0.2 Component。裸 `--wasm` 默认使用 `component` profile：

```shell
./tpc --wasm hello.php
./tpc --wasm=component hello.php
```

两种写法都只生成 `hello.wasm`，不需要 Jco。使用 Wasmtime 运行：

```shell
wasmtime hello.wasm
```

需要生成浏览器 ESM 时显式使用：

```shell
./tpc --wasm=browser hello.php
```

browser profile 要求 `jco` 位于 `PATH`。WASM 模式默认目标是 `wasm32-wasip2`；详细环境要求、`project.yml` 配置和运行方式见[编译到 WebAssembly](wasm.md)。


### `--lto` — 链接时优化（Link Time Optimization）

允许编译器在链接阶段跨编译单元进行优化，配合 `-O2`/`-O3` 可进一步提升运行时性能和减小二进制体积。编译器自动适配：GCC/Clang 使用 `-flto`，MSVC 使用 `/GL` + `/LTCG`。

⚠️ 会增加链接时间，建议仅在发布构建时使用。

```shell
# 生产环境启用 LTO
./tpc app.php -O2 --lto
```

### `--format` — clang-format 代码格式化

启用后，编译器在每个 C++ 文件生成后调用 `clang-format -i` 进行自动格式化。由于格式化会消耗额外时间，默认关闭。需要系统已安装 `clang-format`。

```shell
# 启用代码格式化
./tpc app.php --format
```

### `-l <lib>, --link-lib <lib>` — 链接库（可重复）

指定要链接的库，等价于 GCC 的 `-l<lib>`。实际传递给链接器的标志为 `-l<lib>`。允许多次指定以链接多个库。

```shell
# 链接多个库
./tpc app.php -lcurl -lssl -lcrypto -O2

# 长格式等价写法
./tpc app.php --link-lib curl --link-lib ssl --link-lib crypto
```

### `-L <dir>, --link-path <dir>` — 库搜索路径（可重复）

添加库文件的搜索路径，等价于 GCC 的 `-L<dir>`。实际传递给链接器的标志为 `-L<dir>`。用于链接非标准路径下的库文件。

```shell
# 添加库搜索路径并链接
./tpc app.php -L/usr/local/lib -L/opt/custom/lib -lmycustom -O2

# 长格式等价写法
./tpc app.php --link-path /usr/local/lib --link-path /opt/custom/lib
```

### `-f, --force` — 强制重新编译

即使存在编译缓存也强制重新编译所有文件。

```shell
./tpc app.php -f
```

### `--cxx-std <version>` — C++ 标准版本

默认使用 `c++17`。如果你的代码或依赖的库需要特定的 C++ 版本，可通过此参数指定。

```shell
./tpc app.php --cxx-std=c++20
```

### `--build-dir <dir>` — 构建目录

设置生成的 C++ 代码（`.cc`）、头文件、目标文件（`.o`）等构建中间产物的存放目录。默认目录为 `<项目根>/build`。

```shell
./tpc app.php --build-dir /tmp/mybuild
```

### `--tree-shaking` — 文件级可达性裁剪

默认关闭。仅用于普通 `bin` 构建，且 SAPI 只能是 `embed`。可配合 `--dry` 预览裁剪结果。

```shell
./tpc project.yml --tree-shaking --dry --job 1
```

如何限制裁剪范围、指定保留文件和查看回退原因，见[文件级可达性裁剪](tree-shaking.md)。

### `--dry` — 干运行模式

仅执行 PHP → C++ 代码的转译步骤，生成所有 C++ 源文件，但**不执行**编译和链接。适用于仅需审查生成的 C++ 代码或预先检查转译结果的场景。

```shell
./tpc app.php --dry
```

### `--stack-size` — 设置程序的栈预留大小（仅 Windows）

如果程序递归较深，可以在构建时为生成的 EXE 预留更大的栈。例如 `tpc project.yml --stack-size 32M`。也可以在项目文件中写 `stack-size: 32M`，命令行设置优先。

大小可以是正整数字节数，也可以带 `K` 或 `M` 后缀（分别按 1024 和 1048576 换算）。省略时使用链接器默认值。此选项只影响生成的 EXE，当前正在运行的编译器栈大小保持不变。

### `--no-console` — 隐藏控制台窗口（仅 Windows）

Windows 平台下，使用 `/SUBSYSTEM:WINDOWS` 链接，程序启动时不显示控制台窗口，适用于 GUI 应用程序。

```shell
./tpc gui-app.php --no-console
```


### `--no-color` — 禁用 ANSI 彩色输出

禁用终端的 ANSI 颜色转义序列，所有输出为纯文本。适用于日志重定向、不支持颜色的终端环境或 CI/CD 管道。

```shell
./tpc app.php --no-color -O2
```

### `-v, --version` — 显示版本信息

### `-h, --help` — 显示帮助信息

---

> 💡 多文件项目推荐使用 [YAML 配置文件](project-yml.md) 统一管理项目构建参数，文件名可以是 `project.yml`，也可以是任意传给编译器的 `*.yml`。
