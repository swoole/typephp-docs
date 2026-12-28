# Windows 原生开发

在 Windows 上开发桌面工具，可以通过 [C++ 互操作](cxx.md)直接调用 Win32 API。下面用一个确认对话框演示如何传入 UTF-8 文本，把用户的选择返回给 TypePHP，并区分用户取消和系统调用失败。需要一套跨平台控件时，可以参考 [Qt 桌面软件开发](qt.md)。

## 运行仓库示例

先按 [Windows 环境](windows.md) 配置 PHP、PHPX、MSVC 和 Windows SDK。在已加载 x64 开发工具的 PowerShell 中进入 TypePHP 编译器仓库根目录，确保已安装仓库的 Composer 依赖。

```powershell
php bin/tpc.php examples/win32-hello/project.yml --job 1 --no-console
if ($LASTEXITCODE -ne 0) { throw "Build failed" }
.\win32-hello.exe
```

[Win32 示例](https://github.com/swoole/typephp/tree/master/examples/win32-hello)依次显示欢迎和退出对话框。`project.yml` 选择的入口是 `hello-win.php`。它调用 `cpp-src/winapi.stub.php` 中声明的 `messagebox()`，由 `cpp-src/winapi.cc` 中的 `php_messagebox()` 转换文本并调用 `MessageBoxW()`。

## 在自己的项目中显示确认对话框

另建一个通过 [Composer](composer.md) 安装 TypePHP 的项目。在项目根目录中创建下面四个文件。

### 1. 声明接口

在 `api.stub.php` 中声明函数。TypePHP 只需要传入消息并读取布尔结果，窗口句柄、按钮样式和 Win32 常量由 C++ 处理。

```php
<?php
function win_confirm(string $message): bool {}
```

### 2. 调用 Win32 API

在 `bridge.cpp` 中用 [MultiByteToWideChar](https://learn.microsoft.com/en-us/windows/win32/api/stringapiset/nf-stringapiset-multibytetowidechar) 将 UTF-8 转换为 UTF-16。第一次调用计算所需的宽字符数，第二次写入缓冲区。示例接受非空文本，拒绝内嵌的空字符，防止对话框只显示消息的前半部分。

```cpp
#include <phpx.h>
#include <windows.h>
#include <climits>
#include <cstring>
#include <string>

php::Bool php_win_confirm(php::Str message)
{
    const auto size = message.length();
    if (size == 0 || size > INT_MAX || std::memchr(message.data(), 0, size)) {
        php::throwError("Invalid message length or embedded null");
        return false;
    }

    const int bytes = static_cast<int>(size);
    const int count = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS,
                                          message.data(), bytes, nullptr, 0);
    if (count == 0) {
        php::throwError("Cannot decode UTF-8 message");
        return false;
    }

    std::wstring text(count, L'\0');
    if (MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS,
                            message.data(), bytes, text.data(), count) != count) {
        php::throwError("Cannot convert message to UTF-16");
        return false;
    }

    const int answer = MessageBoxW(nullptr, text.c_str(), L"TypePHP",
                                   MB_YESNO | MB_ICONQUESTION);
    if (answer == 0) {
        php::throwError("MessageBoxW failed");
        return false;
    }
    return answer == IDYES;
}
```

[MessageBoxW](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-messageboxw) 返回 `IDYES` 或 `IDNO` 表示用户的选择，返回 `0` 表示调用失败。已有主窗口时，可以把第一个参数换成该窗口的 `HWND`，让对话框归属于主窗口。

### 3. 处理用户选择

将 `main.php` 保存为 UTF-8。先保留控制台，分别单击“是”和“否”，检查输出是否为 `yes` 和 `no`。

```php
<?php
function main(): void
{
    $confirmed = win_confirm("Continue? 继续吗？");
    echo ($confirmed ? "yes" : "no"), "\n";
}
```

### 4. 构建并运行

在 [project.yml](project-yml.md) 中加入三个源文件。使用 C++17 以便写入 `std::wstring::data()` 返回的缓冲区。TypePHP 的 Windows 构建配置已链接 `MessageBoxW` 所需的 `User32.lib`。

```yaml
name: confirm_demo
mode: bin
cxx-std: c++17
sources: [main.php, api.stub.php, bridge.cpp]
```

```powershell
php vendor/bin/tpc.php project.yml --job 1
if ($LASTEXITCODE -ne 0) { throw "Build failed" }
.\confirm_demo.exe
```

## 从对话框扩展到窗口应用

- 创建常驻窗口时，在 C++ 中注册窗口类并创建窗口。按 [Win32 消息循环](https://learn.microsoft.com/en-us/windows/win32/winmsg/using-messages-and-message-queues)处理消息，将点击、输入等事件交给 TypePHP 业务代码。窗口销毁后停止使用对应的句柄。
- 为图形界面提供状态提示和错误日志后，可以在项目中设置 `no-console: true` 或构建时传入 [`--no-console`](options.md)。此时不要依赖控制台显示 `echo` 输出。
- 发布时在没有开发环境的机器上检查 PHP 运行时、扩展和项目依赖的 DLL，确保架构一致。需要从已有 Windows 应用调用 TypePHP 时，参考[动态库](library.md)和 [C ABI 互操作指南](c-abi.md)。
