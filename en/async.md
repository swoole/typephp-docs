# Async primitives

Use `async` to start independent I/O operations and `await` when you need their results. Use `std::chan()` for a stream of messages, `std::latch()` to collect a batch of keyed results and `std::socket()` for coroutine network I/O. Use `std::router()` to serve HTTP requests.

## Runtime requirements

Async primitives require a `bin` executable with Embed SAPI. Using any primitive adds a `swoole` extension dependency automatically. Load Swoole 6.3.0 or later in the target PHP runtime. The compiler itself can run without it. Extension builds do not support these primitives.

If Swoole was built with `io_uring`, check that the deployment environment allows initialization. In containers that restrict it, use a Swoole build without `io_uring`.

The executable enables coroutine hooks, runs `main()` or `main($argc, $argv)` in a coroutine and calls `Swoole\Event::wait()` once outside it. Pending asynchronous I/O continues after the entry point returns. The application needs no manual event loop. Coroutines share a thread, so long computations and blocking calls without hooks delay other tasks.

## Start and await tasks

Save this example as `jobs.php`, then run `./tpc jobs.php` and `./jobs` as described in [Compilation](compile.md). Both tasks start before the wait. Each yields while sleeping.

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

The ordinary call `$n = delayed(3);` infers `int` from the return type. The result variable of an async call always uses dynamic `var` storage. It holds a Promise until awaited, even if the task has finished. The standalone `await` statement replaces each listed variable with its result in order. A copy of the Promise can be awaited independently. Awaiting the resulting integer again raises `TypeError`.

Follow `async` with a function, method or closure call. The receiver, dynamic method name and arguments are evaluated once in order before launch. Use return values or channels for results. Reference arguments cannot be used for write-back. Use `async process($data);` when no result is needed.

**An uncaught exception in a task terminates the entire process.** Handle recoverable errors inside the task. A `try/catch` around the launch or `await` cannot catch exceptions from inside the task.

## Channels with `std::chan($capacity)`

Capacity must be a positive integer. Writers wait when the channel is full, and readers wait when it is empty. Each operation accepts its own timeout.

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

- `push($data, $timeout)` returns `true` on success. `pull($timeout)` returns the original message, including `false` or `null`.
- Timeouts accept fractional seconds. Omit the timeout or use `-1` to wait indefinitely. Use `0` for an immediate attempt. A timeout raises `TypePhp\Async\TimeoutException`. Invalid capacity or timeout values raise `ValueError`.
- `close()` returns `true` on first close and `false` on subsequent calls. Queued messages remain readable. Writing after close or reading after the queue drains raises `RuntimeException`.

## Collect keyed results with `std::latch($count)`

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

Each `done($key, $value)` stores a result and decrements the count. Reaching zero wakes all waiters. Repeated calls to `wait()` return the associative array in submission order. A zero initial count returns an empty array immediately. A negative count raises `ValueError`.

PHP array key rules determine uniqueness. A duplicate key or submission after completion raises `LogicException` and leaves the count unchanged. Submit exactly once per task, including when handling a recoverable error. A missing submission can leave `wait()` blocked indefinitely.

## Coroutine sockets with `std::socket($domain, $type, $protocol = 0)`

This local TCP server waits up to five seconds for one connection and sends one byte to the client.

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

| Method | Result |
| --- | --- |
| `bind($address, $port = 0)`, `listen($backlog = 512)` | Success flag. Port zero requests an available port |
| `getsockname()` | Local address information or `false` |
| `accept($timeout = 0)` | Connected socket or `false` |
| `connect($host, $port = 0, $timeout = 0)` | Success flag |
| `recv($length = 65536, $timeout = 0)` | Received bytes, an empty string on orderly TCP shutdown or `false` on failure |
| `send($data, $timeout = 0)` | Number of bytes sent or `false` |
| `close()` | Success flag |

Socket timeouts also use seconds. Here `0` uses Swoole’s socket timeout settings. For longer messages, check for short writes and assemble received chunks according to the protocol.

## HTTP servers with `std::router($address, $options = [])`

Register routes before calling `start()`. This example listens on the local loopback interface. A `GET /api/user/42?id=7` request returns `user 42`.

```php
<?php
use Std\Http\Request;
use Std\Http\Response;

function main(): void
{
    $app = std::router('127.0.0.1:9501');
    $app->get('/path', function ($req, $resp) {
        $resp->end('hello world');
    });
    $app->group('/api', function ($api) {
        $api->get('/user/{id:\d+}', function (Request $req, Response $resp) {
            $resp->end('user ' . $req->param('id'));
        });
    });
    $app->start();
}
```

TypePHP bundles FastRoute and compiles it into the executable only when the program uses `std::router()`. No Composer installation of FastRoute is required.

### Requests and responses

Each matched request gets a fresh `Std\Http\Request` and `Std\Http\Response` pair. Middleware and the route handler share that pair. Callback parameter types are optional. In the example, `$req->param('id')` is `'42'` and `$req->query('id')` is `'7'`.

| Request method | Result |
|---|---|
| `method()`, `path()` | HTTP method and decoded path without the query string |
| `param($name, $default = null)` | Path parameter as a string or the default when absent |
| `query($name, $default = null)`, `post($name, $default = null)` | Query parameter or form field, including array values |
| `header($name, $default = null)`, `cookie($name, $default = null)` | Request header or cookie. Header names are case-insensitive |
| `file($name)` | Uploaded file metadata as an array, or `null` when absent |
| `body()`, `json()` | Raw body or lazily decoded and cached JSON value. JSON objects become associative arrays |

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

Register this route before calling `start()`. The `status()`, `header()` and `cookie()` methods return the current response on success and throw `RuntimeException` on failure. Use `write($data)` for streaming and `end($body = '')` to finish the response. After successful encoding, `json($data, $flags = 0)` sets `Content-Type: application/json` and ends the response. By default, JSON encoding and decoding errors throw `JsonException`.

Use `redirect($location, $code = 302)` for redirects and `sendFile($filename, $offset = 0, $length = 0)` to serve a file. Write and send methods return a boolean. Check `isWritable()` before writing to a potentially closed response. For driver-specific features, `$req->raw()` and `$resp->raw()` return the original Swoole objects.

### Listening and routing

- `:9501` listens on `0.0.0.0` at port 9501. Enclose IPv6 addresses in brackets, as in `[::1]:9501`. Set the port to `0` to let the OS choose a port and read it with `$app->port()` after startup.
- The router passes `$options` to `Swoole\Coroutine\Http\Server::set()`. It also passes `ssl` and `reuse_port` to the server constructor.
- Register a single method with `get`, `post`, `put`, `patch`, `delete`, `head` or `options`. Use `match(['GET', 'POST'], $path, $handler)` for multiple methods or `all($path, $handler)` for any method. `HEAD` falls back to `GET`.
- Paths use FastRoute syntax, including constraints like `/{id:\d+}` and optional suffixes like `/items[/{id}]`. Use `group()` to give routes a shared prefix.
- `use(function ($req, $resp, $next) { $next(); })` adds middleware to subsequent routes in registration order. Call `$next()` once to continue or finish the response directly. Middleware added inside a group stays in that group.
- `start()` builds the routing table once and runs the server in the current coroutine. Registration closes at startup. Call `$app->shutdown()` from another coroutine or a handler to stop the server.
- Unknown paths return 404. Unsupported methods return 405 with an `Allow` header. The router logs exceptions from handlers and middleware and returns 500 if the response is still writable.
