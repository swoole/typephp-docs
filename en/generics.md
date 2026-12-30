# Generic syntax

Generics let you specify what a container can hold and what a callback accepts and returns. The compiler can catch mistakes such as adding the wrong type of value or passing a callback with the wrong signature before the program runs.

## Create a list of integers

Suppose you want every user ID to be an integer. Put `int` between the angle brackets. Here we use a vector so we can keep adding IDs.

Save the code as `ids.php`.

```php
<?php
function main(): void
{
    $ids = std::vector<int>([10, 20]);
    $ids[] = 30;
    echo $ids[2], "\n";
}
```

Build and run the file with the [TypePHP compiler](compile.md).

```bash
./tpc ids.php -O2 --run
```

You should see `30`. The vector started with two IDs, so the third ID has index `2`.

Try replacing `$ids[] = 30;` with `$ids[] = 'hello';` and compile again. The compiler points out that the vector needs integers. Fix the line before running it.

`std::vector<int>` names the type. Add `()` to create an empty vector, or supply initial values as in the example. Write the element type even when you supply values.

A floating-point container accepts integers. Append `3` to a `std::vector<float>` and you get `3.0` when you read it back. An integer container rejects both `3.0` and `"3"`. Map keys must also match their declared type.

## Choose a container

Start with a vector to collect items in order. Use a map to find values by name. The table shows the other common choices.

| Constructor | Use case |
| --- | --- |
| `std::array<int, [3, 4]>()` | Fixed grid with three rows and four columns |
| `std::vector<string>(['a', 'b'])` | Consecutive indices with append |
| `std::map<string, int>(['hits' => 1])` | Lookup by key with unspecified iteration order |
| `std::orderedMap<int, string>()` | Iteration in key order |
| `std::list<int>([10, 20])` | List with sparse integer keys and append |
| `std::dict<string, int>()` | Dict with explicit keys on every write |

The first four are [Std Containers](std-containers.md). List and Dict are the two subtypes of [Typed Arrays](typed-arrays.md).

```php
<?php
function main(): void
{
    $ids = std::list<int>([7, 8]);
    $ids[] = 9;
    $stats = std::dict<string, int>();
    $stats['total'] = count($ids);
    echo $stats['total'], "\n";
}
```

The list holds three integers. The dictionary stores the count under the string key `total`. This prints `3`.

## Pass a container to a function

Use the same type for the parameter and the return value. This function appends a score to the original vector and returns it.

```php
<?php
function addScore(std::vector<int> $scores): std::vector<int>
{
    $scores[] = 42;
    return $scores;
}

function main(): void
{
    $scores = std::vector<int>([10, 20]);
    $copy = std::vector<int>($scores);
    $result = addScore($scores);
    echo $result[2], ' / ', count($copy), "\n";
}
```

The output is `42 / 2`. Why does the copy have only two scores?

- The function and the caller share a vector. You can read the new score through `$scores[2]` too. No `&` is needed.
- `std::vector<int>($scores)` copied the two scores before the call. Later additions do not affect that copy. Object elements still refer to the same objects.
- List and Dict use copy-on-write. To change the caller’s array, declare a reference parameter such as `std::list<int> &$ids`.

To recover a vector from a dynamic value, `$box->toStdVector<int>()` checks the type and shares the original vector. Use `std::vector<int>($box)` for a copy. See [type recovery](type-erasure.md).

| Type | Recover from an existing value |
| --- | --- |
| Vector | `$box->toStdVector<int>()` |
| Array | `$box->toStdArray<int, [3, 4]>()` |
| Map | `$box->toStdMap<string, User>()` |
| OrderedMap | `$box->toStdOrderedMap<int, string>()` |
| List | `$rows->toStdList<User>()` |
| Dict | `$counts->toStdDict<string, int>()` |

Use a Box conversion directly or assign its result to a local inside a branch or loop. See [Local types and lifetimes](std-containers.md#local-types-and-lifetimes). List and Dict retain copy-on-write behavior. Put types inside angle brackets, using class names directly as in `User`. Leave the parentheses empty.

## Look up values or sort by key

You can start with an existing array. The scores below start with bob, then alice. An ordered map visits them in key order.

```php
<?php
function main(): void
{
    $data = ['bob' => 9, 'alice' => 12];
    $scores = std::orderedMap<string, int>($data);
    foreach ($scores as $name => $score) {
        echo $name, '=', $score, "\n";
    }
}
```

```text
alice=12
bob=9
```

Here `string` describes the name and `int` describes the score. Use `std::map<string, int>` when order does not matter. Both maps and dictionaries accept `int` or `string` keys. Maps also accept fixed-width integer keys, as in `std::map<uint16, float32>`. Use `float32` only as a value. See [Std Containers](std-containers.md) for conversion risks.

## Create a grid

For three rows and four columns, write `[3, 4]`. Indices start at zero, so the bottom right cell is at row index 2 and column index 3.

```php
<?php
function main(): void
{
    $grid = std::array<int, [3, 4]>();
    $grid[2][3] = 42;
    $row = std::array<int, 4>($grid[2]);
    echo $row[3], "\n";
}
```

This prints `42`. Only fixed arrays support multiple dimensions. Each dimension needs a nonnegative integer literal. Nested generic arguments are unsupported.

## Specify a callback type

See [Typed Functions](std-func.md) to check closure parameters and return types with `std::func` at compile time and diagnose mismatched signatures.

Suppose you want a function that measures text. It accepts a string and returns an integer. Put that rule in the parameter type so the compiler can check the callback you pass in.

```php
<?php
function measure(std::func<(string): int> $fn, string $s): int
{
    return $fn($s);
}

function main(): void
{
    $len = measure(fn(string $s): int => strlen($s), 'PHP');
    echo $len, "\n";
}
```

This prints `3`. Read `std::func<(string): int>` from left to right. The input in parentheses is a string and the result after the colon is an integer. A callback returning a string would fail to compile.

Pass an arrow function, an anonymous function or a stored callback with the same signature. For example, assign `$length = fn(string $s) => strlen($s);` and call `measure($length, 'abc')`. The compiler infers an `int` result. With `measure(fn($s) => strlen($s), 'abc')`, the parameter declaration also tells the compiler that `$s` is a string.

Reassign a typed variable only to a callback with the same signature. Parameter names may differ. The number, order, types, reference markers and result type must match. Use positional arguments without defaults or variadics. Wrap a named function in an arrow function such as `fn(string $s) => strlen($s)`.

When selecting a callback with `if`, a ternary or `match`, matching branches preserve the signature, including reference parameters. Conflicting known signatures are compile errors. Without an expected signature, an unknown branch leaves the result dynamic. When all assignments are closures with the same arity and reference positions, positional calls can still write back reference arguments. Use a check such as `$fn->toStdFunc<(int &): void>()` to recover a typed callback.

### Store a callback in an object

```php
<?php
class FnObject
{
    public std::func<(string, int): bool> $check;
}

function main(): void
{
    $handlers = std::map<int, FnObject>();
    $item = new FnObject();
    $item->check = fn(string $s, int $n): bool => strlen($s) === $n;
    $handlers[1] = $item;

    $check = $handlers[1]->check;
    var_dump($check('ok', 2)); // bool(true)
}
```

When several callbacks must have the same signature, declare it on a property. The map stores `FnObject` instances. After you read `$check`, the compiler still knows it takes a string and an integer and returns a boolean. You can also call `($handlers[1]->check)('ok', 2)` directly.

Zend and Native classes support both instance and static `std::func` properties. Assign a callback before calling it. For a known signature the compiler either accepts the write directly or reports a mismatch. When the callback comes from an array or a `mixed` variable, a failed check throws `TypeError` before the old value changes.

Callback properties start empty. Use `isset($item->check)` to see whether a callback is bound. For an empty callback, `isset()` returns `false` and `empty()` returns `true`. Use `??` to select a fallback. Calling an empty callback throws a PHP `Error` that you can catch with `catch (Error $e)`.

Both `unset($item->check)` and `$item->check = null` clear the binding. The property keeps its signature and accepts another matching callback. The copy in `$check` remains callable. Static properties follow the same rules.

TypePHP does not support nested generics. You cannot write `std::map<int, std::func<(string, int): bool>>` or use a Std container as a parameter or result type inside `std::func`. For multidimensional arrays, specify the dimensions with `std::array<int, [3, 4]>`.

### Use class names in callbacks

Both parameters and results can name a class. For example, `std::func<(User): User>` takes a user and returns a user. Assignments require the same declared classes after resolving namespaces and imports. Calls can pass subclass instances.

This callback takes a Native object and an ordinary PHP object.

```php
class Options { public int $offset = 1; }

#[Native]
class Item { public int $id = 41; }

#[Native]
class Handler {
    public std::func<(Item, Options): int> $read;
}

function main(): void {
    $handler = new Handler();
    $handler->read = fn(Item $item, Options $opts): int => $item->id + $opts->offset;
    echo ($handler->read)(new Item(), new Options()); // 42
}
```

Both Zend and Native classes can store callbacks whose signatures contain only Zend classes and ordinary PHP types. After storing one in an array, use `toStdFunc` to recover the signature. Recovery checks each class name. A generic `object` declaration cannot stand in for a specific class.

If any parameter or result names a Native class, the callback stays in compiled TypePHP code. Store it on a Native class or pass it through a matching function parameter or result. The compiler verifies the signature once. Zend properties and method signatures cannot contain these callbacks. Arrays, `mixed` and `toStdFunc` cannot carry them either. Stored or forwarded callbacks with these signatures can only capture ordinary PHP values by value. Pass Native objects as arguments. A [compile-time inline closure](std-containers.md#compile-time-inline-closures) written directly in a container algorithm can also capture a Native object by value.

### Read a callback from an array

```php
<?php
function makeLength(): std::func<(string): int>
{
    return fn($s) => strlen($s);
}

function main(): void
{
    $length = makeLength();
    $callbacks = ['length' => $length];
    $read = $callbacks['length']->toStdFunc<(string): int>();
    echo $read('abc'); // 3
}
```

Storing a callback in an array or passing it through `mixed`, `object`, `callable` or `Closure` erases the static signature. Use `toStdFunc` to check the signature once and recover its type. Conversion throws `TypeError` if the value is not an anonymous closure, lacks type information or has a different signature. The closure keeps its captured variables.

Write `<` immediately after the generic name, as in `std::func<(): void>` and `->toStdFunc<(): void>()`.

### Let a callback change the original variables

Add `&` after each type that the callback should be able to modify. Here the callback updates an ID, a name and a flag.

```php
<?php
function apply(std::func<(int &, string &, bool &): int> $fn): void
{
    $id = 1;
    $name = 'Alice';
    $active = false;
    $result = $fn($id, $name, $active);
    var_dump($id, $name, $active, $result);
}

function main(): void
{
    apply(function (int &$id, string &$name, bool &$active): int {
        $id++;
        $name = 'Bob';
        $active = true;
        return $id;
    });
}
```

The program prints `2`, `"Bob"`, `true` and `2` in order. Each `int &` in the signature must match an `int &$id` parameter in the implementation. Call `$fn($id, $name, $active)` directly. The compiler uses the signature to pass references. You can mix both forms. For example, `std::func<(int &, string): void>` passes only the first argument by reference.

Reference parameters support `int`, `string`, `float`, `bool`, `array` and `mixed`. Pass writable arguments. Literals and computed values are invalid. Typed Objects, streams, boxes and Std containers cannot be passed by reference, even to `mixed &`. See [Typed References](strong-references.md).

## Fix errors when importing an array

The compiler can check literal values. Data from files, networks and databases can only be checked once the program reads it. Start with the exception type.

| Exception | What to check |
| --- | --- |
| `TypeError` | Check the type of each key and value. PHP stores the key `'0'` as an integer but keeps `'01'` as a string |
| `ValueError` | Vectors and fixed arrays need consecutive keys starting at zero. Check the length of each fixed dimension too |

Use `array_is_list($data)` to check indices. Use `array_values($data)` only when you can discard the original keys. Create empty string-keyed maps with `std::map<string, int>()`. Empty runtime arrays count as lists and can only initialize integer-keyed maps.

## How containers behave

### Sharing and copying

A Box holds an ordinary Std container. When a function returns its input container, both sides share the Box. A function that constructs a fresh container each time gives each caller a separate Box.

Try changing a shared vector and inspecting a copy.

```php
<?php
function same_vector(std::vector<int> $v): std::vector<int>
{
    return $v;
}

function main(): void
{
    $source = std::vector<int>([10]);
    $direct = same_vector($source);
    $shared = same_vector($source)->toStdVector<int>();
    $copy = std::vector<int>(same_vector($source));
    $direct[0] = 20;
    $shared[] = 30;
    var_dump($source[0], $source[1], $copy[0], count($copy)); // 20, 30, 10, 1
}
```

Both `$direct` and `$shared` can change `$source`. The copy was made before the edits, so it still contains only `10`. Construction from a Box checks the full type, including element types, key types and fixed array dimensions.

### What the compiler can determine

- `std::array<int, [3, 4]>` has dimensions known at compile time. The number in `std::vector<float>(1024)` creates 1,024 elements. The next append uses index 1024.
- Class names in types such as `std::vector<User>` follow the current namespace and `use` aliases. A constructor, Box conversion or function return assigned to the same local must match its full container type, even after `unset()`.
- `std::func<(string): int>` checks the callback signature at compile time. Parameters support `int`, `float`, `bool`, `string`, `array`, `object`, class names and `mixed`. Results also support `void`. Write `std::func<(): void>` for a callback with no parameters or result.
- When importing an array at runtime, the source expression is evaluated once. The compiler generates checks for the target type. A failed check raises an exception and exposes no partially filled container.
- Inherited read-write properties must keep their full generic type. A child cannot change a parent’s `std::list<int>` property to `std::list<string>`. TypePHP also rejects a child property with the same name as a private property in the parent.

### Store data in a class

```php
<?php
class State
{
    public std::list<int> $ids;
    public std::dict<string, int> $counts;
}

#[Native]
class Registry
{
    public static std::map<string, int> $counts;
}

function main(): void
{
    $state = new State();
    var_dump(isset($state->ids), empty($state->ids)); // true, true
    $state->ids[] = 7;
    Registry::$counts['users'] = count($state->ids);
    var_dump(Registry::$counts['users']); // int(1)
}
```

Zend and Native classes initialize container properties automatically. Each new object gets its own containers. Static properties are shared within the request. Vector, Map, OrderedMap, List and Dict start with zero elements. Array keeps its declared size. For example, `std::array<int, 3>` starts with three elements.

An empty container is ready to use, so `isset()` returns `true`. Use `empty()` or `count()` to check whether it has any elements.

Static properties of [native classes](native-class.md) are visible only to AOT code and cleared at request shutdown. A local variable or a native instance or static property can own a Std container of native objects. Parameters pass the container by typed reference. Native functions and methods can return it by value. The returned container is independent and its elements still point to the same objects. These containers cannot be boxed or converted to arrays.

Only built-in generics are available. Named functions and methods can declare generic parameters and results. Generic results require the compiler to know which function is called. Generators and anonymous functions cannot declare generic types in their signatures. Files processed by ZendVM or OPcache still require standard PHP syntax.
