# 编译项目

推荐使用 TypePHP 自举编译生成的二进制编译器：

```text
./tpc
```

基本格式：

```bash
./tpc <PHP 文件、目录或 project.yml> [选项]
```

如果已经把二进制所在目录加入 `PATH`，也可以直接使用 `tpc`。Composer 安装方式见[Composer 安装](composer.md)。

TypePHP 的 AOT 源文件可使用[泛型语法](generics.md)和[异步原语](async.md)。用 `tpc` 编译这些文件。直接用 `php` 执行或用 `php -l` 检查时，标准 PHP 解析器无法识别这些扩展语法。异步程序使用 Embed SAPI 的 `bin` 模式，运行环境须加载 Swoole 6.3.0 或更高版本。

## 单文件编译

默认 Embed SAPI 下，PHP 文件必须提供全局 `main()` 入口：

```php
<?php

function main(): void
{
    echo "Hello TypePHP\n";
}
```

编译：

```bash
./tpc hello.php
```

默认生成与入口文件同名的可执行程序：

```bash
./hello
```

指定优化等级和输出路径：

```bash
./tpc hello.php -O2 -o build/hello
```

如果 Nano 或 php-builder 生成的可执行文件过大，参阅[缩小可执行文件](reduce-binary-size.md)：
发布时可对 Linux/macOS 产物使用 `strip`，嵌入 `vendor` 前可安装不含开发包的
Composer 依赖。

PHP/PHPX 安装路径、`PHPRC`、动态库搜索路径等设置见[环境变量](environment-variables.md)。

编译成功后立即运行：

```bash
./tpc hello.php -O2 --run
```

## 编译目录

传入目录时，编译器会递归扫描其中的 PHP 文件：

```bash
./tpc src/ -O2 -o app
```

目录模式适合结构简单的项目。需要精确控制源码、忽略文件、C++ 源码和链接参数时，应使用 `project.yml`。

## 使用 project.yml

```yaml
name: my-app
version: 1.0.0

sources:
  - src
  - main.php

ignore:
  - src/DevelopmentOnly.php

build-dir: build
```

执行：

```bash
./tpc project.yml -O2
```

配置文件路径可以使用任意文件名，只要扩展名是 `.yml` 或 `.yaml`。相对路径以配置文件所在目录为基准。

完整字段见 [project.yml 配置](project-yml.md)。

## 构建模式

默认 `bin` 模式生成可执行程序：

```bash
./tpc project.yml -m bin
```

`lib` 模式生成可供其他 TypePHP 项目链接的动态库：

```bash
./tpc project.yml -m lib
```

创建、发布和引用动态库的完整步骤见[TypePHP 动态库](library.md)。

`ext` 模式生成 PHP 扩展：

```bash
./tpc extension.yml -m ext -o my_extension
```

扩展依赖 `pdo_mysql`、`curl` 等其他 PHP 模块时，可在 YAML 中使用 `extension-dependencies`（简写为 `ext-deps`）将必需依赖写入 Zend 模块元数据。两个配置名不能同时出现。该配置不会自动加载扩展，也不同于原生库的 `link-libs`；完整配置和部署顺序见 [project.yml：PHP 扩展依赖](project-yml.md#php-扩展依赖)。

`mode` 只表达产物类型。`bin` 模式还可以通过独立的 `sapi` 选择 `embed`、`cli`、
`fpm`，并用 `php-builder` 从 php-src 构建不依赖宿主机 PHP 的私有静态运行时。
默认 `sapi: embed` 仍可直接链接宿主机 `libphp`；CLI 和 FPM 则必须启用
`php-builder`。配置语义、入口脚本、多目标输出、扩展收集和缓存机制见
[PHP Builder 与 SAPI](php-builder.md)。

如果希望生成不依赖 `libphp`、不包含 ZendVM 的原生可执行文件或共享库，可使用
`--nano`。Nano 会把 PHP Nano 与 PHPX 的 C/C++ 源码直接加入应用构建，支持
`mode: bin` 和 `mode: lib`，不支持 `mode: ext`。具体安装方法、库生命周期、平台
差异和功能边界见 [Nano 原生编译](nano.md)。

如果项目只使用框架中的部分组件，可在普通 `bin` + `embed` 构建中加上
`--tree-shaking`，从全局 `main()` 开始分析并跳过不可达的 PHP 文件。
详见[文件级可达性裁剪](tree-shaking.md)。

## 检查生成代码

`--dry` 只生成 C++ 文件，不调用 C++ 编译器和链接器：

```bash
./tpc project.yml --dry
```

生成目录默认为项目的 `build`，也可指定：

```bash
./tpc project.yml --dry --build-dir /tmp/typephp-build
```

## 常用命令

```bash
# 查看帮助和版本
./tpc --help
./tpc --version

# 发布构建
./tpc project.yml -O2 -j8

# 调试构建
./tpc project.yml --debug

# 强制忽略缓存重新编译
./tpc project.yml --force

# 生成并立即运行
./tpc project.yml --run
```

所有参数见[命令行参数](options.md)。
