# Java

Start with the application entry point. A TypePHP program can start a JVM through JNI and call an existing Java class or JAR in the same process. In an Android app, Java can load a TypePHP shared library and forward UI events to TypePHP.

## Calling a Java class from TypePHP

The [JNI example](https://github.com/swoole/typephp/tree/master/examples/jni) provides the `jni_*` functions used below. Include its C++ bridge and stub in your project to make these functions available. This example calls the `Hello(String name, int age)` constructor and the `greet(String greeting)` instance method in [Hello.java](https://github.com/swoole/typephp/blob/master/examples/jni/Hello.java).

### Set up the project

Start in the root of a Linux project with TypePHP installed through [Composer](composer.md). Copy these files from the example, keeping the directory structure.

| File | Purpose |
| --- | --- |
| `Hello.java` | Java class for testing the integration |
| `php-src/jni.stub.php` | Declares parameter and return types for TypePHP |
| `cpp-src/jni.cc` | Starts the JVM, looks up classes and methods, and converts arguments and results |

Create `project.yml`. The paths below assume OpenJDK 25 on x86-64 Linux. Replace all JDK paths with your local installation paths, including the runtime library search path on the last line.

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

### Create an object and call a method

Create `main.php`. Look up the method on the class handle, then pass the object and method handles to `jni_call()`. Keeping the handles local to a separate function lets them go out of scope before the JVM shuts down.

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

Run these commands from the project root. `javac` writes `Hello.class` to the current directory, which matches the class path passed to `jni_init('.')`.

```bash
javac Hello.java
php vendor/bin/tpc.php project.yml --job 1
./java_demo
```

The expected output is `Hi, I'm Swoole, 8 years old`.

## Using an existing JAR

Suppose `lib/app.jar` contains a class named `com.example.Greeter` with the same constructor and instance method as above, and depends on `lib/common.jar`.

1. Initialize the JVM with `jni_init('.:lib/app.jar:lib/common.jar')`. Linux uses a colon to separate class path entries. Deploy the JARs and the JVM with the application.
2. Look up the class with `jni_find_class('com.example.Greeter')`. The bridge converts dots in package names to JNI slashes.
3. For libraries with complex overloads, generic collections or static factory methods, consider writing a small Java adapter that exposes instance methods with unambiguous parameters.

The example converts Java strings and primitive numbers to TypePHP strings and numbers. Other objects generally come back as handles. Java array arguments require Java object handles. The bridge selects constructors by argument count, so it can pick the wrong one when multiple constructors have the same arity.

The example caches the current thread's `JNIEnv*`. Keep all calls on that thread. In a multithreaded bridge, retain the `JavaVM*`, obtain a separate `JNIEnv*` for each thread and shut down the JVM after all calls finish. See the [JNI Invocation API](https://docs.oracle.com/en/java/javase/25/docs/specs/jni/invocation.html).

## Calling TypePHP from Android

Android already provides the Java runtime, so skip `jni_init()`. The [Android example](https://github.com/swoole/typephp/tree/master/examples/android-native) uses `mode: lib` to build a shared library. The following declarations belong inside `MainActivity`.

```java
static {
    System.loadLibrary("typephp_android_hello");
}

private native void nativeApplicationDidLaunch();
private native void nativeControlActivated(int controlId);
```

1. `MainActivity.onCreate()` calls `nativeApplicationDidLaunch()`. The bridge in `cpp-src/android_bridge.cc` initializes the TypePHP runtime once with `TYPEPHP_RUNTIME_INIT(typephp_android_hello)`.
2. When the user taps a control, Java calls `nativeControlActivated(controlId)`. The JNI bridge passes the control ID to `typephp_application_control_activated()` in `php-src/android-main.php`.
3. TypePHP calls Java methods through bridge functions such as `ui_set_control_text()` to update native controls.

When adapting the example, keep JNI entry points in sync with the Java package and class names. See [Native Applications](mobile-native.md) for SDK selection and APK builds, and [Android JNI tips](https://developer.android.com/ndk/guides/jni-tips) for threads and reference management.
