# Async primitives

TypePHP has built-in support for asynchronous work. Use `async` to start tasks and `await` to wait for their results. These two keywords let one task run while another waits for network or file I/O.

For independent CPU-intensive tasks, use [`std::thread()`](thread.md) to run work on multiple cores. Calling `join()` blocks the current thread. Use `await` to wait for asynchronous tasks.

## Keywords and functions

| Code prototype | Description |
| --- | --- |
| `$result = async delayed(120);`<br>`$result = async { ... };` | Start a task and collect its result later with `await`. |
| `await $result;` | Wait for one or more tasks and put each result back into its variable. |
| `std::chan(int $capacity): Std\Channel` | Create a channel. Send messages with `push()` and receive them with `pull()`. |
| `std::latch(int $count): Std\Latch` | Collect a set number of results. Tasks submit with `done()` and the caller collects them with `wait()`. |
| `std::socket(int $domain, int $type, int $protocol = 0): Std\Socket` | Create an asynchronous socket to connect and exchange data. |
| `std::router(array $options = []): Std\Router` | Create a router. Register routes, then call `listen()` to bind a port. |

## Run your first example

Use the [TypePHP compiler](compile.md) to build a `bin` executable with the default Embed SAPI. The target PHP runtime needs Swoole 6.3.0 or later.

Save this as `jobs.php`. It uses `usleep()` to simulate two network waits so you can try it locally.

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

The program prints `200 ms`, the sum of two return values. The waits overlap, so the ideal wait is about 120 milliseconds. Startup and scheduling also take time.

1. `$a = async delayed(120);` starts the first task. When it waits, the main program continues.
2. `$b = async delayed(80);` starts the second task. Both are now underway.
3. `await $a, $b;` waits for both results. You can now add `$a` and `$b`.

Try moving `await $a;` before the second call. Now the second task starts only after the first finishes.

## Run a block of code

To run several statements as one task, put them inside `async { ... }`. Try replacing `main()` in the first example with this function.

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

The block has its own function scope. It captures the values it uses when the task starts, so its copy of `$n` starts at `10`. Incrementing that copy gives `11`. The caller can change its own `$n` to `20` without changing the task’s copy.

- `return` exits only the task. Use `await` to retrieve its result. If the block ends without a return value or uses `return;`, the result is `null`.
- To launch a task without waiting, write `async { logEvent(); }`. When assigning a block to a variable, add a semicolon after the closing brace.
- The task gets its own copy of a standard container such as a Vector. If you only need a few elements from a large container, read them into variables before starting the task to avoid copying the entire container.
- Capturing an object copies its handle. The task and caller can use the same channel and see changes to the same object’s properties.

## When the result is ready

An ordinary call like `$n = delayed(120);` produces an integer. With `async`, the variable initially holds a `Std\Promise` object representing the task. After `await $n;` the same variable holds the result. The compiler gives that variable type `var`.

Write `await` on its own line. Once you have the integer result, you can use it directly. You cannot await that integer again. If you only want to launch a task, write `async process($data);`.

You can reuse the same variable. If you still need the first result, save its Promise before starting the second task. Overwriting a variable does not cancel a running task.

```php
$p = async delayed(120);
$data['task'] = $p;
$p = async delayed(80);
await $p;                  // 80
$first = $data['task'];
await $first;              // 120
```

Use a simple variable to receive a task and to wait for it. You can copy its Promise into an object property or an array. Read it back into a variable before waiting. In this example, `await $first;` changes only `$first`. The array still holds the Promise.

The compiler rejects waits on variables with fixed types such as `int`, `float` or `stream`. A `var` or `mixed` variable can hold a Promise even when it comes from an ordinary function call. Each wait checks the current value at runtime. If the first wait returned an integer, for example, waiting on that integer throws a `TypeError`.

When you pass a Promise to a function by value, `await` inside the function replaces only its local parameter. The caller can still wait on the original variable. The task runs only once.

**An uncaught task exception terminates the entire process.** To keep working after one request fails, catch the exception inside that task. A `try/catch` around the launch or the wait cannot catch it.

## Limit a wait and cancel a task

Use `$task->wait()` to get the result and keep the Promise. You can read the result again without starting another task. Pass a timeout in seconds to limit one wait.

This example waits up to 0.1 seconds before requesting cancellation. The task catches the exception and returns `canceled`.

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

- **A timeout** throws `Std\TimeoutException` at the call to `wait()`. The task keeps running and other callers can still wait. Omit the argument or pass `-1` to wait indefinitely. Pass `0` to check immediately.
- **Cancellation** interrupts cancellable I/O and throws `Std\CanceledException` inside the task. Catch it there or the entire process exits. Use `finally` to release resources.
- `cancel()` returns `true` when it sends the request and `false` for repeated requests or completed tasks. Cleanup can still be in progress. Use `wait()` or `await` to get the result when the task finishes. Cancellation cannot preempt CPU-bound work.

Assignment shares a Promise, Channel, Latch, Socket or Router. These objects cannot be cloned, serialized or unserialized.

## Send messages between tasks

Use a channel when one task produces messages over time. Think of it as a queue with a capacity limit. Use `push()` to add a message and `pull()` to take one out.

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

This prints `ready`. The channel can buffer one message. Senders wait when it is full and receivers wait when it is empty. Capacity must be a positive integer.

### Set a time limit

To limit the wait, pass a timeout in seconds. For example, `$channel->pull(0.5)` waits up to half a second and throws `Std\TimeoutException` on timeout. The second argument to `push()` also accepts a timeout. Pass `0` to try immediately.

You can send `false` and `null` as messages. After `close()`, you can still drain queued messages. Writing to a closed channel or reading after it drains throws `RuntimeException`.

## Wait for a batch of results

Use `std::latch()` when you need the final results of a group of tasks. Set the number of results to expect, then have each task submit a key and value with `done()`.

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

The output is `5 + 6`. Once both tasks report back, `wait()` returns an associative array. Even if the second task finishes first, `$sizes['a']` gives you the first task’s result.

`$latch->wait(0.5)` waits up to half a second. A timeout throws `Std\TimeoutException` and preserves the results collected so far. You can wait again later.

Submit exactly one result per task, including when you catch a business error. One missing result can leave the caller waiting indefinitely.

- Results keep submission order. You can call `wait()` again. A count of zero returns an empty array immediately. A negative count throws `ValueError`.
- PHP array rules determine key equality. A duplicate key or an extra result throws `LogicException` without changing the count.

## Start an HTTP server

This example listens on port 9501 on your computer. Register a route with `get()` before starting the server with `listen()`. Save the example as `server.php`.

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

Run `./tpc server.php -O2 --run` in one terminal. Open another terminal to make a request.

```bash
curl 'http://127.0.0.1:9501/user/42?id=7'
```

```json
{"id":"42"}
```

The `42` in the path and the `7` after the question mark come from different places. Use `$req->param('id')` for the path and `$req->query('id')` for the query string. Try replacing `42` with `abc`. The route accepts digits only, so the server returns 404.

Every request gets its own pair of objects shared by middleware and the handler. The example declares `Std\Http\Request` and `Std\Http\Response` explicitly. You can also omit these callback parameter types.

### Accept and return JSON

Add this route before `$app->listen(...)`. Restart the server and post JSON to `/items`. Valid input returns 201 and the submitted data. Invalid input returns 400.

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

### Read the request

| Request method | Result |
|---|---|
| `method()`, `path()` | HTTP method and decoded path without the query string |
| `param($name, $default = null)` | Path parameter as a string or the default when absent |
| `query($name, $default = null)`, `post($name, $default = null)` | Query parameter or form field, including array values |
| `header($name, $default = null)`, `cookie($name, $default = null)` | Request header or cookie. Header names are case-insensitive |
| `file($name)` | Uploaded file metadata as an array, or `null` when absent |
| `body()`, `json()` | Raw body or lazily decoded and cached JSON value. JSON objects become associative arrays |

### Send a response

- Chain `status()`, `header()` and `cookie()`. A failure throws `RuntimeException`.
- Stream chunks with `write($data)` and finish with `end($body = '')`. The `json($data, $flags = 0)` method sets the JSON content type and ends the response. By default, encoding or decoding errors throw `JsonException`.
- Use `redirect($location, $code = 302)` for a redirect or `sendFile($filename, $offset = 0, $length = 0)` for a file. Write and send methods return a success flag. Check `isWritable()` before writing to a potentially closed response.
- Use `$req->raw()` and `$resp->raw()` for access to the original Swoole objects.

### Organize routes

- Use `group()` to give several routes the same prefix, such as `/api`.
- Choose a method with `get()`, `post()`, `put()`, `patch()`, `delete()`, `head()` or `options()`. Use `match(['GET', 'POST'], $path, $handler)` for several methods or `all($path, $handler)` for any method.
- Call `use()` before registering routes to add middleware. Middleware receives the request, response and `$next`. Call `$next()` once to continue or finish the response directly.
- Unknown paths return 404. Unsupported methods return 405. If a handler throws, the router logs the error and returns 500 if the response is still writable.

### Choose a listening address

Create the router without a port. Register the routes, then call `listen()` to start the HTTP server.

- Use `$app->listen('127.0.0.1:9501')` for local requests only. For IPv6, use `$app->listen('[::1]:9501')`.
- Both `$app->listen(9501)` and `$app->listen(':9501')` bind to all IPv4 interfaces.
- Use port `0` to let the OS choose a port. `$app->port()` returns `0` before binding and the actual port afterward.

`listen()` runs in the current coroutine until the server stops. Call `$app->shutdown()` from a handler or another task to stop it. Each router can bind successfully only once.

### Router and server options

The defaults work for most applications. Configure routing and networking separately when needed.

- `std::router(['chunk_size' => 10])` sets the approximate number of dynamic routes that FastRoute combines into each regular expression. It takes a positive integer and defaults to 10. Static paths are unaffected.
- The second argument of `$app->listen('127.0.0.1:9501', ['reuse_port' => true])` configures the network server. It goes to `Swoole\Coroutine\Http\Server::set()`. The constructor also receives `ssl` and `reuse_port`.

FastRoute is bundled. You do not need to install it with Composer. Duplicate routes and invalid route patterns throw `Std\BadRouteException` before the server binds a port.

## Send and receive TCP data

Use `std::socket($domain, $type, $protocol = 0)` for a custom protocol. Stop the HTTP server first to free port 9501. This server waits up to five seconds, accepts one connection, sends one byte and closes it.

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

## Common questions

**Do I need to start the event loop?** No. Your program runs `main()` and continues processing pending asynchronous work after it returns.

**Why did my calculation take just as long?** Tasks take turns on the same thread. Async works best when tasks spend time waiting, as with network requests. A long calculation can hold up other tasks.

**What if the program fails to start?** Check that the target runtime uses Embed SAPI and loads Swoole 6.3.0 or later. The compiler declares the dependency automatically. With host PHP, enable the extension yourself. In containers that restrict `io_uring`, use a Swoole build without it.

## How tasks run

### What happens at launch

Use `async` with a function, method or closure call. In `$result = async $client->fetch(nextId());`, the program gets the receiver, evaluates `nextId()` once and launches the call in a coroutine. Arguments are ready before the task runs. Use a return value or a channel to send data back.

The runtime enables Swoole coroutine hooks so supported operations can yield while waiting. It runs `main()` in a coroutine. When the entry point returns, the program calls `Swoole\Event::wait()` once outside the coroutine to process pending I/O.

On macOS, TypePHP enables `kqueue` before creating the first coroutine. Coroutines in the same process can listen on separate ports. Avoid using this event loop to monitor the same Unix domain socket across processes.

### Wait for one task through two variables

Keep `delayed()` from the first example and replace `main()` with this code.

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

Only one task starts. After the first wait, `$a` is the integer `120`. The variable `$b` still holds the completed Promise, so `isCompleted()` returns `true`. The second wait retrieves the same result immediately.

When several coroutines wait, the task stores its result before waking them all. Each `await` replaces only the variables it lists. The statement `await $a, $b;` retrieves results in order even if the tasks finished in a different order.

### Timeouts and closing

Channel timeouts are in seconds. Omit the timeout or pass `-1` to wait indefinitely. Other negative values and non-finite numbers throw `ValueError`. Closing a channel returns `true` on success and `false` on subsequent calls. For sockets, `0` selects the driver’s default timeout.

### How requests stay separate

At `listen()` the router validates the paths and builds one routing table shared across requests. Registration then closes. Each match gets a fresh request and response pair, and path parameters belong to that request. Middleware that waits for another task before calling `$next()` resumes with the same request.
