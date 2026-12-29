# 性能

先找出程序把时间花在哪里。假设一次请求耗时 100 ms，其中 80 ms 在等待数据库，其余 20 ms 用于计算。即使把计算时间减半，请求仍需 90 ms。此时优先检查查询次数和等待时间。若大部分时间花在遍历、计算和对象访问上，再从下面的优化入手。

下面用四次请求的耗时 `[35, 100, 42, 180]` 毫秒演示不同做法。耗时达到 100 毫秒就算慢请求，因此总耗时应为 357 毫秒，慢请求数应为 2。每个 PHP 示例都可以单独保存为 `app.php`，用 [TypePHP 编译器](compile.md)运行。

```shell
php vendor/bin/tpc.php app.php -O2 --job 1 --run
```

## 机器指令

TypePHP 将 AOT 源码转换为 C++，再由目标平台的工具链生成机器指令。编译器知道操作数类型和调用目标时，可以直接生成数值运算或函数调用，减少 ZendVM 的指令分派。动态加载的脚本、部分内置函数和扩展调用仍会使用 Zend 运行时。

例如，两个原生整数相加可以直接使用整数加法。C++ 编译器可能把小函数内联，也可能把常量表达式直接算出。最终指令取决于目标 CPU、编译选项和调用处的上下文。

## 两种性能特例

以下两种场景的实现成本较高，耗时可能明显超过 Zend PHP。它们不适用常规优化中「额外耗时控制在 30% 以内」的目标。

- **抛出和捕获异常**。正常执行穿过 `try` 和真正执行 `throw` 的成本不同。异常跨函数传播时，TypePHP 可能需要展开 C++ 调用栈、清理局部对象，再匹配 PHP 的异常类型。请把异常留给出错的情况，避免在循环里用它代替普通条件判断。
- **生成器**。TypePHP 使用 Fiber 挂起和恢复生成器。大量创建短生命周期的生成器，每次只产生几个值时，创建闭包、切换上下文和传递结果的开销尤其明显。如果数据已在数组中，可以直接用 `foreach` 遍历。处理大数据流时，仍可使用 `yield` 控制内存占用。

## 原生类型

给计算函数的参数、返回值和参与运算的属性声明准确的[类型](types.md)。默认原生模式下，三种常用标量有各自的表示。

| 类型 | 默认表示 | 适合的用途 |
| --- | --- | --- |
| `int` | 64 位有符号整数 | 计数、下标、整数毫秒 |
| `float` | 双精度浮点数 | 比率、平均值 |
| `bool` | 原生布尔值 | 标志、筛选条件 |

选择类型时先确认数值范围。原生有符号整数溢出不会自动提升为浮点数。计算总耗时时，累加器需要容纳整批数据的总和。对于可能超过整数范围的精确计算，可选用[高精度类型](math.md)。

## 避免类型擦除

普通数组中的值、`mixed` 参数和没有具体类型的动态调用结果可能让编译器丢失类型信息。如果阈值来自配置数组，而且整批请求共用同一阈值，可以在进入循环前校验一次，再把确定的 `int` 传给计算函数。

```php
<?php
function countSlow(array $times, int $limitMs): int
{
    $slow = 0;
    foreach ($times as $ms) {
        if ($ms >= $limitMs) {
            $slow++;
        }
    }
    return $slow;
}

function main(): void
{
    $config = ['limit_ms' => 100];
    $limit = $config['limit_ms'];
    if (!is_int($limit) || $limit < 0) {
        throw new InvalidArgumentException('Invalid limit_ms');
    }
    echo countSlow([35, 100, 42, 180], (int) $limit); // 2
}
```

`array` 只限定了容器类型，未限定每个 `$ms` 的类型。上例假定每个耗时已是整数。对外部输入，应在读入时校验各项。需要动态分派时可以保留 `mixed`，进入计算代码后再按需[恢复类型](type-erasure.md)。

## 使用定宽整数

对于大量同类型数值，缩小存储宽度可以减少内存占用，让相同大小的 CPU 缓存容纳更多元素。下表按 Vector 中 100 万个元素计算，1 MB 为 1,000,000 字节，未计入预留空间、容器和分配器开销。

| 元素类型 | 每个元素 | 100 万个元素 |
| --- | ---: | ---: |
| `int` | 8 字节 | 8 MB |
| `uint32` | 4 字节 | 4 MB |
| `uint16` | 2 字节 | 2 MB |
| `uint8` | 1 字节 | 1 MB |
| `float32` | 4 字节 | 4 MB |

如果单次耗时保证在 0 到 65,535 毫秒之间，可以用 `std::vector<uint16>` 存储，仍用 `int` 求和。只要可能出现 70,000 毫秒的请求，就应选用更宽的类型。写入定宽整数时可能截断或改变符号，写入 `float32` 会按单精度舍入。详见 [Std 容器](std-containers.md)中的存储规则。

## 用 Std 容器代替 Array

反复遍历大量同类型数据时，可以用 [Std 容器](std-containers.md)减少每个元素的存储和访问开销。例如，统计耗时达到 100 毫秒的请求数时，`std::vector<int>` 将整数连续存储，循环可以直接读取整数，省去逐个处理通用 `zval` 的开销。

```php
<?php
function countSlow(std::vector<int> $times, int $limitMs): int
{
    $slow = 0;
    foreach ($times as $ms) {
        if ($ms >= $limitMs) {
            $slow++;
        }
    }
    return $slow;
}

function main(): void
{
    $times = std::vector<int>([35, 100, 42, 180]);
    echo countSlow($times, 100); // 2
}
```

按访问方式选择容器：

- 顺序追加和遍历用 `std::vector<T>`。长度固定时可用 `std::array<T, N>`。
- 按键查找用 `std::map<K, V>`。需要按键排序遍历时用 `std::orderedMap<K, V>`。两者都不保证按插入顺序遍历。
- 需要保留数组的写时复制语义时，可用[强类型数组](typed-arrays.md)中的 List 或 Dict。需要混合存放不同类型的值时，保留普通 `array`。

从已有数组构造 Vector 需要逐项检查并导入数据。尽量在循环外完成一次转换，或直接把采集到的数据写入 Vector。示例中的 `countSlow()` 与调用方共享同一个 Vector，在函数内修改元素会影响调用方。

## 预分配内存

逐个收集数据时，如果能估算总量，可在写入前调用 `reserve()`，减少扩容和搬移。Vector 按元素数预留，Map 按不同键的数量预留，Buffer 按字节预留。例如统计 10 万次请求，若只有 1,000 个不同的用户 ID，按用户计数的 Map 可以预留 1,000 项。

`$times = std::vector<int>(); $times->reserve(1000);` 执行后长度仍是 0，可以从第一个位置开始追加。`std::vector<int>(1000)` 会直接创建 1,000 个值为 0 的元素，下一次追加会写入下标 1000。

## 使用 Buffer 处理二进制数据

要组装二进制消息，特别是写完正文后还要回填长度时，可用 [Buffer](buffer.md)。下面先留出 4 字节，再把两段正文追加到同一块缓冲区，最后按网络字节序写入正文长度。

```php
<?php
function main(): void
{
    $buf = std::writeBuffer(8);
    $buf->fill(0, 4);
    $buf->writeBytes("AB");
    $buf->writeBytes("CD");
    $buf->rewind();
    $buf->writeInt($buf->length() - 4, Bin::UInt32BE);
    echo bin2hex($buf->toString()); // 0000000441424344
}
```

`toString()` 返回不可变快照。快照仍被持有时，后续写入可能触发写时复制。只需要最终报文时，在组装完成后取一次快照。少量简单的字符串拼接直接用 `.=` 即可。

## 对象属性

普通类也能优化属性访问。对象类型和属性名已知时，编译器可以利用声明的属性布局，减少按名称查找的开销。动态属性名、魔术方法和属性 Hook 可能需要额外检查或函数调用。对高频读取的属性，如果能够保证它在整轮计算中不变，且读取没有副作用，可在循环外读取一次。

固定值类型属性（`int`、`float`、`bool`、`string`、`array`）应始终保持声明类型。需要表示缺失值时应显式声明为可空类型，例如 `public ?int $limitMs = null;`。相关限制见[兼容性](compatible.md)。

## 使用强类型对象

[强类型对象](object-type-conversion.md)（Typed Objects）的类或接口类型在编译期已知。编译器可以从 `new User()` 推断类型，也能直接使用参数声明中的 `User`。从普通数组中取回对象时，可以用[关键词方法](keyword-method.md) `toObject(User::class)` 在循环外恢复一次类型。

```php
<?php
class User
{
    public int $limitMs = 100;
}

function main(): void
{
    $context = ['user' => new User()];
    $value = $context['user'];
    $user = $value->toObject(User::class);
    $limit = $user->limitMs;
    $slow = 0;
    foreach ([35, 100, 42, 180] as $ms) {
        if ($ms >= $limit) {
            $slow++;
        }
    }
    echo $slow; // 2
}
```

运行时检查原对象是否满足 `instanceof User`，子类实例也能通过。检查成功后，后续代码可利用静态类型 `User`，对象身份保持不变。无参数的 `toObject()` 只得到通用 `object`。如果类型已知，可以省略转换。

## 用原生类代替动态类

如果一个对象的字段和方法在编译期就能确定，并且只在 AOT 代码中使用，可以把频繁调用的动态类改为[原生类](native-class.md)。例如，对每个请求都要更新总耗时和慢请求数，可以给统计类加上 `#[Native]`。

```php
<?php
#[Native]
class LatencyStats
{
    public int $totalMs = 0;
    public int $slow = 0;

    public function record(int $ms): void
    {
        $this->totalMs += $ms;
        if ($ms >= 100) {
            $this->slow++;
        }
    }
}

function main(): void
{
    $stats = new LatencyStats();
    $times = std::vector<int>([35, 100, 42, 180]);
    foreach ($times as $ms) {
        $stats->record($ms);
    }
    echo $stats->totalMs, " ", $stats->slow; // 357 2
}
```

TypePHP 为 `LatencyStats` 生成固定布局的 C++ 对象。`record()` 直接更新两个整数字段，调用时无需经过 ZendVM 动态分派。对象在循环外创建一次，循环内只更新统计值。

如果对象需要动态属性、反射，或要直接传给 PHP 扩展和动态脚本，请保留普通类。也可以只在计算阶段使用原生类，把统计结果以整数或数组传出。比较性能时，保持输入和编译选项一致，分别测量数据转换和循环本身的耗时。

## 函数/方法调用

在热点代码中优先写出确定的函数名或方法名，例如直接调用 `$stats->record($ms)`。如果算法由配置选择，可以先在循环外选择处理整批数据的函数，避免每个元素都进行一次动态查找。

| 调用方式 | 编译器能利用的信息 |
| --- | --- |
| `strlen($s)` 等内置函数 | 已知的签名和调用目标，有些调用可以专门优化或缓存 |
| AOT 编译的普通函数或方法 | 目标可确定时可以直接调用。方法可能被子类重写时，仍需保留正确的分派行为 |
| `$fn($x)`、`$obj->$method()` 等动态调用 | 当实际目标只能在运行时确定时，需要动态解析。循环内大量调用时应重点测量 |

知道接收者的静态类型并不保证方法一定内联。是否能直接调用取决于目标能否确定，是否展开函数体则由 C++ 优化器决定。需要原地更新标量时，签名明确且类型完全匹配的[强类型引用](strong-references.md)可以使用原生引用。

## 使用原生函数

如果辅助函数只由 AOT 代码直接调用，可以考虑使用 `#[Native]`。下面把慢请求判断提取为一个独立函数，便于多个计算路径复用同一规则。

```php
<?php
#[Native]
function isSlow(int $ms, int $limitMs): bool
{
    return $ms >= $limitMs;
}

function main(): void
{
    $slow = 0;
    foreach ([35, 100, 42, 180] as $ms) {
        if (isSlow($ms, 100)) {
            $slow++;
        }
    }
    echo $slow; // 2
}
```

[原生函数](native-class.md)没有 Zend 包装函数，不能通过 `call_user_func()` 或动态脚本调用。入口 `main()` 必须保留为普通函数。普通 AOT 函数本身也可能生成直接调用，添加注解前应确认调用方式和实际开销。

## 内联闭包与算法融合

对 Std 容器调用 `filter()`、`map()`、`reduce()` 或 `sort()` 时，直接传入签名明确的箭头函数或匿名函数。符合条件的闭包会生成局部 C++ lambda，避免每个元素都经过 ZendVM 回调。需要保存并复用回调时，可用 [`std::func`](std-func.md) 声明签名。

例如，先筛出慢请求，再计算每个请求超过阈值的毫秒数。

```php
<?php
function main(): void
{
    $times = std::vector<int>([35, 100, 42, 180]);
    $excess = $times->filter(fn(int $ms): bool => $ms >= 100)
                    ->map(fn(int $ms): int => $ms - 100);
    foreach ($excess as $ms) {
        echo $ms, "\n";
    }
}
```

输出依次为 `0`、`80`。只想知道慢请求数时，直接使用前面的 `countSlow()` 即可，连结果容器也不必创建。

**开发版的算法融合**可以把符合条件的 `filter()`、`map()` 和末尾的 `reduce()` 或 `count()` 合并为一次遍历，省去中间容器。Vector 和一维 `std::array` 支持这类优化。Map 和 OrderedMap 也可融合部分操作，具体取决于调用顺序和遍历顺序。只读访问原生对象的标量属性也可参与融合。需要复用中间结果时，将该步骤赋给局部变量。详见 [Std 容器](std-containers.md)。

## 两种可以简化的遍历

在频繁执行的短循环里，反复进入内层遍历、为数组元素建立引用都可能让 TypePHP 明显慢于 Zend PHP。性能分析发现这两类热点时，可以先试试下面的写法。

### 找到匹配项后只取第一个值

如果响应状态码允许重试，就取第一次重试的等待时间。用两层 `foreach` 加 `break 2` 来查找时，每检查一个状态码都要重新遍历等待时间列表。这里判断条件只涉及状态码，可以直接用 `in_array()` 查找。

```php
<?php
function main(): void
{
    $retryable = [429, 502, 503];
    $delays = [10, 20, 30];
    $status = 503;
    $delay = 0;

    if ($delays !== [] && in_array($status, $retryable, true)) {
        $delay = $delays[0];
    }
    echo $delay, "\n"; // 10
}
```

第三个参数 `true` 保留了 `===` 的严格比较。这里的等待时间列表从下标 `0` 开始，列表为空时不读取首项。如果匹配条件还要检查每个等待时间，或者内层循环还有其他操作，就保留内层遍历。

### 修改对象属性时按值遍历

只想更新数组中每个对象的属性时，直接写 `foreach ($requests as $request)`。循环变量和数组元素指向同一个对象，省去 `&` 就能避免为每个元素建立引用。

```php
<?php
class RequestSample
{
    public int $retries = 0;
}

function main(): void
{
    $requests = [new RequestSample(), new RequestSample()];
    foreach ($requests as $request) {
        $request->retries++;
    }
    echo $requests[0]->retries, "\n"; // 1
}
```

如果要用新对象替换数组元素，请按键写回 `$requests[$key] = new RequestSample()`。按值遍历时，给 `$request` 重新赋值只会改变循环变量。修改数组中的标量或子数组时，也要按键写回或使用引用遍历。使用引用遍历后，记得用 `unset($request)` 解除最后一次绑定。

## 减少内存分配

- **复用对象。** 上面的 `LatencyStats` 在循环外创建，整批请求共用一个对象。若每条记录需要独立的对象身份，则应分别创建。赋值仍指向同一个对象。
- **按需复制。** 遍历 Map 时可直接使用 `foreach ($map as $key => $value)`。只有需要独立保存键或值时才调用 `keys()`、`values()`，它们会分配新 Vector。
- **注意共享存储。** Vector 的普通赋值共享内容，`copy()` 才创建独立容器。对大批次复用容器或缓冲区时，同时关注峰值内存和保留的容量。

## 编译选项优化

以 `-O2` 作为发布构建的对照组，每次只改一个[编译选项](options.md)，比较相同负载下的耗时和二进制大小。

| 选项或注解 | 何时尝试 | 需要检查 |
| --- | --- | --- |
| `-O2` | 常规发布构建 | 默认级别是 `-O0`，不要用调试构建估计生产性能 |
| `-O3` | 计算密集的循环 | 更积极的内联和向量化可能增大代码体积，需与 `-O2` 实测对比 |
| `--lto` | 热点调用跨越多个编译单元 | 链接时可进行跨文件优化，链接时间和内存开销可能增加 |
| `--march=native` | GCC 或 Clang，部署 CPU 与构建机兼容 | 可能使用旧 CPU 不支持的指令。分发给多种机器时选择共同支持的目标 |
| [`#[Hot]`](hot.md)、[`#[Cold]`](cold.md) | 根据分析结果标记高频函数或低频错误处理 | 工具链可忽略提示。两者不能同时用于同一函数或方法，也不保证内联 |
| `--profile` | 在 Linux 上使用 gperftools 定位 CPU 热点 | 需安装分析工具。最终计时使用关闭分析的发布构建 |

## 性能分析与基准测试

先用 [CPU 性能分析](profiling.md)定位耗时最高的函数，再用真实输入验证优化。CPU 采样很难反映等待数据库或网络的时间，排查这类问题还要记录请求总耗时和各次 I/O 的耗时。

1. **先验证结果。** 两个版本使用同一批输入，比较结果内容和顺序。覆盖空输入、恰好达到阈值和数值边界等情况。
2. **分开计时。** 用 `hrtime(true)` 记录时间差。先单测计算，再把解析、转换和输出计入总耗时。若转换成本超过节省的时间，优先保留简单的实现。
3. **重复测量。** 固定 CPU、工具链和编译选项。预热后交替运行两种实现，每批重复多次并使用返回值。报告单次耗时的中位数、输入规模和峰值内存。对短命令行程序还要单独测冷启动。

### 实例：分阶段执行与算法融合

以下数据来自编译器开发版的 `benchmark/container-fusion/workload.php`。两组都使用 TypePHP 和相同的回调。分阶段版本将每步结果保存到局部变量，融合版本直接串联调用。两组共用含 1,048,576 个 `uint16` 元素的 Vector，计时前逐项校验输出。

| 调用链 | 输出元素数 | 分阶段 | 融合 | 加速比 |
| --- | ---: | ---: | ---: | ---: |
| `filter → map` | 524,288 | 4.114 ms | 2.533 ms | 1.62× |
| `map → filter → map → filter → map` | 262,144 | 9.529 ms | 2.187 ms | 4.36× |

测试环境为 Windows x64、Intel Core i7-7700HQ、MSVC 14.52（`/O2`）和 PHP 8.5.13 ZTS。每次运行预热后测九轮，每批调用 12 次，取各批单次平均耗时的中位数。表中耗时取五次独立运行的中位数，不含输入构造和结果校验。加速比仅比较这两种写法，实际收益受硬件、筛选比例和回调开销影响。

在包含该基准的编译器源码目录中，配置好配套的 PHPX SDK 后可复现测试。Windows 下将输出和运行路径改为 `.\container-fusion.exe`。检查生成的 `workload.cc`，确认链式版本是否只调用一次 `stdTransformFused`。

```shell
php bin/tpc.php benchmark/container-fusion/workload.php --job 1 -O2 --output ./container-fusion
./container-fusion
```
