# TypePHP 安装器（tpi）

在 Linux 或 macOS 上第一次搭建 TypePHP 开发环境时，可以用 `tpi` 安装系统依赖和编译工具，再从源码构建 PHP（含 Embed）、PHPX 和 TypePHP 编译器 `tpc`。你还可以选择 Swoole、其他 PHP 扩展和 Python 桥接扩展 `phpy`。

已有 PHP 环境、只想在项目中使用 `tpc.php`，请参阅 [Composer 安装](composer.md)。Windows 用户请参阅 [Windows 环境](windows.md)。

## 下载并校验 tpi

在 [TypePHP Releases](https://github.com/swoole/typephp/releases) 选择要安装的 TypePHP 版本，下载对应平台的 `tpi` 压缩包。文件名中的 `vX.Y.Z` 是发布标签。运行 `uname -m` 查看 CPU 架构。

| 系统 | x86_64 | ARM64（aarch64 或 arm64） |
| --- | --- | --- |
| Linux | `tpi_vX.Y.Z_linux_x64.tar.gz` | `tpi_vX.Y.Z_linux_arm64.tar.gz` |
| macOS | `tpi_vX.Y.Z_macos_x64.tar.gz` | `tpi_vX.Y.Z_macos_arm64.tar.gz` |

以下命令会从同一个 Release 下载压缩包和 `SHA256SUMS`，只校验所选的压缩包。将 `vX.Y.Z` 换成实际标签，保留开头的 `v`。按上表将 `platform` 设为 `linux_x64`、`linux_arm64`、`macos_x64` 或 `macos_arm64`。

```bash
version=vX.Y.Z
platform=linux_x64
name="tpi_${version}_${platform}"
url="https://github.com/swoole/typephp/releases/download/$version"

curl -fLO "$url/$name.tar.gz" &&
curl -fLO "$url/SHA256SUMS" &&
if [ "$(uname -s)" = Darwin ]; then
    grep -F "  ./$name.tar.gz" SHA256SUMS | shasum -a 256 -c -
else
    grep -F "  ./$name.tar.gz" SHA256SUMS | sha256sum -c -
fi
```

**校验通过后**，在同一终端解压并进入同名目录。目录中包含可执行文件 `tpi`、英文说明 `README.md`、中文说明 `README-CN.md` 和授权协议 `LICENSE`。

```bash
tar -xzf "$name.tar.gz"
cd "$name"
./tpi --version
```

如果旧版 Release 只提供单个 `tpi` 二进制文件，请按该版本的说明安装。

## 选择 TypePHP 和 PHPX 版本

运行 `./tpi --version` 可以查看将要安装的 TypePHP 和 PHPX 版本。`--php-version` 单独选择 PHP 运行时版本。

- **发布版**使用与压缩包同一标签的 TypePHP，并安装该标签下 `composer.json` 为 `swoole/phpx` 指定的精确版本。要切换 TypePHP 版本，请下载目标版本的安装器。
- **开发版**默认从 TypePHP 和 PHPX 的 `master` 分支安装。要构建开发版，请检出没有发布标签的 TypePHP 提交，在 `tools/installer` 目录中运行 `make -j1 build`。

切换版本时，建议同时勾选 PHPX 和 `tpc`。如果只选 `tpc`，而已编译的 PHPX 版本不匹配，安装器会提示先构建所需版本的 PHPX。

## 交互式安装

构建 `tpc` 时请选择 PHP 8.4 或 8.5。安装器也列出了 8.6，但它会用所选 PHP 运行 `bin/tpc.php` 来构建编译器，而当前编译器不支持在 PHP 8.6 上运行。

Linux 需要 `apt-get`、`dnf` 或 `yum`，macOS 需要 Homebrew。运行以下命令打开中文界面，示例将编译任务数设为 1。

```bash
./tpi --lang zh --job 1
```

1. 在「组件清单」中用方向键移动，按空格勾选组件和扩展。需要生成 `tpc` 时，保留 PHP、PHPX 和 `tpc`。不使用 Python 时可以跳过 `phpy`。
2. 按 `Tab` 切换到「配置选项」，按 `Enter` 编辑安装路径、PHP 版本和并发设置。默认安装路径为 `~/.typephp`，默认 PHP 版本为 8.5。
3. 选择「开始安装」，在确认页核对配置，选择「确定开始安装」。安装系统依赖时，按提示输入 `sudo` 密码。

在选择界面按 `l` 切换中英文，按 `Esc` 返回。安装时按 `q` 或 `Ctrl+C` 会取消当前任务。

## 非交互式安装

`--yes` 会按顺序安装全部组件，包括 `phpy`。只想预览命令时，同时传入 `--dry-run` 和 `--yes`。单独传入 `--dry-run` 仍会打开交互界面。

```bash
./tpi --lang zh --yes --dry-run --php-version 8.5 --job 1
```

确认安装目录、PHP 版本和并发数后，去掉 `--dry-run` 执行安装。若之前使用过交互界面，请先检查保存的配置，它可能覆盖 `--php-version` 和 `--job`。

```bash
./tpi --lang zh --yes --php-version 8.5 --job 1
```

| 参数 | 用法 |
| --- | --- |
| `--php-version 8.5` | 选择 PHP 版本。构建 `tpc` 时使用 8.4 或 8.5。 |
| `--zts` | 构建线程安全版 PHP，并启用 Swoole 线程支持。 |
| `--job N` | 设置并行编译任务数，默认取系统可用的逻辑 CPU 数。 |
| `--no-sudo` | 不调用 `sudo`，当前用户需具备安装权限。 |
| `--lang zh` | 使用中文界面，英文界面用 `--lang en`。 |
| `--version` | 显示安装器对应的 TypePHP 和 PHPX 版本并退出。 |

## 验证安装

以下示例假设已安装 PHP 8.5、PHPX 和 `tpc`。如果更改过安装目录或 PHP 版本，请相应调整路径。环境变量只对当前终端及其子进程生效。

```bash
export PHP_HOME="$HOME/.typephp/php-8.5"
export PHPX_HOME="$HOME/.typephp/src/phpx"
export PATH="$HOME/.typephp/bin:$PHP_HOME/bin:$PATH"

case "$(uname -s)" in
  Linux)  export LD_LIBRARY_PATH="$PHP_HOME/lib:$PHPX_HOME/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" ;;
  Darwin) export DYLD_LIBRARY_PATH="$PHP_HOME/lib:$PHPX_HOME/lib${DYLD_LIBRARY_PATH:+:$DYLD_LIBRARY_PATH}" ;;
esac

php -v
php-config --php-sapis
tpc --version
```

检查 PHP 版本是否符合预期，`--php-sapis` 的输出中应包含 `embed`，最后一条命令应打印 TypePHP 编译器版本。更多路径设置见[环境变量](environment-variables.md)。

## 升级与源码缓存

`tpi` 在安装目录下的 `src/typephp/` 和 `src/phpx/` 中用 `.tpi-ref` 记录各自的分支或标签。再次安装时，若版本变化或旧目录缺少标记，安装器会重新下载对应源码并替换该目录。**升级前请备份这些目录中的本地修改。**

开发版也会复用缓存。要获取 `master` 的最新提交，请在安装确认页选择「清理源码包」，选中要更新的 `typephp` 或 `phpx`，清理后重新安装。

## 配置与日志

可以在启动 `tpi` 前设置以下环境变量。交互界面保存的同名配置会覆盖环境变量以及 `--job`、`--php-version`。`--zts` 在读取配置后生效。

| 变量 | 用途 |
| --- | --- |
| `TPI_PREFIX`、`TPI_INSTALL_DIR` | 安装根目录。按左到右取首个非空值，默认 `~/.typephp`。 |
| `TPI_PROXY` | 下载代理。未设置时依次读取 `HTTPS_PROXY`、`https_proxy`。 |
| `TPI_GITHUB_MIRROR` | 源码下载镜像前缀。镜像须接受去掉协议后的完整路径，例如 `github.com/组织/仓库/…`。 |
| `TPI_LANG` | 界面语言，可选 `zh`（默认）或 `en`。`--lang` 优先。 |
| `TPI_JOB` | 编译任务数，填写正整数。 |
| `TPI_PHP_VERSION` | 目标 PHP 版本，例如 `8.5`。 |
| `TPI_PHP_ZTS` | 设为 `1`、`true` 或 `yes` 启用线程安全模式。 |
| `TPI_SWOOLE_ENABLED` | 设为 `0` 或 `false` 关闭 Swoole。 |
| `TPI_SWOOLE_OPTIONS` | 指定当前平台支持的 Swoole configure 开关，多个开关用逗号或空格分隔。 |
| `TPI_PHP_EXTENSIONS`、`TPI_PECL_EXTENSIONS` | 指定可选动态扩展名，例如 `ffi,imagick`。两者设置同一份列表，同时非空时后者覆盖前者。 |

静态扩展由安装器根据 PHP 版本和 Swoole 选项选择。扩展名列表只控制动态扩展。

`config.json` 保存安装选项，`tpi.log` 记录安装过程。遇到参数未生效或安装失败时，可到以下目录查看这两个文件。

- Linux 默认使用 `~/.config/tpi/`。若设置了 `XDG_CONFIG_HOME`，则使用 `$XDG_CONFIG_HOME/tpi/`。
- macOS 使用 `~/Library/Application Support/tpi/`。
