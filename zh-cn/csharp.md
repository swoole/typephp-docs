# C# 与 .NET

在 64 位 Linux 上，可以用 .NET Native AOT 把 C# 方法导出为 C 函数，供 TypePHP 调用。已有 .NET 应用也能通过 P/Invoke 加载 TypePHP 动态库。下面两个示例使用独立目录。

## 从 TypePHP 调用 C#

在已通过 [Composer](composer.md) 安装 TypePHP 的项目中准备 .NET 8 SDK 和适用于 Linux x64 的 [Native AOT 构建依赖](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/)。

### 1. 发布 C# 动态库

创建 `managed/Add.csproj`。将程序集命名为 `libcsadd`，使发布的库名符合 Linux 链接器的 `lib` 前缀约定。

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <AssemblyName>libcsadd</AssemblyName>
    <PublishAot>true</PublishAot>
    <NativeLib>Shared</NativeLib>
  </PropertyGroup>
</Project>
```

在 `managed/Exports.cs` 中用 `UnmanagedCallersOnly` 指定导出符号 `cs_add`。参数为两个 32 位整数，先转换为 `long` 再相加。接入已有 .NET 库时，可以在这个静态方法中调用兼容 Native AOT 的业务代码。

```csharp
using System.Runtime.InteropServices;

public static class Exports
{
    [UnmanagedCallersOnly(EntryPoint = "cs_add")]
    public static long Add(int a, int b) => (long)a + b;
}
```

```bash
dotnet publish managed/Add.csproj -c Release -r linux-x64 -o native-lib -m:1
nm -D --defined-only native-lib/libcsadd.so | grep cs_add
```

发布目录中应有 `libcsadd.so`。导出方法需要定义在发布的项目里。Native AOT 动态库应在进程存续期间保持加载。参见 [.NET 原生库文档](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/libraries)。

### 2. 编写 PHPX 桥接

在项目根目录的 `api.stub.php` 中声明函数。

```php
<?php
function cs_add(int $a, int $b): int {}
```

在 `bridge.cpp` 中声明 C 接口并实现 `php_cs_add()`。本例先检查参数范围，避免将较大的 TypePHP 整数静默截断。

```cpp
#include <phpx.h>
#include <stdint.h>

extern "C" int64_t cs_add(int32_t a, int32_t b);

php::Int php_cs_add(php::Int a, php::Int b)
{
    if (a < INT32_MIN || a > INT32_MAX || b < INT32_MIN || b > INT32_MAX) {
        php::throwError("cs_add requires two signed 32-bit integers");
        return 0;
    }
    return cs_add(static_cast<int32_t>(a), static_cast<int32_t>(b));
}
```

在 `main.php` 中调用它。

```php
<?php
function main(): void
{
    echo cs_add(10, 20), "\n"; // 30
}
```

### 3. 链接并运行

创建 `project.yml`。`link-libs` 中使用 `csadd`，链接器会查找 `libcsadd.so`。

```yaml
name: call_csharp
mode: bin
output: call_csharp
sources: [main.php, api.stub.php, bridge.cpp]
link-paths: [native-lib]
link-libs: [csadd]
```

```bash
php vendor/bin/tpc.php project.yml --job 1
LD_LIBRARY_PATH="$PWD/native-lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" ./call_csharp
```

## 从 C# 调用 TypePHP

先按 [C ABI 互操作指南](c-abi.md) 构建 `libtpdemo.so`。在库所在目录运行 `dotnet new console -o Host -f net8.0`，将 `Host/Program.cs` 替换为以下代码。

```csharp
using System;
using System.Runtime.InteropServices;

internal static class Program
{
    [DllImport("libtpdemo.so", CallingConvention = CallingConvention.Cdecl)]
    private static extern int demo_init();

    [DllImport("libtpdemo.so", CallingConvention = CallingConvention.Cdecl)]
    private static extern long demo_add(int a, int b);

    [DllImport("libtpdemo.so", CallingConvention = CallingConvention.Cdecl)]
    private static extern void demo_shutdown();

    private static void Main()
    {
        if (demo_init() != 0)
            throw new InvalidOperationException("TypePHP initialization failed");

        try
        {
            Console.WriteLine(demo_add(10, 20));
        }
        finally
        {
            demo_shutdown();
        }
    }
}
```

```bash
dotnet build Host -m:1
LD_LIBRARY_PATH="$PWD${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" dotnet run --project Host --no-build
```

预期输出 `30`。宿主通过 [P/Invoke](https://learn.microsoft.com/en-us/dotnet/standard/native-interop/pinvoke) 直接调用动态库。保持初始化、业务调用和关闭在同一线程上，避免在这三步之间用 `await` 切换线程。
