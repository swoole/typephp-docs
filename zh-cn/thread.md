# 多线程

用 `std::thread()` 把一段计算交给工作线程。主线程可以继续工作，需要结果时再调用 `join()` 等待。每次调用都会创建一个线程，在独立的 PHP 请求中执行一次闭包。工作线程不会重新执行 `main()`，也不需要单独的 PHP 脚本。

`std::thread()` 是编译器识别的线程创建语法。入口必须直接写成 `fn` 或 `function`，可以加 `static`。编译器为它生成独立入口，参数和返回类型不能声明为 `uint8`、`float32` 等定宽类型。只有[容器算法的直接内联闭包](std-containers.md#编译期内联闭包)允许使用定宽回调签名。

如果任务主要在等待网络或文件读写，可以先看[异步原语](async.md)。如果有几段互相独立、计算量较大的任务，可以让它们在不同的 CPU 核心上并行执行。

## 运行环境

- 使用 [TPC](compile.md) 编译为采用 Embed SAPI 的 `bin` 可执行文件。`ext` 和 `lib` 模式不支持 `std::thread()`。
- 目标 PHP SDK 和 PHPX 都要启用线程安全模式（ZTS）。使用 [PHP Builder](php-builder.md) 时，请使用 ZTS 版编译器并选择 `zts: on`。编译器会自动启用并检查 Swoole 线程支持。
- 运行程序的环境必须加载启用了 `--enable-swoole-thread` 的 **Swoole 6.3.x，最低 6.3.2**。检查目标程序使用的 PHP 配置。运行 TPC 的 PHP 可以不加载 Swoole。

## 1. 创建线程并取回结果

将下面的代码保存为 `workers.php`。第一个参数是工作线程要执行的箭头函数，后面的 `6` 和 `7` 分别传给 `$a` 和 `$b`。

```php
<?php
function main(): void
{
    $thread = std::thread(static fn(int $a, int $b) => $a * $b, 6, 7);

    if (!$thread->join()) {
        throw new RuntimeException('Could not join the worker');
    }
    $status = $thread->getExitStatus();
    if ($status !== 0) {
        throw new RuntimeException("Worker exited with status $status");
    }
    echo $thread->getResult(), "\n"; // 42
}
```

```bash
./tpc workers.php --job 1 --run
```

后面的完整示例都可以替换 `workers.php` 的内容，用同一条命令运行。`--job 1` 控制编译时的任务数，程序运行时创建多少个工作线程由代码决定。

`std::thread()` 返回一个 `Std\Thread` 对象。按以下顺序读取任务结果。

| 步骤 | 方法 | 含义 |
|---|---|---|
| 1 | `join()` | 等待线程结束并回收它。成功返回 `true`，即使任务本身失败也可能返回 `true`。同一线程只能成功回收一次。 |
| 2 | `getExitStatus()` | 查看退出状态。正常返回时为 `0`，未捕获的异常会使状态非零。 |
| 3 | `getResult()` | 读取闭包的返回值。上例得到整数 `42`。 |

`isAlive()` 判断线程是否仍在运行。`joinable()` 判断线程是否仍可回收。已经结束的线程也可能还需要 `join()`。

## 2. 传递参数和捕获变量

闭包既能接收位置参数，也能捕获外部变量。下面用 `use ($base)` 保存创建线程时的值。主线程随后把自己的 `$base` 改成 `20`。

```php
<?php
function main(): void
{
    $base = 10;
    $thread = std::thread(
        static function (int $step) use ($base): int {
            return $base + $step;
        },
        5
    );
    $base = 20;

    if (!$thread->join() || $thread->getExitStatus() !== 0) {
        throw new RuntimeException('Worker failed');
    }
    echo $thread->getResult(), "\n"; // 15
    echo $base, "\n";                // 20
}
```

工作线程用自己的 `10` 加上参数 `5`。无论两个线程谁先执行完，结果都是 `15` 和 `20`。普通对象和数组也会复制。工作线程对副本的修改不会写回主线程。

- 第一个参数必须直接写 `function` 或 `fn`，都可以加 `static`。要复用已有函数 `work()`，可将入口写成 `static fn(int $n) => work($n)`。不能把闭包变量、函数名字符串或数组回调直接当作入口。
- 后续参数按位置传入。支持默认值、可变参数和 `...$args` 展开。展开的 PHP 数组必须使用整数键，不支持命名参数。
- 箭头函数自动按值捕获，普通闭包用 `use ($x)`。禁止 `use (&$x)`、引用形参、引用返回值和 `yield`。即使 `$x` 是共享队列，也要按值捕获。
- 在实例方法中，非静态入口使用 `$this` 时会复制可序列化的当前对象。`static` 入口不能使用外层 `$this`。

## 3. 并行计算并汇总

让两个线程分别计算 `3²` 和 `4²`，最后由主线程求和。**先启动全部任务，再逐个等待。** 如果每启动一个线程就立即 `join()`，下一个任务只能等上一个结束后再开始。

```php
<?php
function main(): void
{
    $threads = [];
    $failed = false;
    try {
        foreach ([3, 4] as $n) {
            $threads[] = std::thread(static fn(int $x) => $x * $x, $n);
        }
    } finally {
        foreach ($threads as $thread) {
            if (!$thread->join() || $thread->getExitStatus() !== 0) {
                $failed = true;
            }
        }
    }

    if ($failed) {
        throw new RuntimeException('A worker failed');
    }
    $sum = 0;
    foreach ($threads as $thread) {
        $sum += $thread->getResult();
    }
    echo $sum, "\n"; // 25
}
```

把等待放在 `finally` 中，即使创建第二个线程时抛出异常，也能回收第一个线程。先等所有已启动的线程结束，再处理失败或读取结果。

创建线程、初始化 PHP 请求和传输数据都有成本。处理大量数据时，先分批，再限制同时运行的线程数。这个例子用两个简单的计算展示顺序，实际使用时可以把一批数据交给一个线程。

## 4. 通过队列发消息，用原子变量计数

`getResult()` 适合取回最终结果。如果需要在任务结束前收到消息，可以用 `Std\Thread\Queue`。如果多个线程都要更新一个计数器，可以用 `Std\Thread\Atomic`。

下面把队列作为位置参数传入，把计数器按值捕获。两种写法都让工作线程访问同一份底层资源。

```php
<?php
use Std\Thread\Atomic;
use Std\Thread\Queue;

function main(): void
{
    $queue = new Queue();
    $done = new Atomic(0);
    $thread = std::thread(
        static function (Queue $out) use ($done): void {
            $out->push('ready', Queue::NOTIFY_ONE);
            $done->add();
        },
        $queue
    );

    try {
        $message = $queue->pop(2.0);
        echo $message ?? 'timeout', "\n";
    } finally {
        if (!$thread->join() || $thread->getExitStatus() !== 0) {
            throw new RuntimeException('Worker failed');
        }
    }
    echo $done->get(), "\n"; // 1
}
```

通常先输出 `ready`，再输出 `1`。如果两秒内没收到消息，第一行是 `timeout`。超时只结束这次 `pop()` 等待，工作线程仍会继续运行，主线程仍需 `join()`。

- `push()` 默认不唤醒等待者。使用 `Queue::NOTIFY_ONE` 唤醒一个等待者，或用 `Queue::NOTIFY_ALL` 唤醒所有等待者。
- `pop(0)` 立即返回，正数指定最多等待的秒数，负数表示一直等。空队列和消息 `null` 可能得到相同结果，示例约定只发送字符串。
- 共享计数直接用 `add()`。两个线程分别读出旧值、加一再写回时，可能覆盖对方的更新。

### 选择共享资源

`Std\Thread` 及下列类型是对应 `Swoole\Thread` 类型的别名。表中的类型都位于 `Std\Thread` 命名空间下。

| 需求 | 类型 | 常用操作 |
|---|---|---|
| 发送消息 | `Queue` | `push()`、`pop()` |
| 更新计数 | `Atomic`、`Atomic\Long` | `add()`、`sub()`、`get()` |
| 按键统计 | `Map` | `$map->incr('hits')` |
| 追加记录 | `ArrayList` | `$list[] = $id` |
| 保护多个步骤 | `Lock` | `lock()` 成功后在 `finally` 中 `unlock()` |
| 等所有参与者到达 | `Barrier` | `new Barrier(2)`，双方都要调用 `wait()` |

锁和屏障会阻塞当前线程。持锁时不要等待另一个需要同一把锁的线程。屏障没有超时，如果有参与者启动失败或提前退出，其余线程可能一直等待。需要超时处理时可使用队列。

## 5. 哪些数据可以跨线程

| 数据 | 作为参数或按值捕获 | 作为线程返回值 |
|---|---|---|
| `null`、布尔、数字、字符串 | 复制值 | 可以 |
| 普通 PHP 数组、可序列化的 PHP 对象 | 在工作线程中恢复独立副本 | 可以，接收方需要能加载对应的类 |
| `Queue`、`Atomic` 等共享资源 | 直接作为单独参数或捕获变量，底层资源共享 | 不可以，返回普通数据 |
| 线程对象、额外的闭包、生成器、文件句柄、套接字 | 不可以 | 不可以 |
| [原生对象](native-class.md)及含原生对象的 Std 容器 | 不可以 | 不可以 |

请像第 4 节那样单独传入共享队列。把队列放进普通数组再传入会失败。要跨线程处理原生对象，可以先提取需要的标量或普通数组，在工作线程中重新构造对象。

工作线程有自己的全局变量和静态变量。普通对象作为参数传入时，发送方执行序列化，工作线程在进入闭包前恢复对象。因此在闭包里才加载该对象的类定义可能已经太晚。返回对象时方向相反。每次调用 `getResult()` 都可能重新执行反序列化，建议读取一次并保存结果。

## 6. 排查线程问题

| 现象 | 检查方法 |
|---|---|
| 还没进入 `main()` 就报错 | 检查目标环境的 ZTS、Swoole 版本、线程支持及扩展加载配置。即使调用线程的函数没有执行，编译进项目的线程入口也需要 Swoole。 |
| 编译器提示 `literal closure` | 把 `fn` 或 `function` 直接写在 `std::thread()` 的第一个参数位置。 |
| 创建线程时抛出异常 | 在调用方检查参数、捕获值及对象的 `__serialize()`。如果已经启动了其他线程，先回收它们。 |
| `join()` 成功但退出状态非零 | 检查工作线程日志、参数恢复、未捕获的异常和返回值能否序列化。`exit(17)` 会让退出状态变成 `17`。 |
| `join()` 返回 `false` | 检查该线程是否已被回收或分离。把线程对象赋给另一个变量仍指向同一线程。 |
| 消息迟迟收不到 | 检查 `push()` 的通知参数，给 `pop()` 设置正数超时，确认工作线程没有提前退出。 |
