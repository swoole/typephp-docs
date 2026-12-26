# TypePHP Installer (tpi)

Use `tpi` to set up a TypePHP development environment on Linux or macOS. It installs system dependencies and build tools, then builds PHP with Embed support, PHPX, and the TypePHP compiler (`tpc`) from source. You can also select Swoole, other PHP extensions, and the Python bridge (`phpy`).

If you already have PHP and want to run `tpc.php` in a project, see [Composer](composer.md). On Windows, follow the [Windows setup guide](windows.md).

## Download tpi

Choose the file for your system from [TypePHP Releases](https://github.com/swoole/typephp/releases). Run `uname -m` to check your CPU architecture.

| System | x86_64 | ARM64 (aarch64 or arm64) |
| --- | --- | --- |
| Linux | `tpi-linux-x64` | `tpi-linux-arm64` |
| macOS | `tpi-darwin-x64` | `tpi-darwin-arm64` |

This example downloads the Linux x86_64 installer. For other platforms, set `asset` to the filename in the table.

```bash
asset=tpi-linux-x64
curl -fL "https://github.com/swoole/typephp/releases/latest/download/$asset" -o tpi
```

Find the original filename (for example, `tpi-linux-x64`) in the matching [release](https://github.com/swoole/typephp/releases). Run `sha256sum tpi` on Linux or `shasum -a 256 tpi` on macOS. Compare the result with the SHA-256 digest of that asset. If the release includes `SHA256SUMS`, you can also use the corresponding entry there. If the web page hides the digest, find the asset by name in the [latest release metadata](https://api.github.com/repos/swoole/typephp/releases/latest) and compare the hex digits after `sha256:` in its `digest` field. Continue only if the values match.

```bash
chmod +x tpi
./tpi --version
```

## Interactive installation

Select PHP 8.4 or 8.5 when building `tpc`. The installer also lists 8.6, but it runs `bin/tpc.php` with the selected PHP to build the compiler. The current compiler cannot run on PHP 8.6.

Linux requires `apt-get`, `dnf`, or `yum`. macOS requires Homebrew. This command opens the English interface and requests one build job.

```bash
./tpi --lang en --job 1
```

1. In **Components**, use the arrow keys to move and press Space to select components and extensions. To build `tpc`, keep PHP, PHPX, and `tpc` selected. Skip `phpy` if you don’t need Python.
2. Press `Tab` to switch to **Configuration**. Press `Enter` to edit the install path, PHP version, or build jobs. The default path is `~/.typephp` and the default PHP version is 8.5.
3. Choose **Start Installation**, review your settings, then choose **Confirm & Start Installation**. Enter your `sudo` password if prompted to install system dependencies.

On the selection screen, press `l` to switch languages. Use `Esc` to go back. During installation, pressing `q` or `Ctrl+C` cancels the current task.

## Non-interactive installation

`--yes` installs all components in sequence, including `phpy`. Combine it with `--dry-run` to preview the commands. Using `--dry-run` alone still opens the interactive interface.

```bash
./tpi --lang en --yes --dry-run --php-version 8.5 --job 1
```

Check the install path, PHP version, and job count before removing `--dry-run`. If you’ve used the interactive installer before, check the saved settings first. They can override `--php-version` and `--job`.

```bash
./tpi --lang en --yes --php-version 8.5 --job 1
```

| Option | Usage |
| --- | --- |
| `--php-version 8.5` | Select PHP. Use 8.4 or 8.5 to build `tpc`. |
| `--zts` | Build thread-safe PHP and enable Swoole thread support. |
| `--job N` | Set the number of parallel build jobs. Defaults to the available logical CPU count. |
| `--no-sudo` | Skip `sudo`. The current user needs permission to install the selected components. |
| `--lang en` | Use English. For Chinese, use `--lang zh`. |
| `--version` | Print the installer version and exit. |

## Verify the installation

This example assumes you installed PHP 8.5, PHPX, and `tpc`. Adjust the paths if you chose a different directory or PHP version. These settings apply to the current shell and its child processes.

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

Check that PHP reports the expected version and that the output of `--php-sapis` includes `embed`. The last command should print the TypePHP compiler version. See [Environment Variables](environment-variables.md) for more path settings.

## Configuration and logs

Set these variables before starting `tpi`. Saved settings override the corresponding environment values and the `--job` and `--php-version` options. The installer applies `--zts` after loading the saved configuration.

| Variable | Purpose |
| --- | --- |
| `TPI_PREFIX`, `TPI_INSTALL_DIR` | Installation root. The first nonempty value wins. The default is `~/.typephp`. |
| `TPI_PROXY` | Download proxy. Falls back to `HTTPS_PROXY` and then `https_proxy`. |
| `TPI_GITHUB_MIRROR` | URL prefix for source downloads. The mirror must accept the original host and path without the scheme, such as `github.com/owner/repo/…`. |
| `TPI_LANG` | Interface language, `zh` (default) or `en`. An explicit `--lang` takes precedence. |
| `TPI_JOB` | Number of build jobs, as a positive integer. |
| `TPI_PHP_VERSION` | Target PHP version, such as `8.5`. |
| `TPI_PHP_ZTS` | Set to `1`, `true` or `yes` to enable thread safety. |
| `TPI_SWOOLE_ENABLED` | Set to `0` or `false` to disable Swoole. |
| `TPI_SWOOLE_OPTIONS` | Comma- or space-separated Swoole configure flags supported on this platform. |
| `TPI_PHP_EXTENSIONS`, `TPI_PECL_EXTENSIONS` | Optional dynamic extension names, such as `ffi,imagick`. Both set the same list. If both are nonempty, the latter replaces the former. |

The installer selects static extensions based on the PHP version and Swoole options. The extension name list controls dynamic extensions only.

If an option has no effect, check the saved settings in `config.json`. If installation fails, review `tpi.log`. Both files are in the same directory.

- Linux defaults to `~/.config/tpi/` or uses `$XDG_CONFIG_HOME/tpi/` if `XDG_CONFIG_HOME` is set.
- macOS uses `~/Library/Application Support/tpi/`.
