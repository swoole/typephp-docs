## TypePHP Windows 工具包

Windows 用户推荐直接下载 TypePHP Windows 工具包。工具包已经包含运行和编译所需的 DLL 文件、PHP、PHPX 以及编译好的 `tpc.exe`，不需要在 Windows 上单独编译 `libphp` 或 PHPX。

普通用户只需阅读本页前面的工具包说明。需要自行构建 PHP、PHPX 及依赖库时，请跳转到本页末尾的[从源码构建依赖（高级）](#source-build)。

## 准备工作

1. 安装 `Visual Studio 2022 Build Tools`（不需要安装完整的 Visual Studio IDE），下载地址：<https://aka.ms/vs/17/release/vs_buildtools.exe>，安装时勾选 `使用 C++ 的桌面开发`（或至少勾选 MSVC v143 工具集和 Windows SDK）
2. 从 <https://github.com/swoole/typephp/releases> 下载 `TypePHP Windows` 工具包，解压至 `D:\workspace\typephp-windows-x64`


## 环境变量
- PHP_HOME=D:\workspace\typephp-windows-x64
- PHPX_HOME=D:\workspace\typephp-windows-x64\phpx
- Path+=D:\workspace\typephp-windows-x64

请选择含 `tpc_v*_windows_x64_*.zip` 的版本，部分发布仅提供安装器。压缩包包含文件名所示版本的 PHP ZTS、PHPX、本地 DLL 和 `tpc.exe`。

## 编译 PHP 程序

将`PHP`代码放置于`D:\workspace\typephp-windows-x64`目录下，启动`x64 Native Tools Command Prompt for VS 2022`窗口。执行下面的命令：

```bash
cd D:\workspace\typephp-windows-x64
tpc.exe examples\hello.php
hello.exe
```

## 使用 clang-cl 和 MSVC 链接器

在 Visual Studio x64 开发者命令行运行 `where clang-cl` 和 `where link`，确认 LLVM、Visual Studio Build Tools 和 Windows SDK 已就绪。在包含 `project.yml` 的项目目录执行以下命令。

```bat
tpc.exe project.yml --compiler clang-cl --job 1
```

也可以在 `project.yml` 写入 `cpp-compiler: clang-cl`。此后端使用 MSVC ABI、`/MD` 和 `link.exe`，可复用匹配的 MSVC PHP 和 PHPX 库。Clang 的依赖文件支持增量编译 C 和 C++ 源文件。此后端不支持 `--lto`，如需 MSVC 链接时优化请选择 `cl`。

## 检查 Swoole

先检查工具包的 `ext` 目录中是否有 `php_swoole.dll`。如果已包含它及配套 DLL，在工具包目录执行 `php.exe --ri swoole`。若尚未加载，在该 PHP 实际读取的 `php.ini` 中配置 `extension_dir` 指向工具包的 `ext` 目录，并添加 `extension=php_swoole.dll` 后复查。若缺少文件，请选择包含该扩展的工具包，或安装与 PHP 版本、架构和 ZTS 配置匹配的扩展。版本要求见[异步原语](async.md)和[多线程](thread.md)。

## 使用 Clang 和 LLVM 编译

Windows 也可以使用 `clang++` 编译、`lld-link` 链接。现有 php-windows
包由 MSVC 编译，因此仍需使用 **MSVC ABI**，以及匹配的 MSVC、Windows SDK
头文件和 `.lib`。LLVM 替换的是编译、链接、资源处理等可执行工具。
Clang 对这一 ABI 的支持见 [LLVM 官方说明](https://clang.llvm.org/docs/MSVCCompatibility.html)。

### 安装与环境

准备以下组件：

- LLVM Windows x64，包括 `clang++`、`lld-link`、`llvm-rc`、`llvm-readobj`。
- Visual Studio Build Tools 的 MSVC x64 头文件和库，以及 Windows SDK。
- 匹配的 PHP/PHPX 工具包；PHP、PHPX、第三方库的架构、PHP 版本和 NTS/ZTS 类型必须一致。

在 PowerShell 中显式设置 SDK 路径。下面的版本号和安装目录需要根据本机调整：

```powershell
$vc = 'C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Tools\MSVC\14.44.35207'
$sdk = 'C:\Program Files (x86)\Windows Kits\10'
$sdkVersion = '10.0.26100.0'
$env:LLVM_HOME = 'D:\workspace\tools\llvm-23.1.2'
$env:PHP_HOME = 'D:\workspace\typephp-windows-x64'
$env:PHPX_HOME = "$env:PHP_HOME\phpx"
$env:INCLUDE = "$vc\include;$sdk\Include\$sdkVersion\ucrt;$sdk\Include\$sdkVersion\shared;$sdk\Include\$sdkVersion\um;$sdk\Include\$sdkVersion\winrt"
$env:LIB = "$vc\lib\x64;$sdk\Lib\$sdkVersion\ucrt\x64;$sdk\Lib\$sdkVersion\um\x64"
$env:LIBPATH = ''
$env:PATH = "$env:LLVM_HOME\bin;$env:PHP_HOME;$env:PHPX_HOME\lib;$env:PHPX_HOME\build;$env:SystemRoot\System32;$env:SystemRoot\System32\WindowsPowerShell\v1.0;$env:SystemRoot"

clang++ -dumpmachine
lld-link --version
```

目标应为 `x86_64-pc-windows-msvc`。以上配置无需运行 `vcvars64.bat`，PATH
中也没有添加 MSVC 的 EXE 目录。可以用
`Get-Command cl.exe,link.exe,dumpbin.exe,rc.exe -ErrorAction SilentlyContinue`
检查这些工具是否可见。

### 编译命令

```powershell
& "$env:PHP_HOME\tpc.exe" examples\hello.php --compiler clang++ -o hello.exe
.\hello.exe

# DLL 和 PHP 扩展
& "$env:PHP_HOME\tpc.exe" project.yml --compiler clang++ -m lib -o app.dll
& "$env:PHP_HOME\tpc.exe" project.yml --compiler clang++ -m ext -o php_app.dll

# Nano 独立可执行文件
& "$env:PHP_HOME\tpc.exe" examples\hello.php --compiler clang++ --nano -o hello_nano.exe
```

从源码运行编译器时，将 `tpc.exe` 换成 `php bin/tpc.php`。Nano 还需要可由
Composer 解析的 PHPX、php-nano 源码。普通模式运行时仍需匹配的 PHP/PHPX
DLL；Nano 的 bin/lib 产物不依赖外部 PHP/PHPX DLL。

Windows Clang 后端使用 `lld-link`，资源文件使用 `llvm-rc`，Nano 的导入检查
使用 `llvm-readobj`。编译选项支持 `--lto`、`--debug`、`--no-console`，
其中 `--no-console` 将可执行文件设为 Windows GUI 子系统，适合 Qt 等桌面程序。
项目中的自定义 `cxx-flags` 应使用 Clang 支持的形式，例如 `-I`、`-D`；
MSVC 项目里的 `/Zc:__cplusplus`、`/permissive-` 等参数不能直接照搬到 `clang++`。

### 已验证范围

Windows x64、LLVM 23.1.2、PHP 8.4.23 下已验证：

| 运行时 | 编译器宿主 PHP | bin | lib | ext |
| --- | --- | --- | --- | --- |
| 普通 NTS | NTS | 通过 | 通过 | 通过 |
| 普通 ZTS | ZTS | 通过 | 通过 | 通过 |
| Nano NTS | NTS | 通过 | 通过 | 明确拒绝，不支持 |
| Nano NTS | ZTS | 通过 | 通过 | 明确拒绝，不支持 |

NTS/ZTS 两套 PHPX 也已通过 `clang-cl`、`lld-link`、`llvm-lib`、`llvm-rc`、
`llvm-mt` 和独立 CMake/Ninja 重建。测试保留 Microsoft 头文件与库，排除了
MSVC 的 EXE 工具。此结果的范围是上述版本和 x64 架构；Nano 当前运行时为 NTS。

完整矩阵、测试脚本与复现步骤见
[Windows Clang 测试](https://github.com/swoole/typephp/tree/master/tests/windows/clang)。

<a id="source-build"></a>

## 从源码构建依赖（高级）

以下内容面向需要自行构建 PHP、PHPX 及依赖库的场景，例如使用自定义 PHP 版本、
调试 PHPX，或验证特定 MSVC / PHP ABI 组合。普通用户使用本页前面的工具包即可，
无需执行以下步骤。

> 以下路径以 `D:\workspace` 为例，版本号与 Visual Studio 组件 ID 请按实际安装调整。

### 0. 先确认 ABI 一致性

Windows 上最容易出现的问题是组件 ABI 不匹配。下面四项必须保持一致：

| 项目 | 要求 |
| --- | --- |
| 架构 | 全部为 x64（TypePHP 仅支持 x64，不提供 32 位构建） |
| PHP 版本 | PHP、PHP devel 包和 PHPX 使用同一 PHP 版本 |
| 线程安全 | PHP 与 PHPX 同为 ZTS，或同为 NTS |
| 工具集 | 同为 MSVC（VC17 / VS 2022）构建，Debug/Release 类型一致 |

以实际可执行文件为准，而不是目录名：

```powershell
D:\workspace\php-8.4.23\php.exe -v
D:\workspace\php-8.4.23\php.exe -r "echo 'ZTS=', PHP_ZTS, PHP_EOL;"
```

推荐组合：PHP 8.4 ZTS x64、Visual Studio 2022 Build Tools（MSVC 14.44）、
Windows SDK 10.0.26100.0。

### 1. 安装 Visual Studio 生成工具（无需完整 IDE）

TypePHP 只需要 MSVC 的头文件、库和链接器，**不需要安装完整的 Visual Studio IDE**
（Community / Professional 都不是必需的）。安装体积更小的 `Visual Studio Build Tools`
即可：

- 下载页：<https://visualstudio.microsoft.com/zh-hans/downloads/>，找到
  “用于 Visual Studio 的工具” → “Visual Studio 2022 生成工具”。
- 直接下载器：<https://aka.ms/vs/17/release/vs_buildtools.exe>

图形界面安装时勾选 **使用 C++ 的桌面开发**（Desktop development with C++），
该工作负载已包含 MSVC v143 工具集和 Windows SDK。如果只想安装最小组件，可单独勾选：

- `MSVC v143 - VS 2022 C++ 生成工具`
- `Windows 11 SDK (10.0.26100.0)`（或与本机 PHP 构建匹配的版本）

也可使用命令行静默安装（`--add` 的组件 ID 随 VS 版本调整，安装器不识别时请改用
图形界面勾选）：

```powershell
winget install --id Microsoft.VisualStudio.2022.BuildTools -e `
  --override "--quiet --wait --add Microsoft.VisualStudio.Component.VC.Tools.x86.x64 --add Microsoft.VisualStudio.Component.Windows11SDK.26100"
```

安装后应存在 MSVC 工具集目录，例如：

```text
C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Tools\MSVC\14.44.35207
C:\Program Files (x86)\Windows Kits\10\Lib\10.0.26100.0
```

使用 MSVC 编译时，从 “x64 Native Tools Command Prompt for VS 2022” 启动终端；
使用 Clang + MSVC 头文件库的方式无需运行 `vcvars64.bat`，环境变量示例见
本页 [安装与环境](#安装与环境)。

### 2. 下载 PHP Windows bin 包

从 PHP 官方下载页取得运行时二进制：

- 下载地址：<https://www.php.net/downloads.php?os=windows>（旧地址
  <https://windows.php.net/download/> 会跳转到这里）
- 选择 **Thread Safe**（ZTS）的 x64 Zip 包，例如 `php-8.4.23-Win32-vs17-x64.zip`。
  若构建 NTS 版 PHPX，则选择 **Non Thread Safe** 包。文件名以页面实际显示为准。

解压到工作目录，并把该目录加入 `PATH`：

```powershell
Expand-Archive .\php-8.4.23-Win32-vs17-x64.zip -DestinationPath D:\workspace\php-8.4.23
$env:PHP_HOME = 'D:\workspace\php-8.4.23'
$env:PATH = "$env:PHP_HOME;$env:PATH"

php -v
php -r "echo 'ZTS=', PHP_ZTS, PHP_EOL;"
```

记下 `php -v` 输出的**完整版本号**（含补丁号），下一步必须下载与之完全相同的
devel 包。

### 3. 下载 PHP Windows devel 包（SDK）

PHP devel 包提供编译 PHPX 所需的头文件和导入库。下载地址：

- 当前版本：<https://downloads.php.net/~windows/releases/>
- 历史版本：<https://downloads.php.net/~windows/releases/archives/>

两个目录都试一次；例如 PHP 8.4 系列目前位于 `archives/`，`releases/` 下会返回
404。文件名格式为 `php-devel-pack-<完整版本>-Win32-vs17-x64.zip`。ZTS 版不带 `nts`
标记，NTS 版文件名中含 `-nts-`，例如：

```text
php-devel-pack-8.4.23-Win32-vs17-x64.zip          # ZTS
php-devel-pack-8.4.23-nts-Win32-vs17-x64.zip      # NTS
```

下载后解压，将 `include` 与 `lib` 复制到 PHP 安装目录下的 `SDK` 子目录：

```powershell
$version = '8.4.23'   # 与 php -v 输出完全一致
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

检查以下文件是否存在（ZTS 为 `php8ts.lib` / `php8ts.dll`，NTS 为 `php8.lib` /
`php8.dll`）：

```text
%PHP_HOME%\SDK\include\main\php.h
%PHP_HOME%\SDK\lib\php8ts.lib
%PHP_HOME%\php8ts.dll
```

### 4. 用 vcpkg 构建 GMP、MPFR

PHPX 依赖 GMP、GMPXX 和 MPFR。推荐使用 vcpkg 安装 x64 Windows 版本：

```powershell
git clone https://github.com/microsoft/vcpkg.git D:\workspace\vcpkg
cd D:\workspace\vcpkg
.\bootstrap-vcpkg.bat

.\vcpkg.exe install gmp:x64-windows mpfr:x64-windows
```

`gmpxx.lib` 由 `gmp` 端口一并提供。安装结果应包含：

```text
D:\workspace\vcpkg\installed\x64-windows\include\gmp.h
D:\workspace\vcpkg\installed\x64-windows\lib\gmp.lib
D:\workspace\vcpkg\installed\x64-windows\lib\gmpxx.lib
D:\workspace\vcpkg\installed\x64-windows\lib\mpfr.lib
D:\workspace\vcpkg\installed\x64-windows\bin\*.dll
```

把头文件、导入库和 DLL 放入 PHP 的 SDK 目录，使 PHPX 的 CMake 配置能直接找到它们：

```powershell
$installed = 'D:\workspace\vcpkg\installed\x64-windows'
Copy-Item "$installed\include\*" "$env:PHP_HOME\SDK\include" -Recurse -Force
Copy-Item "$installed\lib\gmp.lib", "$installed\lib\gmpxx.lib", "$installed\lib\mpfr.lib" `
    "$env:PHP_HOME\SDK\lib" -Force
Copy-Item "$installed\bin\*.dll" $env:PHP_HOME -Force
```

> `x64-windows` triplet 必须与 PHP / PHPX 的 x64 架构一致。TypePHP 仅支持 x64，
> 不提供 32 位构建。`vcpkg install` 是幂等的，重复执行不会重新编译已安装的包。

### 5. 构建 mpdecimal

PHPX 的十进制类型依赖 mpdecimal，源码随 PHPX 一起提供：

```powershell
cd D:\workspace\phpx\thirdparty\mpdecimal\vcbuild
cmd.exe /d /s /c vcbuild64.bat
```

将产物复制到 PHP SDK（路径以实际生成的 `dist64` 为准）：

```powershell
$dist = 'D:\workspace\phpx\thirdparty\mpdecimal\vcbuild\dist64'
Copy-Item "$dist\*.lib" "$env:PHP_HOME\SDK\lib" -Force
Copy-Item "$dist\*.dll" "$env:PHP_HOME\SDK\lib" -Force
Copy-Item "$dist\*.dll" $env:PHP_HOME -Force
Copy-Item "$dist\mpdecimal.h", "$dist\decimal.hh" "$env:PHP_HOME\SDK\include" -Force
```

### 6. 构建 PHPX

获取源码并配置。Windows 上 PHPX 通过 `PHP_HOME` 环境变量定位 PHP SDK：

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

内存或磁盘受限时降低 `--parallel` 的数值，或省略该参数使用生成器的默认并行度。
配置阶段应输出类似下面的摘要，确认 PHP SDK 和库路径正确：

```text
-- Platform: Windows
-- Build Type: Release
-- PHP Install: D:\workspace\php-8.4.23
-- PHP SDK: D:\workspace\php-8.4.23/SDK
-- PHP Library: D:/workspace/php-8.4.23/SDK/lib/php8ts.lib
```

检查构建产物：

```powershell
Test-Path .\lib\phpx.lib
Test-Path .\build-platform\phpx.dll
dumpbin /headers build-platform\phpx.dll | Select-String 'machine \(x64\)'
```

### 7. 配置 TypePHP 环境变量

设置以下变量后即可使用源码版编译器 `php bin/tpc.php`；若使用发布包中的
`tpc.exe`，同样需要这些变量来定位运行库：

```powershell
$env:PHP_HOME = 'D:\workspace\php-8.4.23'
$env:PHPX_HOME = 'D:\workspace\phpx'
$env:PATH = "$env:PHP_HOME;$env:PHPX_HOME\lib;$env:PHPX_HOME\build;$env:PATH"
```

需要长期生效时可通过 `setx` 或系统“环境变量”对话框设置。随后运行
`php bin/tpc.php --version` 验证编译器能加载 PHP 与 PHPX。

### 源码构建常见问题

- **找不到 `php8ts.lib` / `php8.lib`**：devel 包与 bin 包版本或 TS/NTS 类型不一致，
  请重新下载完全匹配的 devel 包并按第 3 步复制。
- **链接时找不到 `gmp.lib`、`mpfr.lib`**：确认 vcpkg triplet 为 `x64-windows`，
  且库已复制到 `%PHP_HOME%\SDK\lib`。
- **CMake 找不到 mpdecimal**：检查第 5 步的两个 `MPDECIMAL_*_LIBRARY` 路径，
  文件名中的版本号随 mpdecimal 版本变化。
- **PHPX 与 PHP 的 ZTS/NTS 不一致**：以 `php -r "echo PHP_ZTS;"` 为准重新构建
  PHPX，不要仅凭目录名判断。
- **使用 Clang 编译**：仍需 MSVC 头文件和 `.lib`，只是把 `cl.exe` / `link.exe`
  换成 `clang++` / `lld-link`，详见本页 [编译命令](#编译命令)。
