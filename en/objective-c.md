# Objective-C

On macOS and iOS, use Objective-C++ to connect TypePHP to existing Objective-C classes, system frameworks and third-party SDKs. Keep existing Objective-C code in `.m` files. Use a `.mm` file for bridge code that needs both Objective-C and PHPX.

| Resource | How to use it |
| --- | --- |
| Foundation and existing Objective-C classes | Import the headers in a `.mm` file and call class or instance methods |
| AppKit and UIKit | Let native code manage windows and controls and pass events to TypePHP |
| Third-party frameworks | Import the public headers and link a framework built for your target platform and architecture |

## Calling an Objective-C class from TypePHP

Build a macOS command-line program that calls `apple_identifier()` from TypePHP. An Objective-C class generates the identifier using Foundation's [NSUUID](https://developer.apple.com/documentation/foundation/nsuuid). Put the following files in the root of a project with TypePHP installed through [Composer](composer.md).

### 1. Prepare the Objective-C class

`TPIdentifier.h` declares the interface and `TPIdentifier.m` implements the method. For an existing class, reuse its original header and implementation.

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

### 2. Declare the TypePHP interface and write the bridge

Declare the function in `api.stub.php`.

```php
<?php
function apple_identifier(): string {}
```

Implement the matching `php_apple_identifier()` function in `bridge.mm`. Copy the UUID text into a `php::Str` so TypePHP owns the returned string. Avoid retaining the [UTF8String](https://developer.apple.com/documentation/foundation/nsstring/utf8string) pointer to a temporary string after the autorelease pool drains.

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

Call the function from `main.php`.

```php
<?php
function main(): void
{
    echo apple_identifier(), "\n";
}
```

### 3. Build and run

Set up Clang and the TypePHP build environment on macOS, then create `project.yml`. The compiler selects the language by file extension. It applies `c-flags` to `.m` files and `cxx-flags` to `.mm` files. This example enables automatic reference counting (ARC) for both and links Foundation.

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

Each run prints a UUID. To integrate an existing SDK, call its API from `bridge.mm` and adjust the header search paths and linker options in [project.yml](project-yml.md). If the SDK ships a compiled framework, link it and omit its implementation files from the build.

## Calling Swift through Objective-C++

Expose an Objective-C-compatible API for the parts of an existing Swift framework you want to reuse. In the macOS example above, keep `main.php` and `api.stub.php` and move identifier generation into Swift.

Create a macOS dynamic framework named `IdentifierKit` in Xcode. Set **Defines Module** to `Yes`, enable **Install Objective-C Compatibility Header** and add `Identifier.swift` to the framework target.

```swift
import Foundation

@objc(TPSwiftIdentifier)
public final class Identifier: NSObject {
    @objc public static func makeIdentifier() -> String {
        UUID().uuidString
    }
}
```

Build the framework for the application’s architecture. Following [Apple’s Swift import guide](https://developer.apple.com/documentation/swift/importing-swift-into-objective-c), use the Xcode-generated `IdentifierKit-Swift.h` to access the Swift class. Replace `bridge.mm` with the following code.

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

Place `IdentifierKit.framework` in `Frameworks/` under the project root. Keep `name`, `mode`, `output` and `cpp-compiler` in `project.yml`. Replace the source list and build flags with these settings, using the actual absolute path in both `-F` options.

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

Rebuild and run `./apple_demo` to print a UUID. The runtime search path assumes an `@rpath` install name and a `Frameworks/` directory next to the executable. For an `.app`, adjust the search path to the bundle layout, embed the framework and sign it.

For the reverse direction, import `tpdemo.h` from the [C ABI guide](c-abi.md) in your Swift app’s Objective-C bridging header. Link the library built for the Apple target, then call `demo_init()`, `demo_add()` and `demo_shutdown()` from Swift.

## Passing native UI events to TypePHP

The [Apple native application example](https://github.com/swoole/typephp/tree/master/examples/apple-native) shares the application logic in `php-src/application.php` across two platforms. Each platform delivers events differently.

- **iOS / UIKit** calls `controlActivated:` in `ios-src/uikit_bridge.mm` when the user taps a button. The bridge reads `sender.tag` and calls `php_typephp_application_control_activated()`. In `php-src/ios-main.php`, `typephp_application_control_activated()` passes the control ID to `HelloApplication::handleEvent()`.
- **macOS / AppKit** records the control ID in `objc-src/macos_bridge.mm`. The event loop in `php-src/main.php` reads the ID with `ui_next_event()` and passes it to the same `HelloApplication::handleEvent()` method.

Both examples use `mode: bin` and start in the TypePHP `main()` function. An existing native host can load a TypePHP library built with [mode: lib](library.md). Initialize the runtime before the first callback and shut it down after all callbacks have finished.

Use separate targets and SDKs for iOS devices and the simulator. See [Android, iOS, and macOS Native Applications](mobile-native.md) for packaging, signing and installation.
