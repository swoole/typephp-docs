# Multithreading

Use `std::thread()` to give a calculation to a worker thread. The main thread can keep working and call `join()` when it needs the result. Each call starts one thread that runs the closure once in a separate PHP request. The worker does not run `main()` again or need a separate PHP script.

`std::thread()` is dedicated thread creation syntax. Write the entry point directly as `fn` or `function`, optionally with `static`. The compiler generates a separate handler. Its parameters and return type cannot use fixed-width types such as `uint8` or `float32`. Only [direct inline callbacks for container algorithms](std-containers.md#compile-time-inline-closures) can declare such signatures.

For tasks that spend most of their time waiting for network or file I/O, start with [async primitives](async.md). Independent, CPU-intensive tasks can run in parallel on different cores.

## Requirements

- Use [TPC](compile.md) to build a `bin` executable with the Embed SAPI. The `ext` and `lib` modes do not support `std::thread()`.
- Enable thread safety (ZTS) in both the target PHP SDK and PHPX. With [PHP Builder](php-builder.md), use a ZTS compiler and select `zts: on`. The compiler automatically enables and verifies Swoole thread support.
- The target runtime must load **Swoole 6.3.x, at least 6.3.2**, built with `--enable-swoole-thread`. Check the PHP configuration used by the executable. The PHP process running TPC does not need to load Swoole.

## 1. Start a thread and read its result

Save this program as `workers.php`. The first argument is the arrow function to run. The worker receives `6` as `$a` and `7` as `$b`.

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

Replace the contents of `workers.php` with any complete example below and run the same command. `--job 1` controls compilation jobs. Your code determines how many worker threads the program creates at runtime.

`std::thread()` returns a `Std\Thread` object. Read the result in this order.

| Step | Method | What it tells you |
|---|---|---|
| 1 | `join()` | Wait for the worker to finish and reclaim it. This can return `true` even if the task failed. You can successfully join a thread only once. |
| 2 | `getExitStatus()` | A normal return gives status `0`. An uncaught exception produces a nonzero status. |
| 3 | `getResult()` | Read the closure's return value. Here it is the integer `42`. |

`isAlive()` tells you whether the thread is still running. `joinable()` tells you whether you can still join it. A thread that has finished may still need to be joined.

## 2. Pass arguments and capture variables

A closure can take positional arguments and capture outer variables. Here `use ($base)` captures the value at launch. The main thread then changes its own `$base` to `20`.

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

The worker adds `5` to its own copy of `10`. The output is always `15` and `20`, regardless of which thread finishes first. Ordinary objects and arrays are copied too. Changes to the copy stay in the worker.

- Write `function` or `fn` directly as the first argument. Both accept `static`. To reuse an existing function, pass `static fn(int $n) => work($n)` as the entry. A closure variable, function name string or array callback cannot serve as the entry.
- Pass subsequent arguments by position. Default values, variadic parameters and `...$args` are supported. Unpacked arrays must use integer keys. Named arguments are unsupported.
- Arrow functions capture values automatically. Use `use ($x)` with ordinary closures. Reference captures such as `use (&$x)`, reference parameters, reference returns and `yield` are forbidden. Capture even a shared queue by value.
- In an instance method, a non-static entry that uses `$this` gets a copy of the serializable current object. A `static` entry cannot access the enclosing `$this`.

## 3. Run tasks in parallel and combine results

Use one thread for `3²` and one for `4²`, then add the results in the main thread. **Start all tasks before waiting for them.** Joining immediately after each launch would delay the next task until the previous one finished.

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

The `finally` block joins the first thread even if launching the second throws. Wait for every thread you started before reporting a failure or collecting the results.

Creating threads, initializing PHP requests and transferring data all take time. These two small calculations illustrate the order of operations. For large workloads, give each worker a batch and limit how many threads run at once.

## 4. Send messages and count completed tasks

Use `getResult()` for a final result. A `Std\Thread\Queue` lets a worker send messages before it finishes. A `Std\Thread\Atomic` lets multiple threads update a shared counter.

Here the queue is a positional argument and the counter is captured by value. Both approaches give the worker access to the same underlying resources as the main thread.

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

Normally the program prints `ready` followed by `1`. If no message arrives within two seconds, the first line reads `timeout`. The timeout applies only to `pop()`. The worker keeps running and the main thread still needs to join it.

- By default, `push()` does not wake waiting consumers. Use `Queue::NOTIFY_ONE` to wake one or `Queue::NOTIFY_ALL` to wake all of them.
- `pop(0)` returns immediately. A positive value limits the wait in seconds. A negative value waits indefinitely. An empty queue and a `null` message can give the same result, so the example sends only strings.
- Use `add()` to increment a shared counter. If two threads read the old value, increment it and write it back separately, one can overwrite the other's update.

### Choose a shared resource

`Std\Thread` and the types below are aliases for their `Swoole\Thread` counterparts. Each type in the table is in the `Std\Thread` namespace.

| Goal | Type | Typical operations |
|---|---|---|
| Send messages | `Queue` | `push()`, `pop()` |
| Update a counter | `Atomic`, `Atomic\Long` | `add()`, `sub()`, `get()` |
| Count by key | `Map` | `$map->incr('hits')` |
| Append records | `ArrayList` | `$list[] = $id` |
| Protect several steps | `Lock` | After `lock()` succeeds, call `unlock()` in `finally` |
| Wait for all participants | `Barrier` | With `new Barrier(2)`, both participants must call `wait()` |

Locks and barriers can block the current thread. Avoid waiting for another thread that needs a lock you hold. Barriers have no timeout. If a participant fails to start or exits early, the others may wait forever. Use a queue when you need a timeout.

## 5. What can cross a thread boundary?

| Data | Argument or by-value capture | Worker result |
|---|---|---|
| `null`, booleans, numbers, strings | Copied by value | Allowed |
| Ordinary arrays and serializable PHP objects | Restored as independent copies in the worker | Allowed if the receiving side can load the classes |
| Shared resources such as `Queue` and `Atomic` | Pass directly as a separate argument or capture to share the underlying resource | Return ordinary data instead |
| Thread objects, additional closures, generators, file handles, sockets | Unsupported | Unsupported |
| [Native objects](native-class.md) and Std containers holding them | Unsupported | Unsupported |

Pass a shared queue directly as in step 4. Nesting the queue inside an ordinary array fails. To work with a native object across threads, extract the scalars or arrays you need and reconstruct the object in the worker.

Workers have their own global and static variables. When you pass an ordinary object, the sender serializes it and the worker restores it before entering the closure. Loading its class inside the closure may be too late. Returning an object reverses the direction. Each call to `getResult()` can deserialize the result again, so read it once and keep the value.

## 6. Troubleshooting

| Symptom | What to check |
|---|---|
| Failure before `main()` | Check ZTS, the Swoole version, thread support and extension loading in the target runtime. Even an unused function with a compiled thread entry requires Swoole. |
| Compiler reports `literal closure` | Write `fn` or `function` directly as the first argument to `std::thread()`. |
| Exception during launch | Check the arguments, captures and `__serialize()` on the calling side. Join any other workers already started. |
| `join()` succeeds with a nonzero exit status | Check worker logs, argument restoration, uncaught exceptions and result serialization. Calling `exit(17)` sets the status to `17`. |
| `join()` returns `false` | Check whether the thread has already been joined or detached. Assigning the handle to another variable still refers to the same thread. |
| No message arrives | Check the notification flag on `push()`, use a positive timeout with `pop()` and check whether the worker exited early. |
