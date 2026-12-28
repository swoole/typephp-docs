# TypePHP 安装器（tpi）

在 Linux 或 macOS 上第一次搭建 TypePHP 开发环境时，可以用 `tpi` 安装系统依赖和编译工具，再从源码构建 PHP（含 Embed）、PHPX 和 TypePHP 编译器 `tpc`。你还可以选择 Swoole、其他 PHP 扩展和 Python 桥接扩展 `phpy`。

已有 PHP 环境、只想在项目中使用 `tpc.php`，请参阅 [Composer 安装](composer.md)。Windows 用户请参阅 [Windows 环境](windows.md)。

## 下载 tpi

在 [TypePHP Releases](https://github.com/swoole/typephp/releases) 中选择对应的文件。用 `uname -m` 可以查看 CPU 架构。

| 系统 | x86_64 | ARM64（aarch64 或 arm64） |
| --- | --- | --- |
| Linux | `tpi-linux-x64` | `tpi-linux-arm64` |
| macOS | `tpi-darwin-x64` | `tpi-darwin-arm64` |

以下以 Linux x86_64 为例。其他平台只需按上表替换 `asset` 的值。

```bash
asset=tpi-linux-x64
curl -fL "https://github.com/swoole/typephp/releases/latest/download/$asset" -o tpi
```

在 [Releases](https://github.com/swoole/typephp/releases) 找到下载版本的原始文件名（如 `tpi-linux-x64`）。Linux 运行 `sha256sum tpi`，macOS 运行 `shasum -a 256 tpi`。将结果与该附件的 SHA-256 摘要比对，发布页提供 `SHA256SUMS` 时也可读取其中对应的记录。若页面未显示摘要，可在[最新发布信息](https://api.github.com/repos/swoole/typephp/releases/latest)中按原文件名查找附件，核对 `digest` 字段中 `sha256:` 后的十六进制值。确认一致后再执行以下命令。

```bash
chmod +x tpi
./tpi --version
```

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
| `--version` | 显示安装器版本并退出。 |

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
