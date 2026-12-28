# Objective-C

在 macOS 和 iOS 上，可以用 Objective-C++（OC++）把已有的 Objective-C（OC）类、系统框架或第三方 SDK 接入 TypePHP。已有的 Objective-C 代码可以继续放在 `.m` 文件中。需要同时使用 Objective-C 和 PHPX 的桥接代码放在 `.mm` 文件中。

| 要复用的资源 | 接入方式 |
| --- | --- |
| Foundation 和已有的 Objective-C 类 | 在 `.mm` 中导入头文件并调用类方法或实例方法 |
| AppKit 和 UIKit | 由原生代码管理窗口和控件，把事件交给 TypePHP 处理 |
| 第三方框架 | 导入公开头文件，链接与目标平台和架构匹配的框架 |

## 用 TypePHP 调用 Objective-C 类

下面在 macOS 上创建一个命令行程序。TypePHP 调用 `apple_identifier()`，由 Objective-C 类通过 Foundation 的 [NSUUID](https://developer.apple.com/documentation/foundation/nsuuid) 生成标识符。将以下文件放在已通过 [Composer](composer.md) 安装 TypePHP 的项目根目录。

### 1. 准备 Objective-C 类

`TPIdentifier.h` 声明接口，`TPIdentifier.m` 实现方法。接入已有类时，可以直接使用原来的头文件与实现。

```objc
// TPIdentifier.h
#import <Foundation/Foundation.h>

@interface TPIdentifier : NSObject
+ (NSString *)makeIdentifier;
@end
```

```objc
// TPIdentifier.m
#import "TPIdentifier.h"

@implementation TPIdentifier
+ (NSString *)makeIdentifier
{
    return [[NSUUID UUID] UUIDString];
}
@end
```

### 2. 声明 TypePHP 接口并编写桥接代码

在 `api.stub.php` 中声明 TypePHP 要调用的函数。

```php
<?php
function apple_identifier(): string {}
```

在 `bridge.mm` 中实现对应的 `php_apple_identifier()`。这里将 UUID 文本复制到 `php::Str`，让 TypePHP 持有返回的字符串。不要在自动释放池结束后继续使用指向临时字符串的 [UTF8String](https://developer.apple.com/documentation/foundation/nsstring/utf8string) 指针。

```objc
#import "TPIdentifier.h"
#include <phpx.h>

php::Str php_apple_identifier()
{
    @autoreleasepool {
        NSString *value = [TPIdentifier makeIdentifier];
        return php::Str([value UTF8String]);
    }
}
```

在 `main.php` 中像调用普通函数一样使用它。

```php
<?php
function main(): void
{
    echo apple_identifier(), "\n";
}
```

### 3. 编译并运行

准备好 macOS 的 Clang 工具链和 TypePHP 编译环境，创建 `project.yml`。编译器按文件扩展名选择语言。`.m` 使用 `c-flags`，`.mm` 使用 `cxx-flags`。本例为两者启用自动引用计数（ARC），并在链接时加入 Foundation。

```yaml
name: apple_demo
mode: bin
output: apple_demo
cpp-compiler: clang++
sources:
  - main.php
  - api.stub.php
  - TPIdentifier.m
  - bridge.mm
c-flags: [-fobjc-arc]
cxx-flags: [-fobjc-arc]
ld-flags:
  - -framework Foundation
```

```bash
php vendor/bin/tpc.php project.yml --job 1
./apple_demo
```

每次运行会打印一个 UUID。替换为已有 SDK 时，在 `bridge.mm` 中改用 SDK 的接口，并在 [project.yml](project-yml.md) 中更新头文件搜索路径和链接参数。若 SDK 已提供编译好的框架，只需链接该框架，避免重复编译同一份实现。

## 通过 Objective-C++ 调用 Swift

如果已有 Swift 框架，可以为需要复用的功能提供 Objective-C 可见的接口。在上面的 macOS 示例中，保留 `main.php` 和 `api.stub.php`，把生成标识符的实现换成 Swift。

在 Xcode 中创建名为 `IdentifierKit` 的 macOS 动态框架。将 **Defines Module** 设为 `Yes`，启用 **Install Objective-C Compatibility Header**，并在框架目标中添加 `Identifier.swift`。

```swift
import Foundation

@objc(TPSwiftIdentifier)
public final class Identifier: NSObject {
    @objc public static func makeIdentifier() -> String {
        UUID().uuidString
    }
}
```

构建与应用架构匹配的框架。按 [Apple 的 Swift 导入说明](https://developer.apple.com/documentation/swift/importing-swift-into-objective-c)，通过 Xcode 生成的 `IdentifierKit-Swift.h` 调用 Swift 类。将 `bridge.mm` 替换为以下内容。

```objc
#import <Foundation/Foundation.h>
#import <IdentifierKit/IdentifierKit-Swift.h>
#include <phpx.h>

php::Str php_apple_identifier()
{
    @autoreleasepool {
        NSString *value = [TPSwiftIdentifier makeIdentifier];
        return php::Str([value UTF8String]);
    }
}
```

将 `IdentifierKit.framework` 放到项目根目录的 `Frameworks/` 下。保留 `project.yml` 的 `name`、`mode`、`output` 和 `cpp-compiler`，用下面的配置替换源码列表和编译、链接参数。把两处 `/absolute/path/to/Frameworks` 换成实际的绝对路径。

```yaml
sources: [main.php, api.stub.php, bridge.mm]
cxx-flags:
  - -fobjc-arc
  - -F/absolute/path/to/Frameworks
ld-flags:
  - -F/absolute/path/to/Frameworks
  - -framework Foundation
  - -framework IdentifierKit
  - -Wl,-rpath,@executable_path/Frameworks
```

重新编译并运行 `./apple_demo`，预期仍会打印 UUID。上述运行路径假定框架使用 `@rpath` 安装名，可执行文件与 `Frameworks/` 位于同一目录。发布 `.app` 时，按应用包布局设置运行路径，将框架嵌入应用并完成签名。

如果 Swift 应用需要反向调用 TypePHP，可将 [C ABI 指南](c-abi.md)中的 `tpdemo.h` 加入应用的 Objective-C 桥接头文件，链接为 Apple 目标构建的库，再从 Swift 调用 `demo_init()`、`demo_add()` 和 `demo_shutdown()`。

## 将原生界面事件交给 TypePHP

[Apple 原生应用示例](https://github.com/swoole/typephp/tree/master/examples/apple-native)在两个平台上复用了 `php-src/application.php` 中的业务逻辑。两套界面采用不同的事件处理方式。

- **iOS / UIKit** 的 `ios-src/uikit_bridge.mm` 在按钮触发 `controlActivated:` 时读取 `sender.tag`，再调用 `php_typephp_application_control_activated()`。`php-src/ios-main.php` 中的 `typephp_application_control_activated()` 收到控件 ID 后调用 `HelloApplication::handleEvent()`。
- **macOS / AppKit** 的 `objc-src/macos_bridge.mm` 记录触发事件的控件 ID。`php-src/main.php` 在事件循环中调用 `ui_next_event()` 取得 ID，再交给同一个 `HelloApplication::handleEvent()`。

两个示例都使用 `mode: bin`，由 TypePHP 的 `main()` 进入应用。若已有原生宿主需要加载 TypePHP 库，可以使用 [mode: lib](library.md)，在首次回调前初始化运行时，等所有回调结束后再关闭。

iOS 真机和模拟器需要各自的目标配置和 SDK。打包、签名及安装步骤见 [Android、iOS 与 macOS 原生应用](mobile-native.md)。
