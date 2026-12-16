# Std Containers

Use [generic syntax](generics.md) for the four C++ containers. Ordinary Std containers share a PHPX Box across calls and returns. Containers of Native Objects have separate [ownership rules](native-class.md). For PHP array semantics, see [Typed PHP Arrays](typed-arrays.md).

### Four Std Containers

| Container | C++ type | TypePHP expression | Description |
|------|---------|-----------|------|
| Fixed-length array | `php::StdArray<T, N>` | `std::array<T, N>()` | Compile-time fixed size, allocated on the heap via Box |
| Dynamic array | `php::StdVector<T>` | `std::vector<T>()` | `std::vector` wrapper, allocated on the heap |
| Ordered map | `php::StdOrderedMap<K, V>` | `std::orderedMap<K, V>()` | `std::map`, string keys use `zend_binary_strcmp` |
| Hash map | `php::StdMap<K, V>` | `std::map<K, V>()` | `std::unordered_map`, string keys use `zend_string_hash_val` |

### Internal Implementation

The following C++ example shows the Box and the container reference for a local vector.

```cpp
php::Var v = php::Var(new php::StdContainerBox<php::StdVector<php::Int>>(typeId));
auto &v_ref = v.toBox<php::StdContainerBox<php::StdVector<php::Int>>>()->container;
```

- **`php::Var v`** — Box resource handle, owns the container and can be passed across functions
- **`auto &v_ref`** — container body reference; all read/write operations go through this reference

### Value Type Parameters

Write element types inside angle brackets. When recovering a Box with a [keyword method](keyword-method.md), pass a type descriptor such as `Type::Int` or `User::class`.

| Type symbol | Mapped type | C++ storage |
|---------|---------|----------|
| `int` | `php::Int` | `php::Int` |
| `float` | `php::Float` | `php::Float` |
| `bool` | `php::Bool` | `php::Bool` |
| `bigint` | `php::BigInt` | `php::Var` |
| `bigfloat` | `php::BigFloat` | `php::Var` |
| `decimal` | `php::Decimal` | `php::Var` |
| `string` | `php::Str` | `php::Str` |
| `array` | `php::Array` | `php::Array` |
| `object` | `php::Object` | `php::Object` |
| `any` | `php::Var` | `php::Var` |
| `stream` | `php::Stream` | `php::Var` |
| `ClassName` | `php::Object` (with class info) | `php::Object` |

> **Note**: `BigInt`, `BigFloat`, `Decimal`, and `Stream` use `php::Var` as their underlying storage. When writing, the compiler automatically performs type conversion via `php::toBigInt()`, `php::toBigFloat()`, and other functions; after reading, the corresponding universal methods (such as `->toString()`) can be called directly.

Map keys must be `int` or `string`.

### High-Precision Types and Stream Example

```php
declare(strict_types=1);

function main(): void
{
    // BigInt vector — int literals are automatically converted to BigInt when writing
    $bigVec = std::vector<bigint>();
    $bigVec[] = 99;
    $bigVec[] = std::bigInt("12345678901234567890");
    var_dump($bigVec[0]->toString());  // "99"

    // BigFloat map — int key, BigFloat value
    $bigMap = std::orderedMap<int, bigfloat>();
    $bigMap[0] = 3.14;
    $bigMap[1] = 2.71;
    var_dump($bigMap[0]->toString());

    // Decimal array — fixed-length Decimal array
    $decArray = std::array<decimal, 3>();
    $decArray[0] = 0.1;
    $decArray[1] = 0.2;
    var_dump($decArray[0]->toString());  // "0.1"

    // Stream vector — holds multiple stream resources
    $streamVec = std::vector<stream>();
    $fp = fopen('php://memory', 'w+');
    $fp->write('hello');
    $fp->seek(0);
    $streamVec[] = $fp;
    var_dump($streamVec[0]->read(5));
    $streamVec[0]->close();
}
```

The generated C++ code uses `StdVector<php::Var>` and other Var types for storage, with the compiler automatically inserting type conversion when writing:

```cpp
php::Var bigVec = php::Var(new php::StdContainerBox<php::StdVector<php::Var>>(1));
auto &bigVec_ref = bigVec.toBox<php::StdContainerBox<php::StdVector<php::Var>>>()->container;
bigVec_ref.push_back(php::toBigInt(99L));                         // int → BigInt
bigVec_ref.push_back(php::BigInt::newInstance(get_str(0)));
php::BigInt::toString(bigVec_ref.offsetGet(php::toInt(0L)));       // call a universal method
```

---

## 1. StdVector — Dynamic Array

Based on `std::vector<T>`, supports dynamic appending and random access.

```php
declare(strict_types=1);

function main(): void {
    // create an empty int vector
    $v = std::vector<int>();

    // push_back appends
    $v[] = 10;
    $v[] = 20;
    $v[] = 30;

    // random access
    echo $v[0];  // 10
    echo $v[1];  // 20

    // compound assignment
    $v[1] += 5;
    echo $v[1];  // 25

    // get the size
    echo count($v);  // 3

    // foreach iteration
    foreach ($v as $val) {
        echo $val;
    }
}
```

Generated C++ code:

```cpp
php::Var v = php::Var(new php::StdContainerBox<php::StdVector<php::Int>>(1));
auto &v_ref = v.toBox<php::StdContainerBox<php::StdVector<php::Int>>>()->container;
v_ref.push_back(php::toInt(10L));
v_ref.push_back(php::toInt(20L));
v_ref.push_back(php::toInt(30L));
php::echo(v_ref.offsetGet(php::toInt(0L)));
v_ref.offsetGet(php::toInt(1L)) += php::toInt(5L);
php::echo(php::toInt(v_ref.size()));
```

**Specifying an initial size**:

```php
$v = std::vector<int>(100);
```

Generated C++ code:

```cpp
php::Var v = php::Var(new php::StdContainerBox<php::StdVector<php::Int>>(1, 100));
auto &v_ref = v.toBox<php::StdContainerBox<php::StdVector<php::Int>>>()->container;
```

### StdVector Method Quick Reference

| Operation | PHP | Generated C++ |
|------|-----|-----------|
| Append | `$v[] = $x` | `v_ref.push_back(x)` |
| Read | `$v[$i]` | `v_ref.offsetGet(i)` |
| Write | `$v[$i] = $x` | `v_ref.offsetSet(i, x)` |
| Compound assignment | `$v[$i] += $x` | `v_ref.offsetGet(i) += x` |
| Size | `count($v)` | `v_ref.size()` |
| Iteration | `foreach ($v as $val)` | `for (auto it = v_ref.begin(); ...)` |
| Delete | `unset($v[$i])` | `v_ref.offsetUnset(i)` → reset to `T{}` |

> **Note**: `unset` resets the element to `T{}` (zero value) and does not shrink the array size.

---

## 2. StdArray — Fixed-Length Array

Based on `std::array<T, N>`, size determined at compile time, allocated on the heap via `StdContainerBox`, with bounds checking support.

```php
declare(strict_types=1);

function main(): void {
    // create a fixed-length int array of size 5
    $a = std::array<int, 5>();

    // indexed writes
    $a[0] = 42;
    $a[1] = 100;
    $a[4] = 999;

    // indexed read
    echo $a[0];  // 42

    // out-of-bounds access: constant indexes are checked at compile time, variable indexes at runtime
    // $a[5] = 10;  // ❌ compile error: index out of bounds (0..4)

    // fill
    for ($i = 0; $i < count($a); ++$i) {
        $a[$i] = 7;
    }

    // foreach iteration
    foreach ($a as $val) {
        echo $val;
    }
}
```

Generated C++ code:

```cpp
php::Var a = php::Var(new php::StdContainerBox<php::StdArray<php::Int, 5>>(1));
auto &a_ref = a.toBox<php::StdContainerBox<php::StdArray<php::Int, 5>>>()->container;
a_ref[php::safeIndex(php::toInt(0L), 5)] = php::toInt(42L);
a_ref.offsetSet(php::toInt(1L), php::toInt(100L));
a_ref.offsetSet(php::toInt(4L), php::toInt(999L));
```

### Bounds Checking

- **Compile time**: when an integer literal is used as the index, the compiler validates `0 <= index < N`
- **Runtime**: variable indexes call `safeIndex()` via `offsetGet`/`offsetSet`; out-of-bounds throws an error

### Multidimensional fixed arrays

Dimensions run from outermost to innermost. `[4, 5]` means four rows and five columns. The dimensions form part of the type.

```php
// a 4×5 two-dimensional int array
$matrix = std::array<int, [4, 5]>();

// access: $matrix[row][col]
$matrix[0][0] = 1;
echo $matrix[2][3];

// fill a nested array
for ($i = 0; $i < 5; ++$i) {
    $matrix[0][$i] = 0;
}
```

Generated C++ type:

```cpp
php::Var matrix = php::Var(new php::StdContainerBox<php::StdArray<php::StdArray<php::Int, 5>, 4>>(1));
auto &matrix_ref = matrix.toBox<php::StdContainerBox<php::StdArray<php::StdArray<php::Int, 5>, 4>>>()->container;
matrix_ref[0L][0L] = php::toInt(1L);
```

### Memory Allocation

An ordinary fixed array lives inside its Box. Calls and returns share this storage without copying individual elements.

### StdArray Method Quick Reference

| Operation | PHP | Generated C++ |
|------|-----|-----------|
| Read | `$a[$i]` | `a_ref.offsetGet(i)` (runtime bounds check) |
| Write | `$a[$i] = $x` | `a_ref.offsetSet(i, x)` |
| Literal index | `$a[3]` | `a_ref[3L]` (compile-time bounds check) |
| Size | `count($a)` | `a_ref.size()` |
| Iteration | `foreach ($a as $val)` | `for (auto it = a_ref.begin(); ...)` |
| Delete | `unset($a[$i])` | `a_ref.offsetUnset(i)` → reset to `T{}` |

---

## 3. StdOrderedMap — Ordered Map

Based on `std::map<K, T>`, keys stored in sorted order. String keys are compared using `zend_binary_strcmp`.

```php
declare(strict_types=1);

function main(): void {
    // create a string → int map
    $m = std::orderedMap<string, int>();

    // writes
    $m["alpha"] = 100;
    $m["beta"] = 200;

    // read
    echo $m["alpha"];  // 100

    // compound assignment
    $m["alpha"] += 10;
    echo $m["alpha"];  // 110

    // check size
    echo count($m);  // 2

    // foreach iteration (in key order)
    foreach ($m as $key => $val) {
        echo $key . "=" . $val;
    }
    // output: alpha=110beta=200

    // delete
    unset($m["beta"]);
}
```

Generated C++ code:

```cpp
php::Var m = php::Var(new php::StdContainerBox<php::StdOrderedMap<php::Str, php::Int>>(1));
auto &m_ref = m.toBox<php::StdContainerBox<php::StdOrderedMap<php::Str, php::Int>>>()->container;
m_ref.offsetSet(php::Str("alpha"), php::toInt(100L));
m_ref.offsetSet(php::Str("beta"), php::toInt(200L));
php::echo(m_ref.offsetGet(php::Str("alpha")));
m_ref.offsetGet(php::Str("alpha")) += php::toInt(10L);
```

### Read Behavior Difference

- `$v = $map[$k]` reads an existing key. A missing key raises `Error`.
- `$map[$k] = $v` updates an existing entry or inserts a new one.

### StdOrderedMap Method Quick Reference

| Operation | PHP | Generated C++ |
|------|-----|-----------|
| Write | `$m[$k] = $v` | `m_ref.offsetSet(k, v)` |
| Read | `$m[$k]` | `m_ref.offsetGet(k)` (throws if not present) |
| Compound assignment | `$m[$k] += $v` | `m_ref.offsetGet(k) += v` |
| Size | `count($m)` | `m_ref.size()` |
| Iteration | `foreach ($m as $k => $v)` | `for (auto it = m_ref.begin(); ...)` |
| Delete | `unset($m[$k])` | `m_ref.offsetUnset(k)` → real delete (`erase`) |

---

## 4. StdMap — Hash Map

Based on `std::unordered_map<K, T>`, string keys use `zend_string_hash_val` hashing and `zend_string_equals` comparison. The interface is consistent with `StdOrderedMap`.

```php
declare(strict_types=1);

class User
{
    public function __construct(public int $id) {}
}

function main(): void {
    // create an int → User hash map
    $u = std::map<int, User>();

    $u[1] = new User(1);
    $u[2] = new User(2);

    echo $u[1]->id;   // 1
    echo count($u);   // 2

    unset($u[2]);
}
```

Generated C++ code:

```cpp
php::Var u = php::Var(new php::StdContainerBox<php::StdMap<php::Int, php::Object>>(1));
auto &u_ref = u.toBox<php::StdContainerBox<php::StdMap<php::Int, php::Object>>>()->container;
u_ref.offsetSet(php::toInt(1L), user1);
u_ref.offsetSet(php::toInt(2L), user2);
```

### StdOrderedMap vs StdMap

| Feature | StdOrderedMap | StdMap |
|------|--------|-----------------|
| Underlying | `std::map` (red-black tree) | `std::unordered_map` (hash table) |
| Iteration order | Sorted by key | No order guarantee |
| Lookup performance | O(log n) | O(1) average |
| String key comparison | `zend_binary_strcmp` | `zend_string_hash_val` + `zend_string_equals` |
| Deletion in foreach | ❌ forbidden | ❌ forbidden |

---

## 5. Parameters, returns and type recovery

Declare ordinary Std container parameters using generic types. On entry, the function checks the Box and obtains a reference to the underlying container. Element changes are visible to the caller without `&`.

### Named functions and methods

```php
function vector_append(std::vector<int> $values): std::vector<int>
{
    $values[] = 42;
    return $values;
}

function main(): void
{
    $values = std::vector<int>();
    $result = vector_append($values);
    $result[] = 7;
    var_dump($values[0], $values[1]); // int(42), int(7)
}
```

Match the container kind, key and element types and all fixed dimensions when passing or returning a container. An override or interface implementation retaining a generic parameter must preserve its type. A vector’s initial length is independent of its type.

Use `$copy = std::vector<int>($result);` to create an independent copy. For two existing containers of the same type, `$dst = $src;` copies the contents into the destination and retains its Box. See [Generic Syntax](generics.md) for importing arrays, copying containers and recovering Boxes.

### Working Mechanism

```mermaid
sequenceDiagram
    participant Caller as Caller
    participant Runtime as phpx runtime
    participant Callee as Callee

    Caller->>Runtime: $vector (Box resource, containing container reference + typeId)
    Caller->>Callee: function call (passes php::Var Box handle)

    Callee->>Runtime: $source->toStdVector(type)
    Runtime->>Runtime: php::toStdContainer<T>(var, typeId) extracts the Box
    Runtime->>Runtime: validate whether type_id matches
    Runtime-->>Callee: return the container reference T&

    Note over Callee: directly read/write the original container, zero copy
```

1. **Caller**: passes the std container variable to the callee — the compiler directly passes the `php::Var` Box handle
2. **Callee**: uses `$source->toStd*(type)` to extract the container reference and performs runtime type validation
3. After validation passes, the container reference is returned directly — **reuse existing storage**

### Usage Example

```php
declare(strict_types=1);

// callee: receives the container and modifies it
function vector_update($source): void
{
    $v = $source->toStdVector(Type::Int);
    // $v is now a reference to the caller's vector; modifications are reflected in the original container
    var_dump($v[1]);
    $v[2] = 9;
}

function main(): void {
    $vector = std::vector<int>(3);
    $vector[0] = 1;
    $vector[1] = 7;
    $vector[2] = 3;

    vector_update($vector);   // passes the Box handle, internally references the original container
    var_dump($vector[2]);     // 9 — the modification has taken effect
}
```

Output:

```text
int(7)
int(9)
```

Generated C++ code:

```cpp
// vector_update
void php_vector_update(php::Var source) {
    php::Var v = php::copyValue(source);
    auto &v_ref = php::toStdContainer<php::StdVector<php::Int>>(v, 1);
    php::var_dump(v_ref.offsetGet(php::toInt(1L)));
    v_ref.offsetSet(php::toInt(2L), php::toInt(9L));
}

// main
php::Var vector = php::Var(new php::StdContainerBox<php::StdVector<php::Int>>(1, 3));
auto &vector_ref = vector.toBox<php::StdContainerBox<php::StdVector<php::Int>>>()->container;
vector_ref.offsetSet(php::toInt(0L), php::toInt(1L));
vector_ref.offsetSet(php::toInt(1L), php::toInt(7L));
vector_ref.offsetSet(php::toInt(2L), php::toInt(3L));
php_vector_update(vector);                                          // passes the Box handle
php::var_dump(vector_ref.offsetGet(php::toInt(2L)));                // 9
```

### Runtime Type Validation

Type IDs are assigned at compile time and validated at runtime. A type mismatch throws a `TypeError`:

```php
function process_float_array($source): void
{
    // expects a float array
    $array = $source->toStdArray(Type::Float, 3);
}

function main(): void {
    $array = std::array<int, 3>();  // actually an int array

    try {
        process_float_array($array);
    } catch (TypeError $e) {
        echo $e->getMessage();  // "std container type mismatch"
    }
}
```

---

## 6. Limitations

1. **Top-level scope declaration**: the C++ Std containers on this page and their Box recovery methods can only be declared at the top-level scope of a function, not in nested blocks such as `if`/`for`/`while`
2. **Cannot be reassigned**: once a variable is declared as a certain std container type, it cannot be reassigned to a container of a different type
3. **Nested access not supported (non-Array types)**: `$vec[a][b]` is only supported by StdArray; StdVector/StdOrderedMap/StdMap do not support it
4. **Cannot delete in foreach**: when StdOrderedMap/StdMap are in a foreach loop, their elements cannot be `unset`
5. Map keys must be `int` or `string`.
6. **unset semantic difference**: for StdVector/StdArray, `unset` on an element resets it to the zero value (`T{}`) without changing the container size; for StdOrderedMap/StdMap, `unset` on an element is a real delete (`erase`), which shrinks the container size, and reading that key afterwards throws an exception
7. **Cannot be passed as a reference parameter**: std container variables cannot be passed via the `&$var` reference form
8. Ordinary Std container parameters disallow defaults, variadics and constructor promotion. A parameter cannot be rebound to another Box. Use `toStd*()` to recover a matching Box into a local. Prefer direct named calls because dynamic calls may convert container arguments to ordinary arrays.
