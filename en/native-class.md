# Native Classes and Functions

Mark a class with `#[Native]` to give its objects a fixed C++ field layout. Use `new` to construct an object, `->` to access properties and instance methods, and `::` to call static methods. Apply the same attribute to a named function to call it directly from compiled code.

You can implement either a class or a function in PHP or C++. Callers only need the public types and signatures. Native classes have no ZendVM registration, dynamic property table or Reflection metadata. To pass data to a PHP extension, extract the strings, numbers or arrays it needs first.

You can also mark [native enums](native-enum.md) with `#[Native]`. Cases pass by value. Native class instances retain their object identity.

## First Native Class

```php
<?php
#[Native]
class Point
{
    public int $x = 0;
    public int $y = 0;

    public function __construct(int $x, int $y)
    {
        $this->x = $x;
        $this->y = $y;
    }

    public static function origin(): Point
    {
        return new Point(0, 0);
    }

    public function sum(): int
    {
        return $this->x + $this->y;
    }
}

#[Native]
function move(Point $point, int $x, int $y): void
{
    $point->x = $x;
    $point->y = $y;
}

function main(): void
{
    $point = Point::origin();
    move($point, 30, 40);
    echo $point->sum(); // 70
}
```

`Point::origin()` creates a point, `move()` updates that same point, and `sum()` reads the new coordinates. The class attribute covers both instance and static methods. Apply it once on the class.

## Native Functions and Static Methods

`move()` is a standalone Native Function. Even when a function takes and returns only scalars, TPC emits a direct call and skips the Zend function table. The global `main()` entry point initializes the Zend call stack. **Do not apply `#[Native]` to `main()`.**

- Call `move($point, 30, 40)` directly. Native functions have no Zend wrapper. Both `function_exists('move')` and `is_callable('move')` return `false`. You cannot invoke a native function via `call_user_func()`, convert it to a Zend closure or use it as a generator.
- Call static methods by class name or with `self::`. A native class with a PHP parent can also use `parent::`. Static methods have no `$this`. Dynamic method names and late static binding with `static::` are unsupported.
- Ordinary TypePHP functions can call native functions and methods directly. Mark a standalone function with `#[Native]` to restrict how it can be called. The class attribute does not extend to functions outside the class.

`#[Native]` lives in the root namespace and follows the resolution rules for [compile-time attributes](compile-time-attributes.md). It applies to named classes, named functions and enums. Anonymous classes, interfaces and traits cannot carry it.

## Using C++ Native Classes

Suppose a library provides a `Label` class and a native function called `labelFits()`, both implemented in C++. Here is the PHP call site. See [C++ Interoperability](cxx.md) for all three files and the build command.

```php
$label = new Label();
echo $label->length(), "\n";  // 7
echo Label::maxBytes(), "\n"; // 16
var_dump(labelFits($label));  // bool(true)
```

Check the library's `.stub.php` to see which operations a class supports.

| Declaration | Method implementation | Object rules |
|---|---|---|
| `#[Native]` class in `.php` | PHP | Ordinary native class |
| Native class in `.stub.php` with no C++ fields or base | C++ | Ordinary native class with the usual inheritance and cloning rules |
| Native class in `.stub.php` with a `#[CxxType]` field or `#[CxxExtends]` | C++ | C++ native class, implicitly `final`, no `clone` |

In `.stub.php`, both `#[CxxInclude]` and `#[CxxExtends]` imply `#[Native]`. A class with only `#[CxxInclude]` follows ordinary native class rules. C++ native classes follow the usual native rules for ordinary properties, identity, parameters, return values and garbage collection. Keep these restrictions in mind.

- PHP cannot access `#[CxxType]` fields, even public ones. For example, call `length()` to read the label's length. `#[CxxExtends]` can name one C++ base. Its members are not automatically exposed to PHP, and it creates no PHP `instanceof` relationship.
- C++ native classes cannot declare `__clone()`, extend a PHP class or have PHP subclasses. They also disallow `abstract`, `implements` and traits. The examples below involving cloning, PHP inheritance and interfaces apply to ordinary native classes.

## Performance Model

The hot path of a native class has deterministic cost:

- The object variable is a native pointer;
- `$a = $b` only copies the pointer, not the object;
- Property reads/writes are C++ field accesses at fixed offsets, without property name lookup;
- Instance methods use the C++ object directly. Static methods need no instance.
- Resolved method calls do not go through `zend_call_function()`;
- visibility, types, and Interface contracts are checked at compile time wherever possible;
- No dynamic boxing, Reflection, or hidden ZendVM fallback.

Native classes are suitable for large numbers of small objects, object graphs, computational models, and high-frequency property access. When Reflection, dynamic properties, serialization, or handing objects to ordinary PHP extensions are needed, continue to use ordinary classes.

## Property Declaration and Default Values

Every instance property visible to PHP needs an explicit type.

```php
#[Native]
final class RequestContext
{
    public bool $ready = false;
    public int $status = 0;
    public float $elapsed = 0.0;
    public string $method = '';
    public array $headers = [];
    public object $request;
    public Stream $body;
    public mixed $metadata = null;
}
```

Properties without a written default value use a deterministic zero value, rather than the uninitialized state of PHP typed properties:

| Property type | Initial value |
|---|---|
| `bool` | `false` |
| `int` / `float` | `0` / `0.0` |
| `string` | empty string |
| `array` | empty array |
| `mixed` / `any` | `null` |
| Zend Object, Native Object | null pointer |
| `Stream` | empty resource state |

Supported types are bool, int, float, string, array, object, resolved ordinary classes, other Native Classes, Stream, mixed/any, valid non-Native union/nullable types, and BigInt, BigFloat, Decimal.

The following restrictions apply to Native Class instance properties.

- `Box`;
- `void`, `never`, `callable`, and other types that PHP property declarations themselves disallow;
- `readonly` properties and readonly classes.

### Fixed-width integers and floating-point fields

A native property can specify its storage width. For example, a file offset can exceed 4 GiB, so use `uint64` for the offset. If each read is smaller than 4 GiB, `uint32` can hold its length. Both properties participate in PHP arithmetic as `int` values.

| Property declaration | C++ field type | PHP expression type |
|---|---|---|
| `int8`, `int16`, `int32` | `int8_t`, `int16_t`, `int32_t` | `int` |
| `uint8`, `uint16`, `uint32` | `uint8_t`, `uint16_t`, `uint32_t` | `int` |
| `uint64` | `uint64_t` | `int` |
| `float32` | `float` | `float` |

> **Assigning or copying a number can lose information.** When writing to a fixed-width integer or `float32` property, TypePHP uses C++ conversion rules. Out-of-range values and precision loss may go unnoticed.
>
> - **Fixed-width integers** can overflow, lose high bits or change sign. For example, writing `256` to `uint8` stores `0`, and writing `-1` stores `255`.
> - **`float32`** can lose precision through rounding or overflow for large values. For example, writing `16777217.0` to `float32` can yield `16777216.0` when read back. Copying it to a higher-precision `float` cannot recover the original value.
>
> **You are responsible for ensuring that conversions are correct.** Check the range, sign and acceptable rounding error before writing a value, especially when storing a calculation result back into a property.

```php
<?php
#[Native]
final class FileRange
{
    public uint64 $offset = 0;

    public function __construct(public uint32 $length) {}

    public function endOffset(): int
    {
        return $this->offset + $this->length;
    }
}

function main(): void
{
    $range = new FileRange(512);
    $range->offset = 4294967296;
    var_dump($range->endOffset()); // int(4294967808)
}
```

`$offset` is declared directly and `$length` is a promoted constructor property. Both forms support fixed-width storage. Use `int` or `float` for ordinary parameters and return types, as in `endOffset(): int`. Fixed-width types are allowed only on Native properties (including promoted constructor properties), in [C++ Std containers](std-containers.md) and in [direct inline callbacks for container algorithms](std-containers.md#explicit-widths). Ordinary properties, regular function and method parameters and returns, `std::func` signatures and `std::thread()` entry points reject these types at compile time. Fixed-width properties cannot use nullable or composite types such as `?uint64` or `uint64|null`.

**Check the range of `uint64` values.** The C++ field can store 0 through 2⁶⁴ − 1, but PHP uses a signed 64-bit `int`. Only values from `0` through `PHP_INT_MAX` (`9223372036854775807`) round-trip as nonnegative PHP integers. For exact arithmetic on larger unsigned values in PHP, construct a [BigInt](math.md) from a decimal string, for example `std::bigInt('18446744073709551615')`.

Compound assignments on fixed-width integers use the same signed `int` arithmetic as ordinary expressions. Native instance properties, static properties and Std container elements convert the result back to the declared storage type only after computing it. For example, if the `uint64` property `$item->id` holds `7`, then `$item->id %= -3` stores `1`, just as `$item->id % -3` evaluates to `1`. Conversion on write can still truncate a value, overflow or change its sign.

### Containers on each instance

```php
#[Native]
class User
{
    public string $name;
    public std::vector<User> $friends;
    public std::map<string, int> $scores;
    public stdClass $profile;
    public std::vector<stdClass> $profiles;
}

function main(): void
{
    $user = new User();
    $friend = new User();
    $friend->name = 'Alice';
    $user->friends[] = $friend;
    $user->scores['math'] = 95;

    $user->profile = new stdClass();
    $user->profiles[] = $user->profile;
    echo $user->friends[0]->name; // Alice
}
```

Each user owns a separate list of friends and a score table. Vector, Map and OrderedMap start empty. Array initializes its declared dimensions. Write elements directly and use `clear()` to reset the container. You cannot replace the whole field or remove it with `unset`. Cloning copies each container and shares the objects inside it.

Keep Native Objects on statically typed paths. You can pass `$user->friends` to a function that declares a `std::vector<User>` parameter. Neither a friend nor the list can enter an array, Box, `mixed` value or dynamic call. Ordinary PHP objects such as the `stdClass` instances above can be stored in both fields and container elements.

### Static properties

Static properties are accessible only to TypePHP AOT code. ZendVM cannot read them. They can hold Std containers as well as scalars, arrays and objects.

```php
#[Native]
class Entry
{
    public int $id;
}

#[Native]
class Registry
{
    public static std::map<string, Entry> $items;
}

function populate(std::map<string, Entry> $items): void
{
    $entry = new Entry();
    $entry->id = 42;
    $items['one'] = $entry;
}

function main(): void
{
    populate(Registry::$items);
    var_dump(Registry::$items['one']->id); // int(42)
}
```

Local variables and native instance or static properties can own containers of native objects. Request shutdown clears static containers and allows storage reuse. Large containers can add per-request cleanup costs in PHP-FPM extension mode.

### Property References

Only properties explicitly declared as `any` may take a reference:

```php
#[Native]
class Holder
{
    public any $dynamic = null;
    public string $name = '';
}

$ref =& $holder->dynamic; // allowed
$ref =& $holder->name;    // compile error
```

Even though string, array, object, or mixed have a PHPX wrapper layer underneath, they cannot take a reference; dynamic code might write another type through the reference, breaking the fixed field constraint. Native Object variables themselves also cannot take a reference, because object variables already have shared identity semantics.

## Object Identity, null, and clone

Native Objects preserve the identity semantics commonly used with PHP objects:

```php
$a = new Point(1, 2);
$b = $a;
$b->x = 10;
echo $a->x; // 10

$copy = clone $a;
$copy->x = 99;
echo $a->x; // 10
```

`$a = $b` does not copy the entity; `clone` performs a shallow field copy and calls `__clone()` if present.

`unset($object)` and `$object = null` only clear the current variable slot; they do not clear the real object and do not affect other aliases. Calling a method on a null pointer throws an `Error`. `?NativeClass` uses a null pointer to represent null and supports the nullsafe `?->` on pure Native chains.

Conditional expressions only check whether the object pointer is non-null, and do not call `toBool()`:

```php
if ($point) {
    // only means $point is not null
}
```

`===` and `!==` compare object identity, and also support comparison with `null`. `==`, `!=`, size comparisons, arithmetic, and bitwise operations have no reliable Zend object semantics, so they produce compile errors; when value equality is needed, declare an explicit ordinary method.

### Non-null contracts

`Item` requires an object. `?Item` also accepts `null`. These rules apply to functions, instance methods and static methods, including C++ implementations declared in `.stub.php` files. A literal `null` passed to a non-null parameter fails at compile time. A null value discovered at runtime throws `Error`.

- A non-null object property can start with a null pointer, allowing an object graph to be built in stages. Explicitly assigning `null` later is a compile-time error. If a nullable variable, a call result or a container element evaluates to null, the assignment throws `Error` and leaves the previous value intact. This also applies to static properties.
- An override may widen a parameter from `Item` to `?Item` or narrow a return type from `?Item` to `Item`. Reversing either change is a compile-time error. Read-write properties must retain the parent declaration's nullability.

For calls from TypePHP into C++, `tpc` checks object arguments it cannot prove non-null before entering the external implementation, including constructor arguments. If a function or method declared to return `Item` returns `nullptr`, the caller immediately throws `Error`. Declare `?Item` in the stub if a null result is valid. These checks preserve the native pointer type. Direct calls between C++ implementations remain the provider’s responsibility.

## Parameters and Return Values

Native Objects can only be passed via an explicit Native Class type:

```php
function required(Point $point): Point
{
    return $point;
}

function optional(?Point $point): ?Point
{
    return $point;
}
```

`Point $point` is guaranteed non-null at function entry; only `?Point $point` allows null. Parameters are passed by pointer value; modifying the object is visible to the caller, while reassigning the local parameter does not replace the caller's variable slot.

The following signatures are not supported:

- Native Object parameters or return values using `&`;
- Native Object variadic parameters;
- unions or intersections containing a Native Class;
- carrying a Native Object with `mixed`, `object`, or Interface.

The compiler must resolve the target and the parameter must name the native class or a native base class. Ordinary TypePHP functions can declare these parameters and results as shown above. For typed callbacks with native objects, see `std::func` in [Generics](generics.md).

### Passing and Returning Containers

**Arguments share the container. A return gives the caller an independent container. Both preserve the identity of its objects.** These rules cover native functions, instance methods and static methods implemented in PHP or C++.

Here `put()` inserts an object into the caller's map and passes that map to the static method `get()`. The map returned by `snapshot()` still has one entry after the original is cleared. Updating the object in that entry also changes `$item`.

```php
<?php
#[Native]
class Item
{
    public int $value = 0;
}

#[Native]
function snapshot(std::map<string, Item> $items): std::map<string, Item>
{
    return $items;
}

#[Native]
class Catalog
{
    public function put(std::map<string, Item> $items, Item $item): Item
    {
        $items['user'] = $item;
        return self::get($items);
    }

    public static function get(std::map<string, Item> $items): Item
    {
        return $items['user'];
    }
}

function main(): void
{
    $items = std::map<string, Item>();
    $catalog = new Catalog();
    $item = new Item();
    $found = $catalog->put($items, $item);
    var_dump($found === $item); // bool(true)

    $copy = snapshot($items);
    $copy['user']->value = 42;
    $items->clear();
    var_dump(count($items), count($copy), $item->value);
    // int(0), int(1), int(42)
}
```

- **Parameters** use the full [generic type](generics.md). Omit PHP's `&`. The compiler passes a C++ reference, including through nested calls. The container kind, key type, element class and every fixed array dimension must match exactly.
- **Return types** must be explicit on a `#[Native]` function or a native class method. Assign the result to a local variable or pass it directly to a matching call. Returning a borrowed parameter or property copies the entries in O(n) time. The compiler can move a uniquely owned local dynamic container or reuse the result storage when forwarding another call. Neither operation clones objects.
- **Fixed arrays** can also use the caller’s result storage. For example, initialize `$grid = std::array<Item, 64>();` once at the top level of a function, fill its slots and use `return $grid;` in several branches. The compiler can eliminate the temporary array and the element-wise copy when the function owns the array exclusively, returns it directly at every subsequent return and has no local exception handler. The caller still allocates and initializes the result array.
- **Local variables** can receive new containers and function results inside branches and loops. Every assignment must match the full generic type. For example, `$items = snapshot($items)` replaces the old container only after the call succeeds. Direct assignment and parameter passing share the whole container. The caller sees element changes. Rebinding or unsetting a parameter affects only that parameter.
- **Calling `unset($items)`** releases this binding. Releasing the last owner frees the storage and removes the GC root. The collector reclaims objects when they become unreachable. If the initialization branch never ran or the variable was unset, `isset($items)` returns `false`, `empty($items)` returns `true` and reading the container throws an `Error`. You can assign another container of the same type afterward.
- **Supported containers** include `std::vector<Item>`, `std::array<Item, [2]>`, `std::map<string, Item>` and `std::orderedMap<string, Item>`. The arrays underlying `std::list` and `std::dict` cannot hold native objects.
- **Compile-time errors** include storing these containers in globals, static locals, ordinary PHP object properties, arrays or Boxes. The compiler also rejects `$items->toAny()` and `std::any($items)`. Share the container through a typed parameter.

## Inheritance, Trait, and Interface

Ordinary native classes support single inheritance, abstract classes, abstract methods, final, and method overriding. Both the parent and child classes must explicitly declare `#[Native]`; native classes and ordinary ZendVM classes cannot inherit from each other:

```php
#[Native]
abstract class Shape
{
    abstract public function area(): float;
}

#[Native]
final class Rectangle extends Shape
{
    public float $width = 0.0;
    public float $height = 0.0;

    public function area(): float
    {
        return $this->width * $this->height;
    }
}
```

When a call needs dynamic dispatch, TypePHP uses C++ virtual methods to select the implementation. Native classes follow PHP naming rules and cannot overload a method by parameter signature.

Trait injects properties, constants, methods, and Property Hook AST into the native class at compile time, which are then compiled like the class's own members.

Interface itself is still an ordinary PHP Interface and is registered with ZendVM. A native class can `implements` an Interface, and the compiler checks the method, signature, and Property Hook contracts, but this relationship only exists at compile time:

```php
#[Native]
class NativeCounter implements Countable
{
    public function count(): int
    {
        return 1;
    }
}

$counter = new NativeCounter();
echo count($counter); // directly calls NativeCounter::count()
```

A Native Object cannot be assigned or passed as an Interface type, and ZendVM's Reflection cannot see this implementation relationship. When polymorphic parameter passing is needed, use a common Native base class; when implementation reuse is needed, use a Trait.

## Iterator and ArrayAccess

Implementing `Iterator` or `IteratorAggregate` makes the class directly usable in `foreach`. TypePHP converts the loop into corresponding method calls at compile time:

```php
#[Native]
class RangeIterator implements Iterator
{
    public int $position = 0;
    public int $limit = 0;

    public function __construct(int $limit) { $this->limit = $limit; }
    public function rewind(): void { $this->position = 0; }
    public function valid(): bool { return $this->position < $this->limit; }
    public function current(): int { return $this->position; }
    public function key(): int { return $this->position; }
    public function next(): void { $this->position++; }
}

foreach (new RangeIterator(3) as $value) {
    echo $value;
}
```

Native Objects that do not implement Iterator/IteratorAggregate cannot be `foreach`-ed; TypePHP does not enumerate public properties like ordinary PHP objects. Reference iteration is also not supported.

After implementing `ArrayAccess`, reads, assignments, appends, `isset()`, `empty()`, `??`, and `unset()` map directly to `offsetGet/offsetSet/offsetExists/offsetUnset` calls. To avoid ambiguous reference and temporary value semantics, indirect modification of elements is not supported, for example:

```php
$bag['count']++;          // not supported
$bag['count'] += 1;       // not supported
$bag['nested']['x'] = 1;  // not supported
$ref =& $bag['value'];    // not supported
```

## Property Hook and Generator Attributes

Native Classes support direct get/set of PHP 8.4 Property Hooks. Hooks become resolved method calls at compile time and do not go through Zend property handlers. Indirect writes, compound writes, taking references, and using `isset()`/`empty()` on a hook are not supported.

Attributes that rely only on compile-time AST generation, such as Getter, Setter, Constructor, Printer, and Arrayable, can act on Native Classes; the generated results enter Native Calls like hand-written methods. The specific combination limitations still follow the respective attribute pages.

`readonly` is not supported. PHP readonly relies on Zend property initialization state and runtime property handlers, which differs from the fixed field model of native classes.

## Type Conversion and Language Integration

Native classes do not call PHPX's dynamic keyword conversion helpers. The class must actually declare the corresponding zero-argument method, and the return type must match exactly:

```php
#[Native]
class Result
{
    public int $value = 0;

    public function toArray(): array { return ['value' => $this->value]; }
    public function toInt(): int { return $this->value; }
    public function toBool(): bool { return $this->value !== 0; }
    public function toString(): string { return (string) $this->value; }
}

$result = new Result();
echo (string) $result;
$json = $result->jsonEncode(); // {"value":0}
```

Keyword methods such as `toArray()`, `toString()`, `toInt()`, `toFloat()`, and `toBool()` are supported. `__toString(): string` can serve as an alias for `toString()`; string casts, `strval()`, concatenation, and `echo` use the same rule. When the corresponding method is missing or the return type does not match, the compiler reports an error directly.

After implementing `Countable`, the single-argument `count($object)` maps to the resolved `count()` method call. `__invoke()` also supports resolved calls.

Native Objects support `jsonEncode(int $flags = 0, int $depth = 512): string`. The compiler generates named C++ encoders only for types reached from actual calls. Direct calls and Std containers holding objects of the same type share one encoder. A method declared by the class takes precedence.

Only public instance properties are encoded. They may contain other Native Objects and Std containers. Compilation fails if the compiler cannot determine the type of every field to encode. For cycles at runtime, use `JSON_THROW_ON_ERROR` to catch a `JsonException` or `JSON_PARTIAL_OUTPUT_ON_ERROR` to write `null` at the cyclic reference.

`json_encode($result)` still fails at compile time. To customize the fields or use PHP's `json_encode()`, implement `toArray()` and call `json_encode($result->toArray())`.

## Lifecycle and GC

Native Objects do not use Zend reference counting or `std::shared_ptr`. TypePHP/PHPX uses an independent tracing GC to track Native Object fields, local variables, TypePHP global/static slots, and Std containers of Native Objects, so objects can have circular references.

For the complete object layout, root frame, collection threshold, object resurrection, Fiber, and request shutdown flow, see [GC Mechanism: Tracing GC for Native Class Objects](gc.md#6-tracing-gc-for-native-class-objects).

The GC runs automatically and does not provide a collection interface that business code must call. `__destruct()` runs when an object becomes unreachable or at request shutdown, at most once per object; the inheritance chain runs from the most-derived class to the base class. Unlike PHP reference-counted objects, when the last variable leaves scope, immediate destruction is not guaranteed, and the destruction order among multiple unreachable objects is not guaranteed.

Therefore, do not rely on `unset($object)` to immediately close a file or commit a transaction. Resources that need deterministic timing should provide explicit `close()`, `commit()`, and similar methods, with `__destruct()` only as a final cleanup guarantee.

TypePHP globals and static locals can hold Native Objects; under ZTS they use request/thread-isolated native slots and are cleaned up at request shutdown. `$GLOBALS['name']` in the form of a literal or a compile-time evaluable string can map to the same slot; dynamic `$GLOBALS[$name]` does not support Native Objects.

## ZendVM Boundary and Unsupported Features

Native Objects have no zval representation. The compiler rejects them crossing the ZendVM boundary instead of silently boxing or degrading to ordinary objects. They cannot:

- be placed in an ordinary array, ordinary object property, mixed/object variable, or Box;
- be passed to unknown PHP/extension functions, dynamic methods, dynamic callables, or `call_user_func()`;
- be captured into a Zend Closure, or used as a parameter, local variable, return value, `this`, or `yield` value of a TypePHP Generator;
- use Reflection, WeakReference, serialize, or be passed directly to `json_encode()`;
- be accessed in `eval()` or dynamic PHP code;
- use variable method names `$object->$method()`, dynamic properties, or dynamic class creation;
- use runtime class introspection such as `get_class()`, `get_parent_class()`, `get_called_class()`.

The following dynamic magic methods are also not supported:

- `__call()`, `__callStatic()`;
- `__get()`, `__set()`, `__isset()`, `__unset()`;
- `__sleep()`, `__wakeup()`, `__serialize()`, `__unserialize()`;
- `__set_state()`, `__debugInfo()`.

All these limitations report a FatalError at compile time. If the business needs these capabilities, use an ordinary class; do not treat native classes as an unconditional replacement for ordinary PHP objects.

## Selection Recommendations

Prefer ordinary classes; only convert clearly-bounded internal data structures to `#[Native]` when performance analysis confirms that object layout, property lookup, or dynamic dispatch is a hotspot.

Code suitable for native classes usually has the following characteristics:

- Objects only flow within TypePHP static code;
- Classes and call targets can be determined at compile time;
- Property reads/writes or method calls are very frequent;
- No reliance on Reflection, serialization, dynamic calls, and PHP extension object interfaces;
- Acceptable destruction timing of the tracing GC.

Whenever an object needs to enter PHP frameworks, extension functions, or dynamic APIs, an ordinary class is usually the more reliable choice.
