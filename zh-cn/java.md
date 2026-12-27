# Java 与 Kotlin

先确定谁启动应用。如果已有一个 Java 类或 JAR，TypePHP 程序可以通过 JNI 在进程内启动 JVM 并调用它。如果应用由 Android 启动，Java 端可以加载 TypePHP 共享库，将界面事件交给 TypePHP 处理。

## 在 TypePHP 中调用 Java 类

[JNI 示例](https://github.com/swoole/typephp/tree/master/examples/jni)提供了一组 `jni_*` 函数。它们由示例的 C++ 桥接代码实现，使用时需要把桥接源码和声明一起加入项目。下面调用 [Hello.java](https://github.com/swoole/typephp/blob/master/examples/jni/Hello.java) 中的 `Hello(String name, int age)` 构造方法和 `greet(String greeting)` 实例方法。

### 准备项目

在已通过 [Composer](composer.md) 安装 TypePHP 的 Linux 项目根目录中，从示例复制以下文件，保留目录结构。

| 文件 | 作用 |
| --- | --- |
| `Hello.java` | 用于验证调用的 Java 类 |
| `php-src/jni.stub.php` | 向 TypePHP 声明函数参数和返回类型 |
| `cpp-src/jni.cc` | 启动 JVM，查找 Java 类和方法，转换参数和返回值 |

创建 `project.yml`。下面使用 Linux x86-64 上的 OpenJDK 25。请把所有 JDK 路径替换为本机的安装路径，包括最后一行的运行时库搜索路径。

```yaml
name: java_demo
mode: bin
output: java_demo
sources:
  - main.php
  - php-src/jni.stub.php
  - cpp-src/jni.cc
include-paths:
  - /usr/lib/jvm/java-25-openjdk-amd64/include
  - /usr/lib/jvm/java-25-openjdk-amd64/include/linux
link-paths:
  - /usr/lib/jvm/java-25-openjdk-amd64/lib/server
link-libs: [jvm]
ld-flags:
  - -Wl,-rpath,/usr/lib/jvm/java-25-openjdk-amd64/lib/server
```

### 创建对象并调用方法

创建 `main.php`。先用类句柄查找方法，再把对象句柄和方法句柄交给 `jni_call()`。将调用放在单独的函数中，可以让局部句柄在关闭 JVM 前释放。

```php
<?php
function greetFromJava(): void
{
    $class = jni_find_class('Hello');
    $hello = jni_new_object($class, ['Swoole', 8]);
    $greet = jni_find_method($class, 'greet');
    echo jni_call($hello, $greet, ['Hi']), "\n";
}

function main(): void
{
    jni_init('.');
    try {
        greetFromJava();
    } finally {
        jni_destroy();
    }
}
```

从项目根目录执行以下命令。`javac` 在当前目录生成 `Hello.class`，与 `jni_init('.')` 指定的类路径一致。

```bash
javac Hello.java
php vendor/bin/tpc.php project.yml --job 1
./java_demo
```

预期输出为 `Hi, I'm Swoole, 8 years old`。

## 换成已有的 JAR

假设业务类 `com.example.Greeter` 位于 `lib/app.jar`，依赖 `lib/common.jar`，并提供与示例相同的构造方法和实例方法。

1. 将初始化调用改为 `jni_init('.:lib/app.jar:lib/common.jar')`。Linux 用冒号分隔类路径，部署时需要一起提供这些 JAR 和 JVM。
2. 将类查找改为 `jni_find_class('com.example.Greeter')`。桥接代码会把包名中的点转换为 JNI 使用的斜杠。
3. 如果原库使用复杂重载、泛型集合或静态工厂方法，可以先写一个简单的 Java 适配类，对外提供参数明确的实例方法。

示例会把 Java 字符串和基本数值转换为 TypePHP 字符串和数值，其他对象通常以句柄返回。Java 数组参数需要 Java 对象句柄。示例按参数个数选择构造方法，同一参数个数的多个构造方法可能无法正确区分。

示例缓存了当前线程的 `JNIEnv*`，请在同一线程内完成调用。多线程项目应保存 `JavaVM*`，按线程获取 `JNIEnv*`，并在所有调用结束后关闭 JVM。详见 [JNI Invocation API](https://docs.oracle.com/en/java/javase/25/docs/specs/jni/invocation.html)。

## 调用 Kotlin/JVM 类

Kotlin/JVM 可以复用上面的 JNI 桥接。把下面的类保存为 `Greeter.kt`，用与 `Hello` 相同的构造参数和实例方法验证调用。

```kotlin
package com.example

class Greeter(private val name: String, private val age: Int) {
    fun greet(greeting: String): String =
        "$greeting, I'm $name, $age years old"
}
```

使用 [Kotlin 命令行编译器](https://kotlinlang.org/docs/command-line.html) 生成包含 Kotlin 运行时的 JAR。

```bash
kotlinc Greeter.kt -include-runtime -d greeter.jar
```

在前面的 `main.php` 中替换两处调用，保留 `jni_new_object()`、`jni_find_method()` 和 `jni_call()`。

```php
// main()
jni_init('greeter.jar');

// greetFromJava()
$class = jni_find_class('com.example.Greeter');
```

重新编译 TypePHP 程序并从 JAR 所在目录启动，预期输出仍为 `Hi, I'm Swoole, 8 years old`。如果库主要提供 `suspend` 函数或带默认参数的重载，可以在 Kotlin 端封装成普通 JVM 实例方法，再交给 JNI 调用。

## 从 Android 调用 TypePHP

Android 已经提供 Java 运行环境，无需调用上面的 `jni_init()`。[Android 示例](https://github.com/swoole/typephp/tree/master/examples/android-native)使用 `mode: lib` 构建共享库。以下代码位于 `MainActivity` 类中。

```java
static {
    System.loadLibrary("typephp_android_hello");
}

private native void nativeApplicationDidLaunch();
private native void nativeControlActivated(int controlId);
```

1. `MainActivity.onCreate()` 调用 `nativeApplicationDidLaunch()`。`cpp-src/android_bridge.cc` 用 `TYPEPHP_RUNTIME_INIT(typephp_android_hello)` 初始化一次 TypePHP 运行时。
2. 用户点击控件时，Java 调用 `nativeControlActivated(controlId)`。JNI 桥接把控件 ID 传给 `php-src/android-main.php` 中的 `typephp_application_control_activated()`。
3. TypePHP 通过 `ui_set_control_text()` 等桥接函数调用 Java 方法，更新原生控件。

在自己的项目中，需同步修改 Java 包名、类名和对应的 JNI 入口。构建 APK 和选择 SDK 的步骤见[原生应用](mobile-native.md)。线程和引用管理见 [Android JNI 指南](https://developer.android.com/ndk/guides/jni-tips)。

### 在 Kotlin Activity 中声明原生方法

用 Kotlin 编写 `MainActivity` 时，将对应的成员写在类中。保留示例的包名 `com.swoole.typephp`、类名和两个实例方法的签名，原有 JNI 入口就可以继续使用。

```kotlin
companion object {
    init {
        System.loadLibrary("typephp_android_hello")
    }
}

private external fun nativeApplicationDidLaunch()
private external fun nativeControlActivated(controlId: Int)
```

按 [Kotlin 的 JNI 规则](https://kotlinlang.org/docs/java-interop.html#using-jni-with-kotlin) 用 `external` 声明方法。仍需在 `onCreate()` 中调用 `nativeApplicationDidLaunch()`，并保留桥接代码回调的 UI 方法。以上代码适用于由 Kotlin 工具链构建的 Android 项目，仓库示例的打包脚本使用 Java 源文件。
