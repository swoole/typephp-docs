# 将任意格式的文件嵌入可执行文件

`embedded-files` 可以将**任意格式的普通文件**打包进 TypePHP 可执行文件。可以指定单个文件，也可以指定目录，编译器会递归收集目录中的文件。文本、二进制数据和没有扩展名的文件都能嵌入。

所有选中的文件都会保留原始字节。**只有需要由 ZendVM 执行的 `.php` 脚本才会额外通过 OPcache 编译为 opcode**。

| 文件 | 构建时如何处理 | 运行时如何使用 |
| --- | --- | --- |
| HTML、CSS、JavaScript、JSON、模板等文本文件 | 原样打包 | 用 `file_get_contents()` 读取内容 |
| 图片、字体、音频、压缩包等二进制文件 | 原样打包，保留零字节，无需 Base64 编码 | 用 `file_get_contents()` 读取二进制字符串 |
| 未经 AOT 编译的 `.php` 脚本 | 保留文件内容，另存 OPcache 生成的 opcode | 通过 `require`、`require_once` 或 Composer 自动加载器按需执行 |
| 已成功 AOT 编译的 `.php` 文件、`.stub.php` 声明文件 | 保留文件内容，不额外生成 opcode | AOT 代码使用原生实现，stub 仅提供声明 |

## 示例：同时嵌入静态资源和 PHP 脚本

在项目根目录创建 `assets` 和 `scripts` 目录。把样式表 `site.css` 和图片 `logo.png` 放入 `assets`，在 `scripts/banner.php` 中写入 `<?php echo "TypePHP\n";`。项目的 `project.yml` 如下。

```yaml
name: demo
mode: bin
sources:
  - app.php
embedded-files:
  - assets
  - scripts/banner.php
```

在项目根目录的 `app.php` 中，使用原来的路径加载脚本、读取文本和图片。

```php
<?php

function main(): void
{
    require __DIR__ . '/scripts/banner.php';

    $css = file_get_contents(__DIR__ . '/assets/site.css');
    $png = file_get_contents(__DIR__ . '/assets/logo.png');
    echo $css, "\n";
    echo 'PNG: ', strlen($png), " bytes\n";
}
```

已通过 Composer 安装 TypePHP 的项目可以这样构建并运行。

```bash
php vendor/bin/tpc.php project.yml --job 1
./demo
```

程序会输出 `TypePHP`、样式表内容和图片的字节数。发布时无需另行复制 `assets` 和 `scripts/banner.php`。如果只需要静态资源，删去配置中的 `- scripts/banner.php` 和代码中的 `require` 即可。

含有[泛型语法](generics.md)或[异步原语](async.md)的文件应放入 `sources` 进行 AOT 编译。仅放在 `embedded-files` 中并交给 OPcache 编译的 PHP 脚本必须使用标准 PHP 语法。使用 `std::router()` 时，编译器会按需加入内置的 FastRoute，无需把路由库加入 `vendor` 或 `embedded-files`。

## 哪些文件函数能访问内嵌资源？

**读取已知路径可以命中内嵌文件，扫描目录只能看到磁盘上的内容。** PHPX 接管了 PHP 本地文件流（`file://`）的文件打开和状态查询。用 `__DIR__` 拼出原始路径后，以只读模式打开时优先读取内嵌内容，未命中时再尝试真实文件系统。

### 支持的读取和查询操作

| 操作 | 常用函数 | 行为 |
| --- | --- | --- |
| 按路径读取 | `file_get_contents()`、`file()`、`readfile()` | 分别读取为字符串、按行返回数组、直接输出内容。读取 `.php` 文件得到源码字节。 |
| 打开只读流 | `fopen($path, 'r')`、`fopen($path, 'rb')` | 命中内嵌文件时返回只读内存流。 |
| 读取已打开的流 | `fread()`、`fgets()`、`fgetc()`、`fgetcsv()`、`stream_get_contents()`、`stream_get_line()` | 从当前流位置读取数据。 |
| 定位和输出 | `fseek()`、`ftell()`、`rewind()`、`feof()`、`fpassthru()`、`stream_copy_to_stream()`、`fclose()` | 可定位、输出或复制到另一条可写流，用完后关闭。 |
| 查询文件 | `file_exists()`、`is_file()`、`is_readable()`、`filesize()`、`stat()`、`fstat()` | 可查询文件类型和字节数。`fstat()` 接收已打开的流。时间戳等元数据由运行时生成，不能用 `filemtime()` 判断源文件是否更新。 |
| 加载 PHP 脚本 | `include`、`include_once`、`require`、`require_once` | 通过 PHP 脚本加载机制执行已嵌入的 opcode。 |

### 哪些操作会访问真实文件系统？

| 操作 | 常用函数或类 | 结果 |
| --- | --- | --- |
| 通配符匹配 | `glob()`、`GlobIterator` | 直接匹配磁盘路径，无法发现只存在于可执行文件中的资源。 |
| 目录遍历 | `scandir()`、`opendir()`、`readdir()`、`DirectoryIterator`、`FilesystemIterator`、`RecursiveDirectoryIterator` | PHPX 没有提供内嵌目录的遍历接口。这些操作沿用原生目录实现，只列出磁盘条目。 |
| 解析真实路径 | `realpath()` | 需要真实路径。仅内嵌的文件可能返回 `false`，请直接把 `__DIR__` 拼出的路径交给读取函数。 |
| 写入或修改 | `file_put_contents()`、`fopen()` 的 `w`、`a` 等模式、`rename()`、`unlink()`、`mkdir()`、`rmdir()` | 不会修改归档，可能修改同名磁盘文件或目录。日志、缓存和上传文件应放在独立的可写目录中。 |

`is_dir()` 可以根据已嵌入文件的路径前缀识别父目录。即使它返回 `true`，`scandir()` 仍可能因为磁盘上没有该目录而失败。第三方扩展如果直接调用操作系统的文件 API，也无法访问内嵌内容。

### 用资源清单替代 glob()

将下面的检查代码放进前面示例的 `main()` 中。开发时磁盘上也有 `assets/logo.png`，两种方式都能找到它。将程序部署到没有原始资源目录的环境后，`is_file()` 仍返回 `true`，而 `glob()` 通常返回空数组。

```php
$dir = __DIR__ . '/assets';
var_dump(is_file($dir . '/logo.png'));
var_dump(glob($dir . '/*.png'));
```

需要批量读取时，在构建前生成或维护一份 `assets/files.txt`，每行写一个相对于 `assets` 的文件名。前面示例已嵌入整个 `assets` 目录，清单也会随之打包。

```text
site.css
logo.png
```

在 `main()` 中先读取清单，再按文件名逐个读取资源。增删资源时同步更新清单并重新构建。

```php
$dir = __DIR__ . '/assets';
$names = file($dir . '/files.txt', FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);
if ($names === false) {
    throw new RuntimeException('Cannot read assets/files.txt');
}
foreach ($names as $name) {
    $bytes = file_get_contents($dir . '/' . $name);
    if ($bytes === false) {
        throw new RuntimeException('Cannot read ' . $name);
    }
    echo $name, ' ', strlen($bytes), " bytes\n";
}
```

## 发布时嵌入 Composer 依赖

开发构建不启用 `embedded-files`，直接使用工作区中的 `vendor`。发布构建通过
YAML `include` 复用公共配置，并只在发布阶段嵌入依赖。

`project.yml`：

```yaml
name: myapp
mode: bin
build-dir: build

sources:
  - app.php
  - src

ignore:
  - src/legacy
```

`project-release.yml`：

```yaml
include: project.yml
optimize: 2

embedded-files:
  - vendor
  - resources/config
```

构建发布版本：

```bash
composer install --no-dev --classmap-authoritative
tpc project-release.yml
```

在干净的发布工作目录执行上述 `composer install --no-dev`：`require-dev`
中的包不会进入 `vendor`，从而不会被 `embedded-files` 打进可执行文件。已有开发用
`vendor` 时应先使用干净的发布目录，避免残留文件；再按需缩小嵌入范围。详见
[缩小可执行文件](reduce-binary-size.md)。

项目根目录的 `app.php` 仍按普通 Composer 方式启动自动加载器：

```php
<?php

function main(): void
{
    require_once __DIR__ . '/vendor/autoload.php';

    $application = new App\Application();
    $application->run();
}
```

生成的可执行文件可以移到没有项目源码和 `vendor` 目录的位置运行：

```bash
mkdir -p /tmp/myapp-release
cp myapp /tmp/myapp-release/
cd /tmp/myapp-release
./myapp
```

这里的“独立运行”是指不再需要 PHP CLI、Composer 安装和磁盘上的 PHP 项目文件。
程序仍需要构建方式所对应的 `libphp`、PHPX 及其他原生共享库；这些依赖需随发布包
提供，或使用项目支持的静态链接方式处理。

## `sources`、`ignore` 和 `embedded-files` 的关系

三个配置项承担不同职责：

| 配置               | 作用                                               |
|------------------|--------------------------------------------------|
| `sources`        | 选择要翻译为 C++ 并编译为机器码的 PHP/C/C++ 文件。                |
| `ignore`         | 从 `sources` 的扫描结果中排除文件。                          |
| `embedded-files` | 原样打包所有选中的文件，仅为需要由 ZendVM 执行的 PHP 脚本额外生成 opcode。 |

一个文件可以同时由 `sources` 和 `embedded-files` 选中：

- 成功进入 AOT 的 PHP 文件使用原生实现，不再生成重复 opcode；
- 被 `ignore` 排除或因不支持的语法而未进入 AOT 的 PHP 文件会进入 opcode 表；
- `ignore` 不会从 `embedded-files` 中删除文件；
- `.stub.php` 只作为 API 声明原样打包，不会生成可执行 opcode。

因此可以先让应用代码进入 `sources`，再将整个 `vendor` 放入
`embedded-files`。支持 AOT 的文件继续以机器码运行，其余依赖由 ZendVM 按需执行。

```yaml
sources:
  - src
  - vendor/acme/optimized-package/src

embedded-files:
  - vendor
```

`embedded-files` 没有单独的排除列表。若不希望打包某个子目录，应列出实际需要的
目录或文件，而不是配置整个上级目录。

## 支持的配置格式

该配置只在 YAML 项目中显式启用，值必须是列表。每一项可以是文件、目录或带条件的
路径，相对路径以最外层项目 YAML 所在目录为基准。

```yaml
embedded-files:
  - vendor
  - resources/app.json
  - path: resources/windows
    if: PHP_OS_FAMILY == "Windows"
  - path: resources/php85
    if: PHP_VERSION_ID >= 80500
```

目录会被递归扫描，其中的所有普通文件都会进入归档。除 PHP 文件外，JSON、YAML、
模板和其他资源也会按原始字节保存。

`embedded-files` 的相对路径以最外层项目 YAML 所在目录为基准。`__DIR__` 始终指向当前 PHP 源文件的原始目录。读取项目根目录中的 `resources/app.json` 时，要根据调用位置选择路径。

```php
// app.php
$config = file_get_contents(__DIR__ . '/resources/app.json');
```

```php
// src/main.php
$config = file_get_contents(__DIR__ . '/../resources/app.json');
```

在 `src/main.php` 中省略 `../` 会查找 `src/resources/app.json`，即使资源已打包也会读取失败。

## 构建环境要求

`embedded-files` 仅支持普通的 `mode: bin` 构建。它不适用于 `ext`、`lib`、Nano、
WASI、iOS 或 Android 目标。

构建机必须具备：

1. 与目标 `libphp` 匹配的 `php` 或 `php.exe`；
2. 可由该 CLI 加载的 Zend OPcache 扩展；
3. 与最终运行时一致的 PHP 完整版本、ZTS/NTS、Debug 模式和整数宽度。

可以先检查构建 PHP：

```bash
php -r 'var_dump(PHP_VERSION, PHP_ZTS, extension_loaded("Zend OPcache"), function_exists("opcache_compile_file"));'
```

普通 Embed 构建即使只嵌入静态资源，当前编译器也会检查构建机上的 PHP CLI 和 OPcache。检查时使用 `-n`，并尝试从标准位置加载扩展。非 PHP 文件直接进入归档，不经过 OPcache 编译。

OPcache 只参与构建期序列化。运行生成的程序时：

- 不需要启用或安装 OPcache 扩展；
- 不需要 PHP CLI；
- 不需要执行 `composer install`；
- 不需要磁盘上的 `vendor/autoload.php` 或其他已嵌入文件。

二进制中的 opcode 与 PHP 完整版本绑定。若运行时 PHP 与生成 opcode 的 PHP 版本
不同，程序会在启动时报告版本不匹配，而不会继续执行不兼容的字节码。

## 构建输出和日志

首次构建会看到类似输出：

```text
embedded-files: found 3012 files (2886 PHP)
Generating embedded opcodes for 2886 PHP files
Vendor opcode cache: 0 reused, 2886 to generate
Packed 3012 files and 2886 opcode blobs
```

再次构建时，满足缓存条件的 Composer vendor opcode 会被复用：

```text
Vendor opcode cache: 2886 reused, 0 to generate
Packed 3012 files and 2886 opcode blobs
```

内部 opcode、归档和对象文件位于 `build-dir/cache`。生成的
`embedded-opcodes-<name>.cc` 只包含可读的索引代码，大块文件内容不会展开成 C++
数组。

OPcache 无法编译且预期不会被 `require` 的 PHP 文件会显示
`Skipping non-executable embedded PHP file`，文件原始内容仍会被打包。若程序实际会
加载该文件，应修复构建错误，不能忽略这条日志。

## vendor opcode 缓存

只有目录名为 `vendor` 且根目录存在 `autoload.php` 时，TypePHP 才启用持久 opcode
缓存。缓存键包含：

- vendor 根目录路径和目录 mtime；
- PHP CLI 与 OPcache 二进制签名；
- PHP 版本、ZTS/Debug 模式及整数宽度。

其他目录中需要由 ZendVM 执行的 PHP 脚本会在每次构建时重新生成 opcode。图片、样式表等静态资源不使用 opcode 缓存。

直接修改 vendor 中一个已有文件不一定改变 vendor 根目录 mtime。此时使用
`--force` 重新生成：

```bash
tpc project-release.yml --force
```

Composer `install` 或 `update` 通常会重建根目录内容和 autoload 文件，但发布流程仍应
在依赖发生人工修改或缓存结果可疑时使用 `--force`。

## 性能和发布建议

嵌入大量 vendor 文件会增大最终二进制、链接输入和进程启动成本。对于频繁启动大量
短进程的 PHPT、单元测试或本地开发，这部分固定成本会很明显。因此建议：

- 开发和测试使用不含 `embedded-files` 的 `project.yml`；
- 只在交付构建使用 `project-release.yml`；
- 保留同一个 `build-dir` 以复用 opcode、归档和对象缓存；
- 修改 vendor 内容但缓存未失效时再使用 `--force`。

Composer autoload 仍是懒加载：只有代码首次引用某个类时，对应 vendor opcode 才由
ZendVM 执行。打包整个 vendor 不会在程序启动时执行全部 PHP 文件。

## 常见问题

### 为什么配置后仍然需要 Composer autoload？

`embedded-files` 改变的是文件保存位置和 PHP 文件的编译来源，不会替代 Composer
生成的类映射与 PSR-4 规则。程序仍然 `require_once` 同一个
`vendor/autoload.php`，只是该文件和后续类文件都从二进制内存表加载。

### 能否只把 `vendor/autoload.php` 放进去？

不能。autoload 文件只包含加载规则，真正的包文件也必须存在于 `embedded-files`
中。通常应直接配置整个 `vendor`。

### 运行主机需要 OPcache 吗？

不需要。反序列化和执行支持已经随 PHPX 链入程序。OPcache 扩展只用于构建 opcode。

### FPM 中出现 Undefined global variable $_SERVER / $_ENV / $_REQUEST？

旧版 PHPX 内嵌 opcode 加载器遗漏了 PHP 的延迟超全局变量初始化。PHP 8.4/8.5
加载器已补上 OPcache 的初始化流程；升级到包含此修复的 PHPX 后，重新编译应用
二进制即可。已发布的旧二进制不会随 PHPX 源码更新而自动修复。

暂时无法重新编译时，在 FPM 实际加载的 `php.ini` 中设置：

```ini
auto_globals_jit = Off
```

也可以在启动命令中添加 `-d auto_globals_jit=0`。这是启动配置，不能在请求代码中
通过 `ini_set()` 修改。

若数组存在但缺少具体字段，应检查 `variables_order` 是否包含 `S`，以及 Web
网关发送的 FastCGI 参数。`$_ENV` 要导入系统环境变量，还需要 `variables_order`
包含 `E`；`$_REQUEST` 的 GET/POST 合并规则由 `request_order` 等 PHP 配置决定。

### 这是否能保护 PHP 源码？

不要把它当作加密或源码保护功能。为了支持普通文件读取，归档中包含所选文件的原始
字节；能够分析二进制文件的人仍可能提取这些内容。

### vendor 代码依赖其他 PHP 扩展怎么办？

即使将 `.so` 或 `.dll` 文件嵌入可执行文件，PHP 也不会自动将它加载为扩展。需要 `curl`、`pdo_mysql` 等扩展时，请用 `ext-deps` 或 `extension-dependencies` 声明依赖，并在目标运行时提供相应扩展。

```yaml
ext-deps:
  - curl
  - pdo_mysql
```
