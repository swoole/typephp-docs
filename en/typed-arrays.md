# Typed Arrays

Typed arrays have two subtypes, List and Dict. Both use copy-on-write and share [generic syntax](generics.md) with [Std Containers](std-containers.md).

- **List** (`std::list<T>`) uses integer keys and supports appending with `[]`.
- **Dict** (`std::dict<K, V>`) uses `int` or `string` keys and requires an explicit key on every write.

Neither subtype accepts fixed-width integers or `float32` as keys or values. For fixed-width storage, use a container such as `std::vector<uint8>` or `std::map<uint16, float32>`.

## Declaration and Indexing

```php
$list = std::list<int>();
$list[-5] = 10;
$list[100] = 20;
$list[] = 30; // Appends at key 101

$dict = std::dict<int, string>();
$dict[-5] = 'hello';
$dict[100] = 'world';
// $dict[] = 'no'; // Compile error: dict requires an explicit key

class MyUser { public int $id = 0; }
$users = std::list<MyUser>();
$users[] = new MyUser();
```

A List allows negative and nonconsecutive indices without vector-style bounds checks. A Dict with integer keys follows the same indexing rules. A parameter declared as a List still requires a List, and a Dict parameter requires a Dict.

Both subtypes support `int`, `float`, `bool`, `string`, `array`, `object`, `any` and concrete Zend class names as value types. Ordinary arrays cannot hold Native Objects.

PHP's underlying key rules are preserved: a numeric string such as `'123'` is stored as an integer key. For string-key dicts, TypePHP emits a conversion to `str` when fetching keys in `foreach`, keeping loop keys at their declared type without changing PHPX or array internals. Built-ins such as `array_keys()` retain their ordinary PHP results.

## Converting Existing Values

Each generic constructor performs the same conversion as the corresponding keyword method.

```php
$raw = [4, 5];
$list = std::list<int>($raw);
$other = $raw->toStdList<int>();
$list[] = 6;

$counts = ['alice' => 2];
$dict = std::dict<string, int>($counts);
$otherDict = $counts->toStdDict<string, int>();
$dict['bob'] = 3;

$copy = $list->toStdList<int>(); // Identical contract: ordinary copy-on-write assignment
```

If the source is already a `std::list` or `std::dict` with exactly the requested contract, conversion is ordinary assignment and does not scan elements. An ordinary array has every key and value checked strictly at runtime; a mismatch throws `TypeError`. Other values first pass through `toArray()`, then receive the same array checks. Both `std::list<MyUser>($raw)` and `$raw->toStdList<MyUser>()` check each object against that class or its subclasses. Conversion leaves the source array unchanged.

Conversion takes a snapshot of each referenced element. Assigning a new value to the external variable leaves the List or Dict unchanged. Objects keep their identity. Arrays without references retain copy-on-write sharing.

List and Dict also support `count()`, `isEmpty()`, `keyExists()`, `contains()`, `getOrDefault()` and `copy()`. See [looking up and copying elements](std-containers.md#looking-up-and-copying-elements).

The one-argument form `contains($value)` checks the element type and compares strictly. List and Dict also support the two-argument form `contains($value, $strict)`, which calls `in_array($value, $array, $strict)`. Pass `false` for loose comparison. C++ containers accept only the one-argument form.

Use positional arguments for these six container methods. The two-argument form lets you choose the comparison rule for this list of integers.

```php
$ids = std::list<int>([1, 2]);
var_dump($ids->contains(1));          // true
var_dump($ids->contains('1', false)); // true
var_dump($ids->contains('1', true));  // false
```

Use `$list->clear()` or `$dict->clear()` to remove all entries. The compiler rejects `unset($list)`. In `foreach ($rows as $list[])`, each value must match the element type. Indexed writes also check the key. Known mismatches are compile errors. A bad dynamic key or value throws `TypeError`.

**Performance risk:** A conversion that requires validation traverses the entire array, taking O(n) time. Non-array sources also run `toArray()` first. Repeated conversion of large arrays, especially inside loops, can noticeably increase runtime. Use it carefully: convert once when entering a typed boundary and reuse the result where possible.

Validation uses the key types actually stored by PHP. Numeric string keys such as `'123'` become integer keys, so an ordinary array containing them fails strict `toStdDict<string, V>()` validation. A typed dict with the same contract is assigned directly without another check.

## Static Type Constraints

```php
$list = std::list<int>();
// $list['1'] = 10; // Compile error: keys must be int; no implicit conversion
// $list[] = '10';  // Compile error: values must be int

$key = std::any(1);
$list[$key] = 10; // Generated internal strict check: the runtime key must be int

$textKey = std::any('1');
$list[$textKey->toInt()] = 20; // Explicitly request string-to-integer conversion
```

An `any` / `var` can directly supply a key. TypePHP inserts an internal PHPX strict check: lists and integer-key dicts require an actual runtime int; string-key dicts require an actual string. Other runtime types raise `TypeError`, without coercing numeric strings, floats, or booleans. Reads, writes, presence checks, and deletions follow the same rule. Internal Exact APIs are not user keyword methods.

A mismatched non-var key is a compile error. Strongly typed values still require matching static types, except for `any` values; dynamic values require explicit use of existing keyword methods such as `toInt()` or `toString()`. Ordinary indexed operations and native function entry perform no whole-array checks; explicit conversion from ordinary arrays checks every entry.

Direct indexed reads and assignments, `isset()`, `empty()`, and element `unset()` are supported. Element references, reference `foreach`, nested array writes, and compound mutations such as `+=`, `??=`, and `++` are currently unsupported. Use ordinary element assignments with explicit types instead. With `varint_types` enabled, integer expressions that may widen to float also require explicit type recovery.

## Copies, References, and foreach

```php
$list = std::list<int>();
$list[] = 1;
$copy = $list;       // Contract propagation; PHP copy-on-write
$alias = &$list;     // A static reference with the same contract
$copy[] = 2;         // Does not modify $list
$alias[] = 3;        // Modifies $list

foreach ($list as $key => $value) {
    // Both $key and $value have concrete int types
    echo $key, ':', $value, "\n";
}
```

Class-valued iteration preserves the declared class type. By-value closure captures also preserve the contract and copy-on-write behavior; by-reference captures are forbidden.

## Parameters and returns

Declare generic parameters and returns directly on named functions and methods. This example uses `MyUser` from above.

```php
function inspect(std::list<MyUser> $users): void
{
    foreach ($users as $user) {
        echo $user->id;
    }
}

function ids(array $input): std::list<int>
{
    return std::list<int>($input['ids']);
}
```

The argument and parameter must match exactly in array kind, key type and value type. List and Dict are passed by value by default. Passing or returning them by value preserves copy-on-write.

Calls must resolve statically. Dynamic PHP calls, string callbacks and Zend polymorphic dispatch are unsupported, as are generic closure parameters, defaults, variadics, promoted properties and returns by reference.

### Passing List and Dict by reference

**Both List and Dict support passing by reference.** Put `&` before the parameter name in the declaration and pass the variable as usual at the call site. When the function appends or replaces elements, the caller sees those changes.

```php
<?php
function recordScore(std::list<int> &$scores, std::dict<string, int> &$byName): void
{
    $scores[] = 95;
    $byName['alice'] = 95;
}

function main(): void
{
    $scores = std::list<int>();
    $byName = std::dict<string, int>();
    recordScore($scores, $byName);
    echo $scores[0], ' ', $byName['alice']; // 95 95
}
```

The `&` applies to the whole array. Individual elements cannot be passed by reference.

## Properties

```php
class State
{
    public std::list<int> $values = [];
    public std::dict<string, MyUser> $users = [];
    public std::list<string> $names = [];
}

$state = new State();
$state->values[-5] = 10;
$state->values[100] = 20; // Sparse indices and holes are allowed
$state->values[] = 30;
```

Ordinary instance and static properties and Native Class array properties can use `std::list<T>` or `std::dict<K, V>`. Direct writes check keys and values. Sparse integer indices are valid.

Dynamic code can still replace the entire property. For statically resolved properties without hooks, indexed reads and by-value iteration validate each accessed element. Copying a whole property yields an ordinary array. Use `std::list<int>($state->values)` to recover its type explicitly.

## Dynamic PHP Boundary

```php
$list = std::list<int>();
$list[] = 1;
var_dump(array_search(1, $list, true), array_keys($list)); // Allowed: read-only
// array_push($list, 2); // Compile error: dynamic reference mutation
// sort($list);         // Compile error: dynamic reference mutation
// array_walk($list, $callback); // Compile error: may modify elements
// $callback(std::ref($list));   // Compile error: reference escape
// $callback($list->toRef());    // Also forbidden
```

Read-only built-ins and corresponding TypePHP universal methods are available. For example, `$list->keys()` returns an ordinary array. Use the container method `copy()` to preserve the key and element types. Dynamic PHP by-value calls receive value snapshots, not writable references to the original container; an unknown callback's actual reference signature can still produce a Zend warning.

For TypePHP functions and methods, declare matching generic parameter types. An ordinary `array` or `mixed` parameter cannot carry the full type information.
