# Building TypePHP Dependencies from Source on Windows

This guide is for cases where you build PHP, PHPX, and their dependencies yourself:
a custom PHP version, PHPX debugging, or validating a specific MSVC/PHP ABI
combination. If you only want to compile PHP programs with TypePHP, read
[Windows Environment](windows.md) instead and download the toolkit that already
contains PHP, PHPX, the DLLs, and `tpc.exe`. None of the steps below are needed
in that case.

> Paths below use `D:\workspace` as an example. Adjust version numbers and Visual
> Studio component IDs to your installation.

## 0. Check ABI consistency first

The most common Windows failures come from mismatched component ABIs. Keep these
four items consistent:

| Item | Requirement |
| --- | --- |
| Architecture | All x64 (or all x86; mixing is not recommended) |
| PHP version | PHP, the PHP devel pack, and PHPX use the same PHP version |
| Thread safety | PHP and PHPX are both ZTS, or both NTS |
| Toolchain | Both built with MSVC (VC17 / VS 2022), with matching Debug/Release type |

Trust the executable, not the directory name:

```powershell
D:\workspace\php-8.4.23\php.exe -v
D:\workspace\php-8.4.23\php.exe -r "echo 'ZTS=', PHP_ZTS, PHP_EOL;"
```

Recommended combination: PHP 8.4 ZTS x64, Visual Studio 2022 Build Tools
(MSVC 14.44), Windows SDK 10.0.26100.0.

## 1. Install Visual Studio Build Tools (no full IDE required)

TypePHP only needs the MSVC headers, libraries, and linker. You do **not** need a
full Visual Studio IDE (Community or Professional). The smaller
`Visual Studio Build Tools` package is sufficient:

- Download page: <https://visualstudio.microsoft.com/downloads/>, choose
  "Tools for Visual Studio" → "Build Tools for Visual Studio 2022".
- Direct installer: <https://aka.ms/vs/17/release/vs_buildtools.exe>

In the GUI, select **Desktop development with C++**, which includes the MSVC v143
toolset and a Windows SDK. For a minimal install, select only:

- `MSVC v143 - VS 2022 C++ x64/x86 build tools`
- `Windows 11 SDK (10.0.26100.0)` (or the version matching your PHP build)

A silent install is also possible. Component IDs vary across VS releases; if an
ID is not recognized, use the GUI selection instead:

```powershell
winget install --id Microsoft.VisualStudio.2022.BuildTools -e `
  --override "--quiet --wait --add Microsoft.VisualStudio.Component.VC.Tools.x86.x64 --add Microsoft.VisualStudio.Component.Windows11SDK.26100"
```

After installation, the MSVC toolset directory should exist, for example:

```text
C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Tools\MSVC\14.44.35207
C:\Program Files (x86)\Windows Kits\10\Lib\10.0.26100.0
```

For an MSVC build, start the terminal from "x64 Native Tools Command Prompt for
VS 2022". Clang with MSVC headers/libraries does not require `vcvars64.bat`; see
[Windows Environment](windows.md#installation-and-environment) for the environment
variables.

## 2. Download the PHP Windows binary package

Get the PHP runtime binaries from the official download page:

- Download: <https://www.php.net/downloads.php?os=windows> (the old address
  <https://windows.php.net/download/> redirects here)
- Choose the **Thread Safe** (ZTS) x64 Zip package, for example
  `php-8.4.23-Win32-vs17-x64.zip`. For an NTS PHPX build, choose the
  **Non Thread Safe** package. Use the file names shown on the page.

Extract it and add the directory to `PATH`:

```powershell
Expand-Archive .\php-8.4.23-Win32-vs17-x64.zip -DestinationPath D:\workspace\php-8.4.23
$env:PHP_HOME = 'D:\workspace\php-8.4.23'
$env:PATH = "$env:PHP_HOME;$env:PATH"

php -v
php -r "echo 'ZTS=', PHP_ZTS, PHP_EOL;"
```

Note the **full version number** (including the patch level) printed by `php -v`.
The devel pack in the next step must match it exactly.

## 3. Download the PHP Windows devel package (SDK)

The devel pack provides the headers and import libraries needed to build PHPX:

- Current releases: <https://downloads.php.net/~windows/releases/>
- Older releases: <https://downloads.php.net/~windows/releases/archives/>

Try both directories; for example, the PHP 8.4 series currently lives in
`archives/` and returns 404 from `releases/`. The file name follows
`php-devel-pack-<full-version>-Win32-vs17-x64.zip`. ZTS
archives have no `nts` marker; NTS archives include `-nts-`:

```text
php-devel-pack-8.4.23-Win32-vs17-x64.zip          # ZTS
php-devel-pack-8.4.23-nts-Win32-vs17-x64.zip      # NTS
```

Extract it and copy `include` and `lib` into the `SDK` subdirectory of the PHP
installation:

```powershell
$version = '8.4.23'   # exactly the version printed by php -v
$archive = "php-devel-pack-$version-Win32-vs17-x64.zip"
$extractDir = Join-Path $env:TEMP "php-devel-$version"
Expand-Archive $archive -DestinationPath $extractDir -Force

$sdkSource = Get-ChildItem $extractDir -Directory |
    Where-Object { Test-Path (Join-Path $_.FullName 'include\main\php.h') } |
    Select-Object -First 1
if ($null -eq $sdkSource) { throw 'PHP development archive has an unexpected layout' }

$sdkInclude = Join-Path $env:PHP_HOME 'SDK\include'
$sdkLib = Join-Path $env:PHP_HOME 'SDK\lib'
New-Item $sdkInclude, $sdkLib -ItemType Directory -Force | Out-Null
Copy-Item (Join-Path $sdkSource.FullName 'include\*') $sdkInclude -Recurse -Force
Copy-Item (Join-Path $sdkSource.FullName 'lib\*') $sdkLib -Force
```

Check that these files exist (`php8ts.lib` / `php8ts.dll` for ZTS, `php8.lib` /
`php8.dll` for NTS):

```text
%PHP_HOME%\SDK\include\main\php.h
%PHP_HOME%\SDK\lib\php8ts.lib
%PHP_HOME%\php8ts.dll
```

## 4. Build GMP and MPFR with vcpkg

PHPX depends on GMP, GMPXX, and MPFR. Install the x64 Windows packages with vcpkg:

```powershell
git clone https://github.com/microsoft/vcpkg.git D:\workspace\vcpkg
cd D:\workspace\vcpkg
.\bootstrap-vcpkg.bat

.\vcpkg.exe install gmp:x64-windows mpfr:x64-windows
```

`gmpxx.lib` is provided by the `gmp` port. The installed files should include:

```text
D:\workspace\vcpkg\installed\x64-windows\include\gmp.h
D:\workspace\vcpkg\installed\x64-windows\lib\gmp.lib
D:\workspace\vcpkg\installed\x64-windows\lib\gmpxx.lib
D:\workspace\vcpkg\installed\x64-windows\lib\mpfr.lib
D:\workspace\vcpkg\installed\x64-windows\bin\*.dll
```

Copy the headers, import libraries, and DLLs into the PHP SDK so that PHPX's
CMake configuration can find them directly:

```powershell
$installed = 'D:\workspace\vcpkg\installed\x64-windows'
Copy-Item "$installed\include\*" "$env:PHP_HOME\SDK\include" -Recurse -Force
Copy-Item "$installed\lib\gmp.lib", "$installed\lib\gmpxx.lib", "$installed\lib\mpfr.lib" `
    "$env:PHP_HOME\SDK\lib" -Force
Copy-Item "$installed\bin\*.dll" $env:PHP_HOME -Force
```

> The `x64-windows` triplet must match the architecture of PHP/PHPX; use
> `x86-windows` for an x86 build. `vcpkg install` is idempotent, so re-running it
> does not rebuild already installed packages.

## 5. Build mpdecimal

PHPX's decimal types depend on mpdecimal, whose source ships with PHPX:

```powershell
cd D:\workspace\phpx\thirdparty\mpdecimal\vcbuild
cmd.exe /d /s /c vcbuild64.bat
```

Copy the artifacts into the PHP SDK (adjust the path to the generated `dist64`
directory):

```powershell
$dist = 'D:\workspace\phpx\thirdparty\mpdecimal\vcbuild\dist64'
Copy-Item "$dist\*.lib" "$env:PHP_HOME\SDK\lib" -Force
Copy-Item "$dist\*.dll" "$env:PHP_HOME\SDK\lib" -Force
Copy-Item "$dist\*.dll" $env:PHP_HOME -Force
Copy-Item "$dist\mpdecimal.h", "$dist\decimal.hh" "$env:PHP_HOME\SDK\include" -Force
```

## 6. Build PHPX

Get the source and configure the build. On Windows, PHPX locates the PHP SDK
through the `PHP_HOME` environment variable:

```powershell
git clone https://github.com/swoole/phpx.git D:\workspace\phpx
cd D:\workspace\phpx
$env:PHP_HOME = 'D:\workspace\php-8.4.23'

cmake -S . -B build-platform -G "Visual Studio 17 2022" -A x64 `
    -DCMAKE_BUILD_TYPE=Release `
    -DBUILD_TESTS=OFF -DBUILD_EXT=OFF `
    -DMPDECIMAL_LIBRARY="$env:PHP_HOME\SDK\lib\libmpdec-4.0.1.dll.lib" `
    -DMPDECIMALXX_LIBRARY="$env:PHP_HOME\SDK\lib\libmpdec++-4.0.1.dll.lib"

cmake --build build-platform --target phpx --config Release --parallel 4
```

Lower the `--parallel` value, or omit the flag to use the generator's default,
if memory or disk space is limited. Configuration should print a summary like
this; verify the PHP SDK and library paths:

```text
-- Platform: Windows
-- Build Type: Release
-- PHP Install: D:\workspace\php-8.4.23
-- PHP SDK: D:\workspace\php-8.4.23/SDK
-- PHP Library: D:/workspace/php-8.4.23/SDK/lib/php8ts.lib
```

Check the build artifacts:

```powershell
Test-Path .\lib\phpx.lib
Test-Path .\build-platform\phpx.dll
dumpbin /headers build-platform\phpx.dll | Select-String 'machine \(x64\)'
```

## 7. Configure TypePHP environment variables

Set the following variables to use the source compiler `php bin/tpc.php`. The
released `tpc.exe` needs them as well to locate the runtime libraries:

```powershell
$env:PHP_HOME = 'D:\workspace\php-8.4.23'
$env:PHPX_HOME = 'D:\workspace\phpx'
$env:PATH = "$env:PHP_HOME;$env:PHPX_HOME\lib;$env:PHPX_HOME\build;$env:PATH"
```

Use `setx` or the system Environment Variables dialog to make them persistent.
Then run `php bin/tpc.php --version` to confirm the compiler loads PHP and PHPX.

## Troubleshooting

- **`php8ts.lib` / `php8.lib` not found**: the devel pack does not match the
  binary package's version or thread-safety mode. Download the exact matching
  devel pack and repeat step 3.
- **Linker cannot find `gmp.lib` / `mpfr.lib`**: ensure the vcpkg triplet is
  `x64-windows` and the libraries were copied to `%PHP_HOME%\SDK\lib`.
- **CMake cannot find mpdecimal**: check the two `MPDECIMAL_*_LIBRARY` paths in
  step 5; the version in the file name changes with the mpdecimal release.
- **PHPX and PHP disagree on ZTS/NTS**: rebuild PHPX according to
  `php -r "echo PHP_ZTS;"`; do not rely on directory names.
- **Compiling with Clang**: MSVC headers and `.lib` files are still required;
  only `cl.exe` / `link.exe` are replaced by `clang++` / `lld-link`. See
  [Windows Environment](windows.md#build-commands).
