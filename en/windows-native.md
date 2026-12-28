# Windows Native Development

You can call the Win32 API through [C++ interop](cxx.md) when building a desktop tool for Windows. This guide uses a confirmation dialog to pass UTF-8 text to Windows, return the user’s choice to TypePHP and distinguish a negative answer from an API failure. For cross-platform widgets, see [Qt Desktop Application Development](qt.md).

## Run the repository example

Follow [Windows Environment](windows.md) to set up PHP, PHPX, MSVC and the Windows SDK. Open PowerShell with the x64 developer tools loaded, change to the TypePHP compiler repository root and install the repository’s Composer dependencies.

```powershell
php bin/tpc.php examples/win32-hello/project.yml --job 1 --no-console
if ($LASTEXITCODE -ne 0) { throw "Build failed" }
.\win32-hello.exe
```

The [Win32 example](https://github.com/swoole/typephp/tree/master/examples/win32-hello) shows a welcome dialog followed by a farewell dialog. Its `project.yml` selects `hello-win.php` as the entry point. That file calls `messagebox()`, declared in `cpp-src/winapi.stub.php`. The `php_messagebox()` implementation in `cpp-src/winapi.cc` converts the text and calls `MessageBoxW()`.

## Display a confirmation dialog in your own project

Create a separate project with TypePHP installed through [Composer](composer.md). Add the following four files to the project root.

### 1. Declare the interface

Declare the function in `api.stub.php`. TypePHP passes the message and reads a Boolean result. The C++ implementation handles the window handle, button style and Win32 constants.

```php
<?php
function win_confirm(string $message): bool {}
```

### 2. Call the Win32 API

Use [MultiByteToWideChar](https://learn.microsoft.com/en-us/windows/win32/api/stringapiset/nf-stringapiset-multibytetowidechar) in `bridge.cpp` to convert UTF-8 to UTF-16. The first call measures the number of wide characters required and the second fills the buffer. The example requires a nonempty message and rejects embedded nulls to prevent the dialog from truncating the text.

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

[MessageBoxW](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-messageboxw) returns `IDYES` or `IDNO` for a user choice and `0` on failure. If your application already has a main window, pass its `HWND` as the first argument to make it the owner of the dialog.

### 3. Handle the choice

Save `main.php` as UTF-8. Keep the console visible during testing. Click Yes and No in separate runs and check for `yes` and `no` respectively.

```php
<?php
function main(): void
{
    $confirmed = win_confirm("Continue? 继续吗？");
    echo ($confirmed ? "yes" : "no"), "\n";
}
```

### 4. Build and run

List the three source files in [project.yml](project-yml.md). Use C++17 for writable access to the buffer returned by `std::wstring::data()`. TypePHP’s Windows build configuration already links `User32.lib` for `MessageBoxW`.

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

## From a dialog to a windowed application

- For a persistent window, register a window class and create the window in C++. Use the [Win32 message loop](https://learn.microsoft.com/en-us/windows/win32/winmsg/using-messages-and-message-queues) to dispatch messages and forward clicks and text input to TypePHP. Stop using the window handle after the window is destroyed.
- Once the GUI provides status feedback and logs errors, set `no-console: true` in the project or pass [`--no-console`](options.md) when building. Do not rely on a console to display `echo` output in that mode.
- Test deployment on a machine without the development tools. Check that the PHP runtime, extensions and other required DLLs match the target architecture. To call TypePHP from an existing Windows application, see [shared libraries](library.md) and the [C ABI guide](c-abi.md).
