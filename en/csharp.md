# C# and .NET

On 64-bit Linux, .NET Native AOT can expose C# methods as C functions for TypePHP. An existing .NET application can also load a TypePHP shared library through P/Invoke. Use separate directories for the two examples.

## Calling C# from TypePHP

Start with a project that has TypePHP installed through [Composer](composer.md). Install the .NET 8 SDK and the [Native AOT build prerequisites](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/) for Linux x64.

### 1. Publish a C# shared library

Create `managed/Add.csproj`. The assembly name `libcsadd` gives the published library the `lib` prefix expected by the Linux linker.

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

In `managed/Exports.cs`, use `UnmanagedCallersOnly` to export the symbol `cs_add`. Widen the first 32-bit input to `long` before addition. To reuse a .NET library, call its Native AOT-compatible code inside this static method.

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

Look for `libcsadd.so` in the publish directory. Define the exported methods in the project you publish. Keep the Native AOT shared library loaded for the lifetime of the process. See [Building native libraries](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/libraries).

### 2. Write the PHPX bridge

Declare the function in `api.stub.php` in the project root.

```php
<?php
function cs_add(int $a, int $b): int {}
```

Declare the C interface and implement `php_cs_add()` in `bridge.cpp`. Check the input range before converting TypePHP integers to avoid silent truncation.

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

Call the function from `main.php`.

```php
<?php
function main(): void
{
    echo cs_add(10, 20), "\n"; // 30
}
```

### 3. Link and run

Create `project.yml`. The entry `csadd` in `link-libs` tells the linker to look for `libcsadd.so`.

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

## Calling TypePHP from C#

Build `libtpdemo.so` using the [C ABI guide](c-abi.md). In the library directory, run `dotnet new console -o Host -f net8.0` and replace `Host/Program.cs` with the code below.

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

The expected output is `30`. The host calls the library directly through [P/Invoke](https://learn.microsoft.com/en-us/dotnet/standard/native-interop/pinvoke). Keep initialization, calls and shutdown on one thread. Avoid an `await` that could move execution to another thread between these steps.
