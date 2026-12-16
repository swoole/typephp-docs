# Generic syntax

`std::vector<int>` declares a vector of integers. `std::vector<int>()` constructs an empty one. Parameters, properties and return types share the same notation. Save each example in a separate PHP source file and [compile it with tpc](compile.md). Scripts executed by ZendVM or compiled by OPcache still require standard PHP syntax.

## Choose a container

| Constructor | Use case |
| --- | --- |
| `std::array<int, [3, 4]>()` | Fixed grid with three rows and four columns |
| `std::vector<string>(['a', 'b'])` | Consecutive indices with append |
| `std::map<string, int>(['hits' => 1])` | Lookup by key with unspecified iteration order |
| `std::orderedMap<int, string>()` | Iteration in key order |
| `std::list<int>([10, 20])` | PHP array with sparse integer keys and append |
| `std::dict<string, int>()` | PHP array with explicit keys on every write |

The first four are [Std containers](std-containers.md). The last two are [typed PHP arrays](typed-arrays.md). Both maps and `dict` accept `int` or `string` keys. Type arguments are required even with an initializer. Class names such as `User` in `std::vector<User>` follow namespace and `use` alias resolution.

```php
<?php
function main(): void
{
    $grid = std::array<int, [3, 4]>();
    $grid[2][3] = 42;
    $row = std::array<int, 4>($grid[2]);
    $samples = std::vector<float>(1024);
    var_dump($row[3], count($samples)); // int(42), int(1024)
}
```

Array dimensions run from outermost to innermost and require nonnegative integer literals. `4` and `[4]` are equivalent. Only fixed arrays support multiple dimensions. Nested generic type arguments are unsupported. The vector starts with 1,024 elements, so its next append uses index 1024.

## Parameters, returns and copies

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
    $shared = same_vector($source)->toStdVector(Type::Int);
    $copy = std::vector<int>(same_vector($source));
    $direct[0] = 20;
    $shared[] = 30;
    var_dump($source[0], $source[1], $copy[0], count($copy)); // 20, 30, 10, 1
}
```

- **Sharing.** Ordinary Std containers use a Box. Passing a vector, returning that parameter and calling `toStdVector()` all share the same vector without `&`. A typed return can be used directly. If a function constructs a new vector on every call, separate calls produce independent vectors.
- **Copying.** Generic constructors for all four ordinary Std containers create independent storage. A matching container or Box supplies the contents after a full type check. Replacing an entry in the copy leaves the source intact. Zend object elements retain their identity.
- **Copy-on-write.** Passing or returning a `list` or `dict` by value preserves PHP array semantics. To modify the caller’s array, declare a reference parameter such as `std::list<int> &$ids`.

Bind ordinary Std containers to new locals in separate assignments at function top level. Every normal return path of a named function or method must return a matching constructor expression, parameter, local variable or call result. Generic returns require statically resolved TypePHP calls.

## Construct from a PHP array

```php
<?php
function main(): void
{
    $data = [10, 20];
    $items = std::vector<int>($data);
    $pair = std::array<int, 2>($data);
    $byIndex = std::map<int, int>($data);
    $scores = ['bob' => 9, 'alice' => 12];
    $sorted = std::orderedMap<string, int>($scores);
    foreach ($sorted as $name => $score) {
        echo $name, '=', $score, "\n";
    }
}
```

- `vector` and `array` require a PHP list with consecutive integer keys starting at zero in iteration order. Fixed arrays check each dimension’s length. Even a `std::list<int>` must satisfy `array_is_list()`. Use `array_values($data)` if discarding keys is acceptable.
- Both maps check each stored key and preserve negative and sparse integer keys. PHP stores `'0'` as an integer and `'01'` as a string. An empty runtime array is a list and can initialize only integer-keyed maps. Both `std::map<string, int>()` and the explicit empty initializer `std::map<string, int>([])` create an empty string-keyed map.
- The compiler checks literals. Integer-keyed map initializers may omit all keys or specify every key. Runtime sources are evaluated once. Invalid sources, map keys or element types raise `TypeError`. Invalid index sequences or lengths raise `ValueError`. A failed construction exposes no partial result.

## Properties and Native Objects

```php
<?php
class State
{
    public std::list<int> $ids = [];
    public std::dict<string, int> $counts = [];
}

#[Native]
class Registry
{
    public static std::map<string, int> $counts;
}

function main(): void
{
    $state = new State();
    $state->ids[] = 7;
    Registry::$counts['users'] = count($state->ids);
    var_dump(Registry::$counts['users']); // int(1)
}
```

Static properties of [Native Classes](native-class.md) are visible only to AOT code and cleared at request shutdown. A Std container holding Native Objects is a Native Container. A local variable or Native static property owns it. It can be passed by typed reference. Construction from PHP arrays or Boxes and returning such containers are unsupported.

## Callback parameters

```php
<?php
function measure(std::func<(string): int> $fn, string $text): int
{
    return $fn($text);
}

function main(): void
{
    var_dump(measure(fn(string $s): int => strlen($s), 'abc')); // int(3)
}
```

A callback of type `std::func<(int, string): bool>` takes an `int` and a `string` in order and returns a `bool`. Use `std::func<(): void>` for no arguments and no result. Signature types include `int`, `float`, `bool`, `string`, `array`, `object` and `mixed`. Return types also allow `void`.

Pass an explicitly typed closure or arrow function directly, pass a statically resolved named function such as `length_of(...)`, or forward a callback parameter with the same signature. Arguments are positional and passed by value. Dynamic callables, closures stored in ordinary variables, references, defaults and variadics are unsupported. Generic declarations are limited to the built-in types. User-defined generics and generic declarations on generators or anonymous functions are unsupported.
