# 异步原语

当多个 I/O 操作互不依赖时，可以先用 `async` 启动它们，等到需要结果时再 `await`。需要逐条传递消息时用 `std::chan()`，需要按键收齐一批结果时用 `std::latch()`。`std::socket()` 提供协程网络 I/O。

## 运行条件

仅支持使用 Embed SAPI 的 `bin` 程序。使用任一异步原语，编译器就会自动声明 `swoole` 扩展依赖。运行目标程序的 PHP 环境需要加载 Swoole，编译器本身无需加载。扩展模式不支持异步原语。

如果 Swoole 启用了 `io_uring`，请确认部署环境允许初始化它。在限制该接口的容器环境中，可以使用未启用 `io_uring` 的 Swoole 构建。

程序自动启用协程 Hook，在入口协程内执行 `main()` 或 `main($argc, $argv)`，并在协程外调用一次 `Swoole\Event::wait()`。入口返回后，事件循环会继续处理尚未完成的异步 I/O。应用无需手动启动事件循环。协程在同一线程协作执行，长时间计算或未被 Hook 的阻塞调用会阻塞其他任务。

## 启动和等待任务

将以下代码保存为 `jobs.php`，按[单文件编译](compile.md)方式运行 `./tpc jobs.php` 和 `./jobs`。两个任务先后启动，各自在等待期间让出执行权。

```php
<?php
function delayed(int $n): int
{
    usleep(10000);
    return $n * 2;
}

function main(): void
{
    $a = async delayed(3);
    $b = async delayed(4);
    $copy = $a;
    await $a, $b;
    var_dump($a, $b, $copy->isCompleted()); // int(6), int(8), bool(true)
    await $copy;
    var_dump($copy); // int(6)
}
```

普通调用 `$n = delayed(3);` 由返回类型推断出 `int`。异步调用的接收变量始终为动态类型 `var`。即使任务已完成，变量在等待前仍持有 Promise。`await` 是独立语句，会将列出的变量依次替换为各自的结果。赋值复制的 Promise 可以单独等待。对已经替换为整数的变量再次等待会抛出 `TypeError`。

`async` 后接一次函数、方法或闭包调用。接收者、动态方法名和参数在启动前按顺序求值一次。请通过返回值或通道传递结果，不要依赖引用参数写回。无需结果时可直接写 `async process($data);`。

**任务内未捕获的异常会终止整个进程。** 在任务内部捕获可恢复的错误。包围启动语句或 `await` 的 `try/catch` 无法接收任务内部的异常。

## 通道 `std::chan($capacity)`

容量必须为正整数。通道满时写入者等待，通道空时读取者等待。可给两个操作分别设置超时。

```php
<?php
use TypePhp\Async\TimeoutException;

function main(): void
{
    $channel = std::chan(1);
    $channel->push(false, 1.0);
    var_dump($channel->pull()); // bool(false)
    try {
        $channel->pull(0.01);
    } catch (TimeoutException $e) {
        echo "timeout\n";
    } finally {
        $channel->close();
    }
}
```

- `push($data, $timeout)` 成功返回 `true`。`pull($timeout)` 返回消息原值，`false` 和 `null` 都是有效消息。
- 超时单位为秒，可用小数。省略或传 `-1` 表示一直等待，`0` 表示立即尝试。超时抛出 `TypePhp\Async\TimeoutException`，非法容量或超时值抛出 `ValueError`。
- `close()` 首次关闭返回 `true`，重复关闭返回 `false`。关闭后仍可读完队列，继续写入或读空后再读会抛出 `RuntimeException`。

## 按键收集结果 `std::latch($count)`

```php
<?php
function main(): void
{
    $items = ['a' => 'first', 'b' => 'second'];
    $latch = std::latch(count($items));
    foreach ($items as $key => $item) {
        async (function () use ($latch, $key, $item) {
            $latch->done($key, strlen($item));
        })();
    }
    $results = $latch->wait();
    var_dump($results['a'], $results['b']); // int(5), int(6)
}
```

每次 `done($key, $value)` 保存一个结果并将计数减一。归零后唤醒所有等待者。`wait()` 返回按投递顺序排列的关联数组，可以重复调用。初始计数为零时立即返回空数组，负数抛出 `ValueError`。

按 PHP 数组规则判断键是否重复。重复键或超额投递会抛出 `LogicException`，计数保持不变。每个任务应恰好投递一次，包括已捕获业务异常的路径，漏掉一次就可能使 `wait()` 一直等待。

## 协程套接字 `std::socket($domain, $type, $protocol = 0)`

下面的 TCP 服务在本机等待一个连接，最多等待 5 秒，连接成功后发送一个字节。

```php
<?php
function main(): void
{
    $server = std::socket(AF_INET, SOCK_STREAM);
    try {
        if (!$server->bind('127.0.0.1', 9501) || !$server->listen()) {
            return;
        }
        $client = $server->accept(5.0);
        if ($client !== false) {
            try {
                if ($client->send("A", 1.0) !== 1) {
                    echo "send failed\n";
                }
            } finally {
                $client->close();
            }
        }
    } finally {
        $server->close();
    }
}
```

| 方法 | 返回值 |
| --- | --- |
| `bind($address, $port = 0)`、`listen($backlog = 512)` | 是否成功。端口为 0 时由系统分配 |
| `getsockname()` | 本地地址信息或 `false` |
| `accept($timeout = 0)` | 已连接的套接字或 `false` |
| `connect($host, $port = 0, $timeout = 0)` | 是否连接成功 |
| `recv($length = 65536, $timeout = 0)` | 数据字符串，TCP 对端正常关闭时返回空串，失败返回 `false` |
| `send($data, $timeout = 0)` | 实际发送字节数或 `false` |
| `close()` | 是否关闭成功 |

套接字超时也使用秒，`0` 沿用 Swoole 的套接字超时设置。处理较长消息时需检查实际发送字节数，并按协议分段接收。
