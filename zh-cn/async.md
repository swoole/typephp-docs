# 异步原语

异步原语是 TypePHP 在语言层面提供的并发功能。用 `async` 启动任务，用 `await` 等待结果。只用这两个关键词，就能让多个任务在等待网络或文件读写时交替执行。

计算量较大的独立任务可以用 [`std::thread()`](thread.md) 在多个 CPU 核心上并行执行。`join()` 会阻塞当前线程，异步任务之间等待结果请使用 `await`。

## 关键词与函数

| 代码原型 | 简介 |
| --- | --- |
| `$result = async delayed(120);`<br>`$result = async { ... };` | 启动异步任务，稍后可以用 `await` 取回结果。 |
| `await $result;` | 等待一个或多个任务完成，结果写回各自的变量。 |
| `std::chan(int $capacity): Std\Channel` | 创建通道，任务之间用 `push()` 发送消息，用 `pull()` 接收消息。 |
| `std::latch(int $count): Std\Latch` | 等待指定数量的结果。任务用 `done()` 提交，调用方用 `wait()` 收齐。 |
| `std::socket(int $domain, int $type, int $protocol = 0): Std\Socket` | 创建异步套接字，用于建立连接和收发数据。 |
| `std::router(array $options = []): Std\Router` | 创建路由器。注册路由后，用 `listen()` 监听端口。 |

## 先跑一个小程序

准备好 [TypePHP 编译器](compile.md)，使用默认的 Embed SAPI 编译成 `bin` 可执行文件。运行这个文件的 PHP 环境需要加载 Swoole 6.3.0 或更高版本。

把下面的代码保存为 `jobs.php`。为了让你在本机直接试，我们用 `usleep()` 模拟两次网络等待。

```php
<?php
function delayed(int $ms): int
{
    usleep($ms * 1000);
    return $ms;
}

function main(): void
{
    $a = async delayed(120);
    $b = async delayed(80);
    await $a, $b;
    echo $a + $b, " ms\n";
}
```

```bash
./tpc jobs.php -O2 --run
```

程序输出 `200 ms`。这是两个函数返回值的和。两次等待可以重叠，理想情况下等约 120 毫秒就能拿到两个结果，实际用时还包括启动和调度开销。

1. `$a = async delayed(120);` 启动第一个任务。它等候时，主程序继续执行。
2. `$b = async delayed(80);` 启动第二个任务。此时两个任务都已启动。
3. `await $a, $b;` 等到两个任务都完成。接下来就能用 `$a` 和 `$b` 做加法。

如果把 `await $a;` 移到启动第二个任务之前，第二个任务要等第一个结束才会启动。可以试着改一下，观察区别。

## 异步执行一段代码

如果一个任务需要执行多条语句，可以直接写在 `async { ... }` 里。把上例的 `main()` 换成下面的代码试试。

```php
function main(): void
{
    $n = 10;
    $result = async {
        usleep(1000);
        $n++;
        return $n;
    };

    $n = 20;
    await $result;
    var_dump($result, $n);  // int(11), int(20)
}
```

代码块有自己的函数作用域。它在启动时自动复制用到的外部变量，所以块里拿到的 `$n` 是 `10`。块内的 `$n++` 只改变它自己的副本。外面把 `$n` 改成 `20`，也不会影响已经启动的任务。

- `return` 只结束当前任务。`await` 取回它返回的值。省略 `return` 或只写 `return;` 时，结果是 `null`。
- 只想启动任务时，可以单独写 `async { logEvent(); }`。把任务赋给变量时，右花括号后要写分号。
- 捕获 Vector 等标准容器时，任务得到一份副本。大容器的复制有开销。如果任务只需要几个元素，可以先把它们取出来。
- 捕获对象时复制的是对象句柄。任务和调用方可以对同一个通道调用 `push()` 和 `pull()`，也能看到彼此对同一个对象属性的修改。

## 什么时候能用返回值

普通调用 `$n = delayed(120);` 直接得到整数。加上 `async` 后，变量先保存一个代表任务的 `Std\Promise` 对象。执行 `await $n;` 后，同一个变量才保存结果。编译器把这个变量的类型记为 `var`。

`await` 要单独写一行。拿到结果后就可以直接使用，不能再对这个整数执行 `await`。只想启动任务时，直接写 `async process($data);` 即可。

可以复用变量名。启动第二个任务前，如果还要取第一个任务的结果，先保存它的 Promise。覆盖变量不会取消已经启动的任务。

```php
$p = async delayed(120);
$data['task'] = $p;
$p = async delayed(80);
await $p;                  // 80
$first = $data['task'];
await $first;              // 120
```

接收任务和等待结果都要用简单变量。要把 Promise 存在对象属性或数组里，先用变量接收，再复制进去。取回时也先读到变量里。上例中，`await $first;` 只改变 `$first`，数组里仍然是 Promise。

编译器会拒绝等待静态类型为 `int`、`float` 或 `stream` 等类型的变量。只要变量是 `var` 或 `mixed`，就可以写 `await`，即使它来自普通函数调用。运行时会在每次等待前检查变量的值。如果它不是 Promise，例如第一次等待后得到的是整数，再次等待就会抛出 `TypeError`。

把 Promise 按值传给另一个函数后，函数里的 `await` 只替换它自己的参数。调用方仍可以等待原来的变量，任务只执行一次。

**任务中未捕获的异常会终止整个进程。** 如果一次请求失败后还想继续处理其他结果，请在任务内部捕获异常。包在启动语句或 `await` 外面的 `try/catch` 接不到这个异常。

## 限制等待时间和取消任务

如果想保留 Promise，可以用 `$task->wait()` 直接取得任务结果。你可以多次调用它，任务只执行一次。传入秒数可以限制本次等待的时长。

下面的程序最多等 0.1 秒。如果任务还没完成，就请求取消。任务自己处理取消异常，返回 `canceled`。

```php
function main(): void
{
    $task = async {
        try {
            sleep(5);
            return 'done';
        } catch (Std\CanceledException $e) {
            return 'canceled';
        }
    };

    try {
        $result = $task->wait(0.1);
    } catch (Std\TimeoutException $e) {
        $task->cancel();
        $result = $task->wait();
    }
    echo $result, "\n";
}
```

- **等待超时**会在调用 `wait()` 的地方抛出 `Std\TimeoutException`。任务继续运行，其他等待者不受影响。省略参数或传 `-1` 会一直等，传 `0` 则立即检查。
- **取消任务**会中断可取消的 I/O 等待，在任务内部抛出 `Std\CanceledException`。必须在任务里捕获这个异常，否则整个进程退出。需要释放资源时可以用 `finally`。
- `cancel()` 首次成功发出请求返回 `true`，重复取消或任务已经结束时返回 `false`。任务可能还在清理资源，用 `wait()` 或 `await` 等它结束并取得结果。取消无法抢占正在执行的计算。

Promise、Channel、Latch、Socket 和 Router 都可以用赋值共享同一个对象，不能克隆、序列化或反序列化。

## 在任务间发送消息

如果一个任务会陆续产生多条消息，可以创建一个通道。把它想成一个有容量限制的队列。`push()` 放入一条消息，`pull()` 取出一条。

```php
<?php
function main(): void
{
    $channel = std::chan(1);
    async (function () use ($channel) {
        $channel->push('ready');
    })();

    echo $channel->pull(), "\n";
    $channel->close();
}
```

你会看到 `ready`。通道能暂存一条消息。队列满了，发送方要等。队列空了，接收方要等。容量必须是正整数。

### 限制等待时间

不想一直等，可以指定秒数。比如 `$channel->pull(0.5)` 最多等半秒，超时会抛出 `Std\TimeoutException`。`push()` 的第二个参数也可以设置超时。传 `0` 表示立即尝试。

`false` 和 `null` 都可以作为消息发送。调用 `close()` 后还能取出队列里剩下的消息。向已关闭的通道写入，或读完后再取消息，都会抛出 `RuntimeException`。

## 一次收齐多个结果

如果你只关心一批任务的最终结果，可以用 `std::latch()`。创建时告诉它要等几个结果。每个任务完成后，用 `done()` 提交一个名字和一个值。

```php
<?php
function main(): void
{
    $jobs = ['a' => 'first', 'b' => 'second'];
    $latch = std::latch(count($jobs));
    foreach ($jobs as $key => $job) {
        async (function () use ($latch, $key, $job) {
            $latch->done($key, strlen($job));
        })();
    }
    $sizes = $latch->wait();
    echo $sizes['a'], ' + ', $sizes['b'], "\n";
}
```

输出是 `5 + 6`。`wait()` 收齐两个结果后返回关联数组。即使第二个任务先结束，用 `$sizes['a']` 也能找到第一个任务的结果。

`$latch->wait(0.5)` 最多等半秒。超时会抛出 `Std\TimeoutException`，已提交的结果会保留，稍后可以再次等待。

每个任务都要提交一次结果，包括已经捕获业务异常的情况。少一次，等待就可能一直持续。

- 结果按提交顺序排列。可以重复调用 `wait()`。初始计数为零时立即返回空数组，负数会抛出 `ValueError`。
- 键按 PHP 数组的规则判断是否重复。重复提交同一个键或超过总数会抛出 `LogicException`，计数保持不变。

## 启动一个 HTTP 服务

下面的程序在本机监听 9501 端口。先用 `get()` 注册路由，再用 `listen()` 启动服务。将代码保存为 `server.php`。

```php
<?php
use Std\Http\Request;
use Std\Http\Response;

function main(): void
{
    $app = std::router();
    $app->get('/user/{id:\d+}',
        function (Request $req, Response $resp) {
            $resp->json(['id' => $req->param('id')]);
        }
    );
    $app->listen('127.0.0.1:9501');
}
```

在一个终端运行 `./tpc server.php -O2 --run`。打开另一个终端发送请求。

```bash
curl 'http://127.0.0.1:9501/user/42?id=7'
```

```json
{"id":"42"}
```

路径中的 `42` 和问号后的 `7` 来自不同位置。`$req->param('id')` 读取路径参数，`$req->query('id')` 读取查询参数。把 `42` 换成 `abc` 试试，路由只接受数字，服务会返回 404。

每个请求都有自己的请求对象和响应对象。它们在中间件和处理函数之间共享。可以像示例一样写出 `Std\Http\Request` 和 `Std\Http\Response`，也可以省略回调参数类型。

### 接收和返回 JSON

在 `$app->listen(...)` 之前加入以下路由。重启服务后，向 `/items` 发送 JSON。格式正确时服务返回 201 和收到的数据，格式错误时返回 400。

```php
$app->post('/items', function (Request $req, Response $resp) {
    try {
        $data = $req->json();
    } catch (\JsonException $e) {
        $resp->status(400)->end('Invalid JSON');
        return;
    }
    $resp->status(201)->header('X-Result', 'created')->json($data);
});
```

```bash
curl -i -H 'Content-Type: application/json' -d '{"name":"Ada"}' http://127.0.0.1:9501/items
```

### 读取请求

| Request 方法 | 返回值 |
|---|---|
| `method()`、`path()` | HTTP 方法、已解码且不含查询字符串的路径 |
| `param($name, $default = null)` | 路径参数字符串，缺失时返回默认值 |
| `query($name, $default = null)`、`post($name, $default = null)` | 查询参数、表单字段，支持数组值 |
| `header($name, $default = null)`、`cookie($name, $default = null)` | 请求头或 Cookie，头名称不区分大小写 |
| `file($name)` | 上传文件信息数组，缺失时返回 `null` |
| `body()`、`json()` | 原始正文、按需解码并缓存的 JSON 值。JSON 对象解码为关联数组 |

### 发送响应

- `status()`、`header()`、`cookie()` 可以连用。失败时抛出 `RuntimeException`。
- `write($data)` 分段写入，`end($body = '')` 结束响应。`json($data, $flags = 0)` 自动设置 JSON 内容类型并结束响应。默认情况下 JSON 编解码失败会抛出 `JsonException`。
- `redirect($location, $code = 302)` 重定向，`sendFile($filename, $offset = 0, $length = 0)` 发送文件。写入和发送方法返回是否成功。`isWritable()` 检查响应能否继续写入。
- 需要 Swoole 专有功能时，用 `$req->raw()` 和 `$resp->raw()` 取得原始对象。

### 管理更多路由

- 同一组接口都以 `/api` 开头时，用 `group()` 把前缀写一次。
- 用 `get()`、`post()`、`put()`、`patch()`、`delete()`、`head()` 或 `options()` 指定请求方法。多个方法用 `match(['GET', 'POST'], $path, $handler)`，任意方法用 `all($path, $handler)`。
- 在注册路由前用 `use()` 添加中间件。中间件接收请求、响应和 `$next`。调用一次 `$next()` 继续处理，或者直接结束响应。
- 路径不存在时返回 404，方法不匹配时返回 405。处理函数抛出异常时，路由器会记录错误。如果还能写响应，就返回 500。

### 选择监听地址

创建路由器时不用指定端口。注册好路由后，调用 `listen()` 才会启动 HTTP 服务。

- 只允许本机访问时，用 `$app->listen('127.0.0.1:9501')`。IPv6 可以写成 `$app->listen('[::1]:9501')`。
- `$app->listen(9501)` 和 `$app->listen(':9501')` 都会监听所有 IPv4 网卡。
- 端口填 `0` 时由系统分配。监听前 `$app->port()` 返回 `0`，成功监听后返回实际端口。

`listen()` 在当前协程中运行，直到服务停止。可以在请求处理函数或其他任务中调用 `$app->shutdown()`。同一个路由器只能成功监听一次。

### 路由和服务配置

通常使用默认值即可。需要调整配置时，路由规则和网络服务分别设置。

- `std::router(['chunk_size' => 10])` 控制 FastRoute 每组正则合并的动态路由目标条数。它必须是正整数，默认值为 10，不影响静态路径。
- `$app->listen('127.0.0.1:9501', ['reuse_port' => true])` 的第二个参数用于配置网络服务。它会传给 `Swoole\Coroutine\Http\Server::set()`，其中 `ssl` 和 `reuse_port` 也用于构造服务器。

FastRoute 已内置，项目无需通过 Composer 安装它。重复的路由或无效的路径表达式会在监听前抛出 `Std\BadRouteException`。

## 收发 TCP 数据

需要自己定义消息格式时，可以用 `std::socket($domain, $type, $protocol = 0)`。先停止上面的 HTTP 服务，释放 9501 端口。这个例子最多等待 5 秒，只接收一个连接，发送一个字节后关闭连接。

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

## 常见问题

**需要手动启动事件循环吗？** 不需要。程序会自动运行 `main()`，并在它返回后继续处理未完成的异步任务。

**为什么计算密集的任务没有变快？** 这些任务在同一线程中轮流执行。网络请求等需要等待的操作最适合使用异步。长时间运行的计算会让其他任务也跟着等。

**程序启动不了怎么办？** 确认运行环境使用 Embed SAPI，并加载了 Swoole 6.3.0 或更高版本。编译器会自动声明依赖，但使用主机 PHP 时仍需自行启用扩展。若容器限制 `io_uring`，可改用未启用该功能的 Swoole 构建。

## 深入了解任务的执行过程

### 启动任务时发生了什么

`async` 可以放在函数、方法或闭包调用前。以 `$result = async $client->fetch(nextId());` 为例，程序先取得 `$client`，再调用一次 `nextId()`，然后把这次调用交给新协程。即使任务还没完成，参数也已经算好了。需要把数据传回来时，优先使用返回值或通道。

运行时先启用 Swoole 协程 Hook，让支持的阻塞操作在等待时让出执行权。`main()` 自己就在协程中运行。入口返回后，程序会在协程外调用一次 `Swoole\Event::wait()`，继续处理未完成的 I/O。

在 macOS 上，TypePHP 在创建第一个协程前启用 `kqueue`。多个协程可以在同一进程里各自监听端口。不要用这个事件循环跨进程监听同一个 Unix 域套接字。

### 两个变量等待同一个任务

把第一个示例的 `main()` 换成下面的代码，保留原来的 `delayed()`。

```php
function main(): void
{
    $a = async delayed(120);
    $b = $a;
    await $a;
    var_dump($a, $b->isCompleted());
    await $b;
    var_dump($b);
}
```

这里只启动了一次任务。第一次等待后，`$a` 已经是整数 `120`，`$b` 仍指向已经完成的 Promise，所以 `isCompleted()` 返回 `true`。第二次等待直接读出同一个结果。

如果多个协程都在等待，任务会先保存结果，再唤醒所有等待者。每条 `await` 只替换自己列出的变量。`await $a, $b;` 会按顺序取回结果，两个任务的实际完成顺序可以不同。

### 超时与关闭

通道的超时参数以秒为单位。省略或传 `-1` 表示一直等待。除 `-1` 外的负数和非有限数会抛出 `ValueError`。第一次关闭成功返回 `true`，再次关闭返回 `false`。套接字的超时规则不同，`0` 表示使用驱动的默认设置。

### 请求之间如何隔离

调用 `listen()` 时，路由器先检查路径规则，再生成一份供所有请求共用的路由表。启动后不能添加路由。每次命中路由时会新建一对请求和响应对象，路径参数只保存在这次请求中。中间件即使在调用 `$next()` 之前等待了另一个任务，也会继续处理原来的请求。
