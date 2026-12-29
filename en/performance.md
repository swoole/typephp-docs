# Performance

Start by measuring where time goes. Suppose a request spends 80 ms waiting for the database and 20 ms computing a result. Halving the computation still leaves a 90 ms request. Check the number of queries and time spent waiting first. If loops, arithmetic or object access dominate, use the techniques below.

The examples use four request durations in milliseconds, `[35, 100, 42, 180]`. A request taking at least 100 ms counts as slow. The durations total 357 ms and two requests are slow. Save each PHP example separately as `app.php` and run it with the [TypePHP compiler](compile.md).

```shell
php vendor/bin/tpc.php app.php -O2 --job 1 --run
```

## Machine Instructions

TypePHP translates AOT source files to C++ and uses the target toolchain to generate machine code. Known operand types and call targets let the compiler emit arithmetic operations or direct calls, reducing Zend VM dispatch. Dynamically loaded scripts, some built-ins and extension calls still use the Zend runtime.

For example, adding two native integers can use an integer addition instruction. The C++ compiler may inline a small function or evaluate a constant expression in advance. The actual instructions depend on the CPU, build options and calling context.

## Two performance exceptions

The following workloads can take considerably longer than Zend PHP. The usual target of at most 30% additional execution time excludes both cases.

- **Throwing and catching exceptions**. Passing through a `try` block costs less than throwing an exception. Propagating an exception across functions can require unwinding the C++ stack, releasing local objects and matching PHP catch types. Use ordinary conditionals for expected outcomes in hot loops.
- **Generators**. TypePHP uses Fibers to suspend and resume generators. Closure creation, context switches and transferring values are especially costly when creating many short-lived generators that yield only a few items each. Iterate existing arrays directly with `foreach` where practical. For large streams, `yield` can still help limit memory use.

## Native Types

Declare precise [types](types.md) for function parameters, return values and properties used in calculations. In the default native mode, each of these scalars has its own representation.

| Type | Default representation | Typical uses |
| --- | --- | --- |
| `int` | Signed 64-bit integer | Counts, indices, whole milliseconds |
| `float` | Double-precision floating-point number | Ratios and averages |
| `bool` | Native Boolean | Flags and predicates |

Check the range before choosing a type. Native signed integer overflow does not promote the result to a float. An accumulator for request durations must hold the sum of the entire batch. Consider [high-precision types](math.md) for exact arithmetic beyond that range.

## Avoid Type Erasure

Array elements, `mixed` parameters and dynamically returned values can lose static type information. If every request in a batch uses the same threshold from a configuration array, validate it once before the loop and pass an `int` into the calculation.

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

The `array` declaration constrains the container alone. This example assumes each `$ms` is already an integer. Validate individual durations when reading external data. Keep `mixed` where dynamic dispatch is needed and [recover the type](type-erasure.md) when entering the calculation.

## Use Fixed-Width Integers

Narrower storage can reduce memory use and fit more elements into the same CPU cache. The table counts the payload of one million Vector elements, with 1 MB equal to 1,000,000 bytes. It excludes spare capacity, container metadata and allocator overhead.

| Element type | Bytes per element | One million elements |
| --- | ---: | ---: |
| `int` | 8 | 8 MB |
| `uint32` | 4 | 4 MB |
| `uint16` | 2 | 2 MB |
| `uint8` | 1 | 1 MB |
| `float32` | 4 | 4 MB |

If every duration falls between 0 and 65,535 ms, store the samples in a `std::vector<uint16>` and sum them using `int`. Choose a wider type if a request can take 70,000 ms. Storing an integer at a narrower width can truncate it or change its sign. Storing a `float32` rounds to single precision. See the storage rules for [Std Containers](std-containers.md).

## Use Std Containers Instead of Arrays

When a loop repeatedly scans many values of the same type, [Std Containers](std-containers.md) can reduce storage and access costs per element. For example, to count requests that took at least 100 milliseconds, store the durations in a `std::vector<int>`. The loop reads contiguous integers directly, avoiding the overhead of handling a generic `zval` for each element.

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

Choose a container based on how you access the data.

- Use `std::vector<T>` for appending and sequential scans. For a fixed length, use `std::array<T, N>`.
- Use `std::map<K, V>` for key lookups and `std::orderedMap<K, V>` for iteration in key order. Neither guarantees insertion order.
- To retain copy-on-write behavior, use List or Dict, the two subtypes of [Typed Arrays](typed-arrays.md). Keep a regular `array` for values of different types.

Constructing a Vector from an existing array checks and imports each element. Convert once outside the loop or collect the data directly into the Vector. In this example, `countSlow()` shares the caller's Vector. Changes to elements inside the function would be visible to the caller.

## Reserve Capacity

When collecting data incrementally, call `reserve()` before the first write if you can estimate the total size. This can reduce reallocations and data movement. Reserve by element count for a Vector, distinct key count for a Map and bytes for a Buffer. For example, a Map counting 100,000 requests from 1,000 distinct users can reserve 1,000 entries.

After `$times = std::vector<int>(); $times->reserve(1000);` the length is still zero. Appending starts at index 0. In contrast, `std::vector<int>(1000)` creates 1,000 zeroes, so the next append uses index 1000.

## Use a Buffer for Binary Data

Use a [Buffer](buffer.md) to assemble a binary message when you need to fill in the length after writing its body. This example leaves four bytes for the header, appends two fragments and writes the body length in network byte order.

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

`toString()` returns an immutable snapshot. Holding it across a later write can trigger a copy. If you only need the final packet, take one snapshot after assembly. For a few simple string appends, `.=` is sufficient.

## Object Properties

Regular classes can benefit from optimized property access. When the compiler knows the object type and property name, it can use the declared layout to reduce name lookups. Dynamic names, magic methods and property hooks may require checks or calls. Read a frequently used property once outside the loop only if its value is stable and the read has no side effects.

Keep fixed-value properties (`int`, `float`, `bool`, `string` and `array`) within their declared types. If a value can be absent, declare a nullable property such as `public ?int $limitMs = null;`. See [compatibility](compatible.md) for the rules.

## Use Typed Objects

A [Typed Object](object-type-conversion.md) has a class or interface type known at compile time. The compiler can infer it from `new User()` or read it from a `User` parameter declaration. When retrieving an object from an array, use the [keyword method](keyword-method.md) `toObject(User::class)` once outside the loop to recover its type.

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

The runtime checks the existing object against `instanceof User`. Subclasses also pass. After the check, the compiler can use the static type `User` and the object keeps its identity. Calling `toObject()` without an argument gives only a generic `object`. Skip the conversion if the type is already known.

## Use Native Classes Instead of Dynamic Classes

If the compiler knows an object's fields and methods and only AOT code uses the object, consider a [native class](native-class.md) for frequently called methods. For example, add `#[Native]` to a class that updates the total duration and slow request count for every request.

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

TypePHP generates a C++ object with a fixed layout for `LatencyStats`. A call to `record()` updates two integer fields directly and avoids dynamic dispatch through the Zend VM. The loop reuses one object for all requests.

Keep a regular class if you need dynamic properties, reflection or the ability to pass the object directly to PHP extensions or dynamic scripts. You can also use a native class for the computation and pass the results out as integers or an array. When comparing performance, use identical inputs and compiler options and measure conversion time separately from loop time.

## Function/Method Calls

Prefer a known function or method name in a hot loop, such as `$stats->record($ms)`. If configuration selects the algorithm, choose a function for the whole batch before entering the loop to avoid resolving the same target for every element.

| Call style | What the compiler can use |
| --- | --- |
| Built-ins such as `strlen($s)` | Known signatures and targets can allow specialization or caching. |
| Regular AOT-compiled functions and methods | A known target can allow a direct call. The compiler must still honor subclass overrides. |
| Dynamic calls such as `$fn($x)` or `$obj->$method()` | Targets that are only known at runtime require dynamic resolution. Measure the cost when calling them for every element. |

A known receiver type alone does not guarantee inlining. Target resolution determines whether a direct call is possible. The C++ optimizer decides whether to inline the body. For in-place scalar updates, [Typed References](strong-references.md) can use native references when the call signature is known and the types match exactly.

## Use Native Functions

Consider `#[Native]` for a helper used exclusively by direct calls from AOT code. This example puts the slow request test in a named function so several calculations can share the same rule.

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

[Native functions](native-class.md) have no Zend wrapper. Dynamic scripts and `call_user_func()` cannot call them. Keep `main()` as a regular function. Ordinary AOT functions can already compile to direct calls, so check how a helper is used and measure its cost before adding the attribute.

## Inline Closures and Algorithm Fusion

When calling `filter()`, `map()`, `reduce()` or `sort()` on a Std container, pass an arrow function or anonymous function with an explicit signature directly at the call site. Eligible closures become local C++ lambdas, avoiding Zend VM callback dispatch for each element. To store and reuse a callback, declare its signature with [Typed Functions](std-func.md).

For example, select slow requests and compute how many milliseconds each took above the threshold.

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

The output is `0` followed by `80`. If you only need the count, the earlier `countSlow()` avoids allocating a result container altogether.

**Algorithm fusion in development builds** can combine eligible `filter()` and `map()` calls with a final `reduce()` or `count()` in one traversal, avoiding intermediate containers. Vector and one-dimensional `std::array` support these pipelines. Map and OrderedMap can also fuse operations when the pipeline preserves the required iteration order. Callbacks can read scalar properties of Native objects. Save an intermediate result in a local variable if you need to reuse it. See [Std Containers](std-containers.md).

## Simplify Two Common Loops

In short, frequently executed loops, restarting an inner loop or binding each array element by reference can take considerably longer in TypePHP than in Zend PHP. If profiling points to either pattern, try the following alternatives.

### Take the first value after a match

If a response status allows a retry, take the first retry delay. With nested `foreach` loops and `break 2`, the inner loop starts over for each status code you check. The condition depends only on the status code, so you can use `in_array()` directly.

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

The third argument, `true`, preserves the strict `===` comparison. The delay list starts at index `0`. The emptiness check prevents a missing index read. Keep the inner loop if the condition depends on each delay or if that loop does other work.

### Update object properties by value

When you only need to update properties, use `foreach ($requests as $request)`. The loop variable and the array element point to the same object. Omitting `&` avoids creating a reference for each element.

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

To replace an object, assign it by key with `$requests[$key] = new RequestSample()`. Assigning to `$request` in a by-value loop only changes the loop variable. To update scalars or nested arrays, write back by key or iterate by reference. After a by-reference loop, use `unset($request)` to release the final binding.

## Reduce Allocations

- **Reuse objects.** The `LatencyStats` example creates one object for the batch. Create separate objects when records need independent identities. Assignment preserves object identity.
- **Copy only what you need.** Iterate a Map with `foreach ($map as $key => $value)`. Call `keys()` or `values()` only when you need a separate collection. Each allocates a new Vector.
- **Account for sharing.** Assigning a Vector shares its contents. Use `copy()` for an independent container. When reusing containers or buffers across large batches, track retained capacity as well as peak memory.

## Compiler Options

Use `-O2` as a release baseline. Change one [compiler option](options.md) at a time and compare runtime and binary size on the same workload.

| Option or attribute | When to try it | What to check |
| --- | --- | --- |
| `-O2` | General release builds | The default is `-O0`. Use an optimized build to estimate production performance. |
| `-O3` | Compute-intensive loops | More aggressive inlining and vectorization can increase code size. Compare against `-O2`. |
| `--lto` | Hot calls across compilation units | Link-time optimization can optimize across files and may increase link time and memory use. |
| `--march=native` | GCC or Clang when the deployment CPU supports the build CPU's instructions | Older CPUs may lack required instructions. Choose a common target when distributing to different machines. |
| [`#[Hot]`](hot.md), [`#[Cold]`](cold.md) | Profiles identify frequent calls or rare error paths | Toolchains can ignore these hints. They do not guarantee inlining. Do not apply both to the same function or method. |
| `--profile` | Finding CPU hotspots on Linux with gperftools | Install the profiler first. Use a release build without profiling for final timings. |

## Profiling and Benchmarking

Use [CPU profiling](profiling.md) to locate expensive functions, then test changes with representative inputs. CPU samples reveal little about time spent waiting for a database or network. Record end-to-end latency and individual I/O timings as well.

1. **Check correctness first.** Use identical inputs and compare output values and order. Include empty input, the exact threshold and numeric limits.
2. **Time the stages separately.** Measure elapsed time with `hrtime(true)`. Time the calculation alone, then include parsing, conversion and output. Keep the simpler implementation if conversion costs more than the computation saves.
3. **Repeat the measurements.** Fix the CPU, toolchain and build options. Warm up, alternate implementations, run each batch several times and consume the results. Report median time per call, input size and peak memory. Measure cold starts separately for short-lived CLI tools.

### Example of Staged and Fused Execution

These results come from `benchmark/container-fusion/workload.php` in the compiler development tree. Both variants use TypePHP and identical callbacks. The staged version saves each intermediate result in a local variable. The fused version chains the calls directly. Both share a Vector of 1,048,576 `uint16` values. The benchmark checks every output element before timing.

| Pipeline | Output elements | Staged | Fused | Speedup |
| --- | ---: | ---: | ---: | ---: |
| `filter → map` | 524,288 | 4.114 ms | 2.533 ms | 1.62× |
| `map → filter → map → filter → map` | 262,144 | 9.529 ms | 2.187 ms | 4.36× |

The test used Windows x64, an Intel Core i7-7700HQ, MSVC 14.52 (`/O2`) and PHP 8.5.13 ZTS. After warm-up, each run measured nine rounds of 12 calls per batch and took the median of the per-call batch averages. The table reports the median across five independent runs, excluding input construction and output validation. The speedups compare these two implementations only. Hardware, filter selectivity and callback cost affect the result.

To reproduce the test, use a compiler checkout containing the benchmark and a matching PHPX SDK. Run the commands from the repository root. On Windows, use `.\container-fusion.exe` for both paths. Inspect the generated `workload.cc` for one call to `stdTransformFused` per fused pipeline.

```shell
php bin/tpc.php benchmark/container-fusion/workload.php --job 1 -O2 --output ./container-fusion
./container-fusion
```
