# 安装 TypePHP

根据现有环境选择安装方式。

- 已有 PHP 8.4 或 8.5 和 Composer，可按[Composer 安装说明](composer.md)在项目中运行 `php vendor/bin/tpc.php`。需要时编译器会自动构建 PHPX。
- 在 Linux 或 macOS 上从头搭建环境，下载 [TypePHP 安装器（tpi）](installer.md) 的 `tpi_v*.tar.gz` 压缩包，从源码安装 PHP、配套的 PHPX、扩展和编译器。
- 在 Windows 上使用[预编译工具包](windows.md)。
- 已有匹配的 PHP Embed 和 PHPX 运行库，可按下文直接使用预编译的 `tpc`。示例使用 Linux。

路径设置见[环境变量](environment-variables.md)。

## 1. 下载 tpc

在 [Releases](https://github.com/swoole/typephp/releases) 中选择附件名含 `tpc_v` 的版本。部分版本只提供安装器。Linux 和 macOS 需要匹配操作系统、CPU 架构和宿主机 PHP 版本。Windows 工具包自带 PHP，按文件名选择所需版本。

下载后解压，例如：

```bash
mkdir -p "$HOME/typephp"
cd "$HOME/typephp"
tar -xf /path/to/tpc_v*_linux_x64_php8.4.*-zts.tar.gz
cd tpc_v*_linux_x64_php8.4.*-zts
chmod +x tpc
```

示例中的版本号以 Releases 页面实际文件名为准。Linux 和 macOS 同时提供 PHP 8.4
ZTS 和 PHP 8.5 ZTS 版本，文件名记录了构建使用的完整 PHP 版本。不要混用其他
操作系统、CPU 架构、PHP 版本或 ZTS/NTS ABI 的二进制文件。Windows 同时提供内置
PHP 8.4 和 PHP 8.5 的完整工具包，每套均包含匹配的 PHP/PHPX 运行时与 SDK。

Linux 和 macOS 压缩包只包含 `tpc`、中英文 README 和 LICENSE。编译器所需的
production Composer 依赖已经通过 `embedded-files` 嵌入 `tpc`，无需执行
`composer install`，也不需要磁盘上的 `vendor` 目录。

TypePHP 生成的是当前平台的原生可执行程序，不是 PHP 字节码。

## 2. 检查 PHP Embed

TypePHP 二进制模式需要 PHP Embed SAPI。推荐使用 PHP 8.4，并确保 PHP、头文件、`php-config` 和 `libphp.so` 来自同一次 PHP 构建。

设置 PHP 安装前缀：

```bash
export PHP_HOME=/opt/php-8.4
```

检查 PHP 版本和配置：

```bash
"$PHP_HOME/bin/php" -v
"$PHP_HOME/bin/php-config" --version
"$PHP_HOME/bin/php-config" --php-sapis
"$PHP_HOME/bin/php-config" --lib-dir
```

`--php-sapis` 应包含 `embed`，PHP lib 目录中应存在：

```bash
test -f "$PHP_HOME/lib/libphp.so"
```

典型的 PHP configure 配置包含：

```text
--enable-embed=shared
```

如果使用 ZTS，则 PHPX 和 `tpc` 所使用的 PHP 头文件、库也必须属于同一 ZTS 构建。不要混用不同 PHP 主次版本、ZTS/NTS 或 Debug/Release ABI 的文件。

## 3. 检查 PHPX

PHPX 需要使用上一步同一套 PHP 编译。PHPX 依赖 GMP 和 MPFR；以 Ubuntu / Debian 为例：

```bash
sudo apt-get update
sudo apt-get install -y \
    build-essential cmake pkg-config \
    libgmp-dev libmpfr-dev
```

如果尚未编译 PHPX，可以执行：

```bash
git clone https://github.com/swoole/phpx.git /opt/phpx

cmake -S /opt/phpx -B /opt/phpx/build \
    -DCMAKE_BUILD_TYPE=Release \
    -DBUILD_TESTS=OFF \
    -Dphp_dir="$PHP_HOME"

cmake --build /opt/phpx/build --parallel 4 --target phpx
```

设置 PHPX 路径并检查结果：

```bash
export PHPX_HOME=/opt/phpx
test -f "$PHPX_HOME/lib/libphpx.so"
```

`PHPX_HOME` 必须指向 PHPX 源码根目录，其中应包含：

```text
$PHPX_HOME/CMakeLists.txt
$PHPX_HOME/include/
$PHPX_HOME/src/misc/
$PHPX_HOME/lib/libphpx.so
```

除了链接 `libphpx.so`，TypePHP 还会使用 PHPX 的头文件和 `src/misc` 源文件，因此不能只保留单独一个 `.so` 文件。

## 4. 配置环境变量

当前终端可以直接设置：

```bash
export PHP_HOME=/opt/php-8.4
export PHPX_HOME=/opt/phpx
export PATH="$HOME/typephp:$PATH"
export LD_LIBRARY_PATH="$PHP_HOME/lib:$PHPX_HOME/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

如果希望长期使用，可将这些配置加入 `~/.bashrc` 或对应 shell 配置文件。

也可以使用系统动态库配置。创建 `/etc/ld.so.conf.d/typephp.conf`：

```text
/opt/php-8.4/lib
/opt/phpx/lib
```

然后刷新缓存：

```bash
sudo ldconfig
```

`LD_LIBRARY_PATH` 和 `ldconfig` 选择一种即可。开发环境通常使用前者，固定部署环境可使用后者。

## 5. 验证动态库

在运行 `tpc` 前检查动态链接结果：

```bash
ldd "$HOME/typephp/tpc" | grep -E 'libphp(x)?\.so'
```

正常情况下应看到 `libphp.so` 和 `libphpx.so` 都解析到预期目录，例如：

```text
libphpx.so => /opt/phpx/lib/libphpx.so
libphp.so  => /opt/php-8.4/lib/libphp.so
```

如果显示 `not found`，请先修正 `LD_LIBRARY_PATH` 或 `ldconfig`。二进制 `tpc` 在进入主程序前就需要加载这两个库，无法在缺库时自行修复环境。

## 6. 查看编译器

```bash
tpc --version
tpc --help
```

也可以在解压目录中直接执行：

```bash
./tpc --version
./tpc --help
```

基本命令格式：

```text
tpc <PHP 文件、目录或 project.yml> [选项]
```

## 7. 编译第一个程序

创建 `hello.php`：

```php
<?php

function main(): void
{
    echo "Hello TypePHP\n";
}
```

编译并运行：

```bash
tpc hello.php -O2 -o hello
./hello
```

预期输出：

```text
Hello TypePHP
```

复杂项目建议使用 `project.yml`：

```yaml
name: my-app
version: 1.0.0

sources:
  - src
  - main.php

build-dir: build
```

```bash
tpc project.yml -O2
```

完整说明见[编译项目](compile.md)、[命令行参数](options.md)和 [project.yml 配置](project-yml.md)。

## 常见问题

### tpc: command not found

使用完整路径运行，或把 `tpc` 所在目录加入 `PATH`：

```bash
export PATH="$HOME/typephp:$PATH"
```

### error while loading shared libraries

使用 `ldd` 查看缺少的库：

```bash
ldd "$HOME/typephp/tpc" | grep 'not found'
```

确认 `PHP_HOME`、`PHPX_HOME` 和动态库搜索路径指向正确目录。

### libphpx.so 与 PHP ABI 不一致

使用 `$PHP_HOME/bin/php-config` 重新配置并编译 PHPX：

```bash
cmake -S "$PHPX_HOME" -B "$PHPX_HOME/build" \
    -DCMAKE_BUILD_TYPE=Release \
    -DBUILD_TESTS=OFF \
    -Dphp_dir="$PHP_HOME"

cmake --build "$PHPX_HOME/build" --parallel 4 --target phpx
```

## 其他安装方式

- [Composer](composer.md)：适用于 Linux 环境中已经有 PHP 和 Composer 的用户。优先使用已有 `libphp.so` / `libphpx.so`，缺少时可以由 `vendor/bin/tpc.php` 交互式自动构建。
- [Windows 环境](windows.md)：直接使用 TypePHP Windows 工具包，其中包含所需 DLL、PHP、PHPX 和已经编译好的 `tpc.exe`。
