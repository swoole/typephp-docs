# 原生类与原生函数

用 `#[Native]` 声明一个类，TypePHP 就会为它生成布局固定的 C++ 对象。你仍然可以用 `new` 创建对象，用 `->` 访问属性和实例方法，用 `::` 调用静态方法。给具名函数加上同一个注解，就能让编译器直接调用这个函数。

类和函数都可以用 PHP 或 C++ 实现。调用方只需要知道公开的类型和方法签名。原生类不注册到 ZendVM，也没有动态属性表或 Reflection 元数据。需要把对象交给 PHP 扩展时，可以先提取扩展需要的字符串、数字或数组。

`#[Native]` 也可标记[原生枚举](native-enum.md)。枚举项按值传递，原生类实例保留对象身份。

## 第一个原生类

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

`Point::origin()` 创建一个点，`move()` 修改同一个点，`sum()` 读到修改后的坐标。类上的 `#[Native]` 已覆盖实例方法和静态方法，方法上无需重复标注。

## 原生函数与静态方法

`move()` 是独立的原生函数（Native Function）。即使参数和返回值都是标量，TPC 也会为它生成直接调用，省去 Zend 函数表查找。全局入口 `main()` 负责初始化 Zend 调用栈，**不能标注 `#[Native]`**。

- 直接写 `move($point, 30, 40)`。原生函数没有 Zend 包装函数，`function_exists('move')` 和 `is_callable('move')` 都返回 `false`。不能通过 `call_user_func()` 调用，也不能把它转换成 Zend 闭包或写成生成器。
- 静态方法可以通过类名或 `self::` 调用。有 PHP 原生父类时还可以用 `parent::`。静态方法没有 `$this`，不支持 `static::` 延迟静态绑定或动态方法名。
- 普通 TypePHP 函数也能直接调用原生函数和方法。类的注解不会自动作用于类外的函数。

`#[Native]` 位于根命名空间，遵循[编译期注解](compile-time-attributes.md)的名称解析规则。可标注具名类、具名函数和枚举，不能标注匿名类、接口或 Trait。

## 使用 C++ 原生类

假设库提供了一个用 C++ 实现的 `Label` 类和一个原生函数 `labelFits()`。PHP 端可以直接写下面的代码。完整的三个文件和编译命令见 [C++ 互操作性](cxx.md)。

```php
$label = new Label();
echo $label->length(), "\n";  // 7
echo Label::maxBytes(), "\n"; // 16
var_dump(labelFits($label));  // bool(true)
```

查看库的 `.stub.php` 就能分辨类支持哪些操作。

| 声明 | 方法实现 | 对象规则 |
|---|---|---|
| `.php` 中的 `#[Native]` 类 | PHP | 普通原生类 |
| `.stub.php` 中的原生类，只有普通属性且没有 C++ 基类 | C++ | 普通原生类，沿用继承和克隆规则 |
| `.stub.php` 中的原生类，有 `#[CxxType]` 字段或 `#[CxxExtends]` | C++ | C++ 原生类，隐式 `final`，禁止 `clone` |

在 `.stub.php` 中，`#[CxxInclude]` 和 `#[CxxExtends]` 都隐含 `#[Native]`。仅使用 `#[CxxInclude]` 时，类仍是普通原生类。C++ 原生类的普通属性、对象身份、参数、返回值和 GC 规则与普通原生类相同。调用者需要注意以下限制。

- PHP 看不到 `#[CxxType]` 字段，即使字段写了 `public`。例如，读取标签长度应调用 `length()`。`#[CxxExtends]` 可以指定一个 C++ 基类，基类成员不会自动暴露给 PHP，也不建立 PHP 的 `instanceof` 关系。
- C++ 原生类不能声明 `__clone()`，不能继承 PHP 类，也不能被 PHP 类继承，也不支持 `abstract`、`implements` 或 Trait。下文的克隆、PHP 继承和接口示例适用于普通原生类。

## 性能模型

原生类的热路径具有确定成本：

- 对象变量是一个原生指针；
- `$a = $b` 只复制指针，不复制对象；
- 属性读写是固定偏移的 C++ 字段访问，不查属性名称；
- 实例方法直接在 C++ 对象上调用，静态方法无需对象实例；
- 确定方法调用不经过 `zend_call_function()`；
- visibility、类型和 Interface 契约尽可能在编译期检查；
- 没有动态装箱、Reflection 和隐藏的 ZendVM fallback。

原生类适合大量小对象、对象图、计算模型和高频属性访问。需要 Reflection、动态属性、序列化或把对象交给普通 PHP 扩展时，应继续使用普通 class。

## 属性声明与默认值

每个 PHP 可见的实例属性都必须显式声明类型。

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

未写默认值的属性使用确定零值，而不是 PHP typed property 的未初始化状态：

| 属性类型 | 初始值 |
|---|---|
| `bool` | `false` |
| `int` / `float` | `0` / `0.0` |
| `string` | 空字符串 |
| `array` | 空数组 |
| `mixed` / `any` | `null` |
| Zend Object、Native Object | 空指针 |
| `Stream` | 空 resource 状态 |

支持 bool、int、float、string、array、object、确定的普通 class、其他 Native Class、Stream、mixed/any、合法的非 Native union/nullable 类型，以及 BigInt、BigFloat、Decimal。

以下限制适用于原生类的实例属性。

- `Box`；
- PHP 属性声明本身不允许的 `void`、`never`、`callable` 等类型；
- `readonly` 属性和 readonly class。

### 定宽整数与浮点数

原生类可以为属性指定存储位宽。例如，文件偏移量可能超过 4 GiB，适合用 `uint64` 保存。每次读取的长度如果小于 4 GiB，可以用 `uint32`。这两个属性在 PHP 中都按 `int` 参与计算。

| 属性声明 | C++ 字段类型 | PHP 表达式类型 |
|---|---|---|
| `int8`, `int16`, `int32` | `int8_t`, `int16_t`, `int32_t` | `int` |
| `uint8`, `uint16`, `uint32` | `uint8_t`, `uint16_t`, `uint32_t` | `int` |
| `uint64` | `uint64_t` | `int` |
| `float32` | `float` | `float` |

> **赋值或复制数值时可能丢失信息。** 将数值写入定宽整数或 `float32` 属性时，TypePHP 按 C++ 的类型转换规则存储，超出范围或丢失精度时不一定会报错。
>
> - **定宽整数**可能发生溢出、截断或符号丢失。例如，将 `256` 写入 `uint8` 会得到 `0`，将 `-1` 写入 `uint8` 会得到 `255`。
> - **`float32`** 可能因舍入而丢失精度，数值过大时还可能溢出。例如，`16777217.0` 写入 `float32` 后可能读回 `16777216.0`。再复制到更高精度的 `float` 也无法恢复原值。
>
> **开发者必须自行保证数值转换的正确性。** 写入前请检查数值范围、正负号和允许的精度误差，尤其是在将计算结果写回属性时。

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

`$offset` 是直接声明的属性，`$length` 是通过构造函数提升的属性。两种写法都支持定宽存储。普通方法的参数和返回值仍写 `int` 或 `float`，如上面的 `endOffset(): int`。定宽类型只允许用于原生类属性（包括构造函数提升的属性）、[C++ Std 容器](std-containers.md)和[容器算法的直接内联闭包](std-containers.md#显式指定位宽)。普通类属性、常规函数和方法的独立参数及返回值、`std::func` 签名、`std::thread()` 入口均禁止使用定宽类型。定宽属性不能写成 `?uint64`、`uint64|null` 等可空或复合类型。

**`uint64` 的取值边界**需要特别注意。C++ 字段可以存储 0 到 2⁶⁴ − 1，但 PHP 的 `int` 是有符号的 64 位整数。能以非负整数写入并原样读回的范围是 `0` 到 `PHP_INT_MAX`（`9223372036854775807`）。若要在 PHP 中精确计算更大的无符号值，可以从十进制字符串构造 [BigInt](math.md)，例如 `std::bigInt('18446744073709551615')`。

定宽整数的复合赋值与普通表达式使用相同的有符号 `int` 运算。原生类的实例属性、静态属性和 Std 容器元素都会先按 `int` 计算，再将结果转换为声明的存储类型。例如，`uint64` 属性 `$item->id` 的值为 `7` 时，执行 `$item->id %= -3` 得到 `1`，与 `$item->id % -3` 相同。写回时仍可能发生截断、溢出或符号变化。

### 实例中的容器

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

每个用户都有自己的好友列表和成绩表。Vector、Map 和 OrderedMap 创建时为空，Array 按声明的维度初始化。直接写入元素即可。可以用 `clear()` 清空容器，不能用赋值或 `unset` 替换、删除整个属性。克隆对象会复制容器，容器中的对象仍然共享。

`User` 是原生对象，必须留在类型明确的路径里。可以把 `$user->friends` 传给参数类型为 `std::vector<User>` 的函数。不能把好友或整个好友列表放进 PHP 数组、Box、`mixed` 或交给动态调用。普通 PHP 对象可以作为原生类的属性或容器元素，例子中的 `stdClass` 就是普通 PHP 对象。

### 静态属性

静态属性只供 TypePHP AOT 代码访问，ZendVM 无法读取。除标量、数组和对象等类型外，静态属性也可以持有 Std 容器。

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

持有原生对象的 Std 容器可由局部变量、原生类实例属性或静态属性持有。请求结束时清空静态容器，底层存储可复用。PHP-FPM 扩展模式下，大容器的逐请求清理有成本。

### 属性引用

只有显式声明为 `any` 的属性允许取引用：

```php
#[Native]
class Holder
{
    public any $dynamic = null;
    public string $name = '';
}

$ref =& $holder->dynamic; // 允许
$ref =& $holder->name;    // 编译错误
```

即使 string、array、object 或 mixed 在底层具有 PHPX 包装层，也不能取引用；动态代码可能通过引用写入另一种类型，破坏固定字段约束。Native Object 变量本身同样不能取引用，因为对象变量已经具有共享身份语义。

## 对象身份、null 与 clone

Native Object 保留 PHP 对象常用的身份语义：

```php
$a = new Point(1, 2);
$b = $a;
$b->x = 10;
echo $a->x; // 10

$copy = clone $a;
$copy->x = 99;
echo $a->x; // 10
```

`$a = $b` 不复制实体；`clone` 才执行字段浅复制，并在存在时调用 `__clone()`。

`unset($object)` 和 `$object = null` 只清空当前变量槽，不会清空真实对象，也不影响其他别名。对空指针调用方法会抛出 `Error`。`?NativeClass` 使用空指针表示 null，并支持纯 Native 链上的 nullsafe `?->`。

条件表达式只判断对象指针是否非空，不调用 `toBool()`：

```php
if ($point) {
    // 只表示 $point 不是 null
}
```

`===` 和 `!==` 比较对象身份，也支持与 `null` 比较。`==`、`!=`、大小比较、算术和位运算没有可靠的 Zend 对象语义，因此会产生编译错误；需要值相等时应声明明确的普通方法。

### 非空约束

`Item` 表示必须提供对象，`?Item` 允许 `null`。同一规则适用于函数、实例方法和静态方法，包括通过 `.stub.php` 声明、由 C++ 实现的调用。传入空值时，直接写出的 `null` 在编译期就会被拒绝，只有运行时才能确定的空值会触发 `Error`。

- 非空对象属性在构造时仍可有空指针初值，方便分步建立对象关系。后续直接写入 `null` 会编译报错。若可空变量、函数返回值或容器元素在运行时为空，赋值会抛出 `Error`，属性保留原值。静态属性也遵守这一规则。
- 重写方法时，参数可以从 `Item` 放宽为 `?Item`，返回值可以从 `?Item` 收窄为 `Item`。反方向的修改会编译报错。可读写属性的可空性必须与父类一致。

对于从 TypePHP 发起的 C++ 调用，`tpc` 在进入外部实现前检查无法证明非空的对象实参，包括构造函数参数。若实现为声明返回 `Item` 的函数或方法返回 `nullptr`，调用方会立即抛出 `Error`。允许返回空指针时，应在 stub 中声明 `?Item`。这些检查保留原生指针类型。C++ 代码直接调用其他 C++ 代码时，由实现者自行遵守约定。

## 参数和返回值

Native Object 只能通过显式的 Native Class 类型传递：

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

`Point $point` 在函数入口保证不是 null；`?Point $point` 才允许 null。参数按指针值传递，修改对象对调用方可见，而重新给局部参数赋值不会替换调用方的变量槽。

以下签名不支持：

- Native Object 参数或返回值使用 `&`；
- Native Object variadic 参数；
- 包含 Native Class 的 union 或 intersection；
- 用 `mixed`、`object` 或 Interface 承载 Native Object。

编译器必须能确定调用目标，并且形参要声明对应的原生类或其原生基类。普通 TypePHP 函数也可以像上例那样声明参数和返回值。带有原生对象签名的回调见[泛型语法](generics.md)中的 `std::func`。

### 容器传参和返回

**传参共享容器，返回得到独立容器，两者都保留元素的对象身份。** 这条规则适用于 PHP 和 C++ 实现的原生函数、原生类实例方法和静态方法。

下面的 `put()` 把对象写入调用方的 Map，再把同一个 Map 传给静态方法 `get()`。`snapshot()` 返回一个新 Map。清空原 Map 后，副本仍有一个元素，修改该元素的属性也会反映到 `$item` 上。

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

- **参数**使用完整的[泛型类型](generics.md)，无需写 PHP 的 `&`。底层通过 C++ 引用传递，允许多层调用。容器种类、键类型、元素类以及定长数组的各维大小都必须完全匹配。
- **返回值**必须在 `#[Native]` 函数或原生类的方法上显式声明。可以赋给局部变量，也可以直接传给签名匹配的下一次调用。返回借入的参数或属性时，需要复制容器条目，成本为 O(n)。独占的局部动态容器可以移动，直接返回另一调用的结果时也可以复用结果空间。两种优化都无需克隆对象。
- **定长数组**也可以直接写入调用方的结果空间。例如，在函数顶层只初始化一次 `$grid = std::array<Item, 64>();`，填入元素后，多个分支都可以 `return $grid;`。如果编译器能证明数组由该函数独占，初始化后的每个返回点都直接返回它，且没有本地异常处理，就可以省去临时数组和返回时的逐项复制。调用方仍需分配并初始化结果数组。
- **局部变量**可以在分支或循环中创建容器、接收返回值或重新赋值，完整的泛型类型必须始终一致。例如执行 `$items = snapshot($items)` 时，只有调用成功后才替换旧容器。直接赋值和传参共享整个容器。修改元素对调用者可见，给形参重新赋值或执行 `unset()` 只改变形参的绑定。
- **释放与检查**。执行 `unset($items)` 解除当前绑定。最后一个持有者释放后，局部容器的存储和 GC 根一同释放。元素对象由 GC 按可达性回收。初始化分支未执行或变量已释放时，`isset($items)` 为 `false`，`empty($items)` 为 `true`，读取容器会抛出 `Error`。之后仍可给该变量赋同类型的容器。
- **可用容器**包括 `std::vector<Item>`、`std::array<Item, [2]>`、`std::map<string, Item>` 和 `std::orderedMap<string, Item>`。`std::list` 和 `std::dict` 底层使用 PHP 数组，无法保存原生对象。
- **编译期错误**包括把这类容器放入全局变量、函数内的 `static` 变量、普通 PHP 对象属性、PHP 数组或 Box。`$items->toAny()` 和 `std::any($items)` 也会报错。需要跨函数共享时，优先显式传参。

## 继承、Trait 与 Interface

普通原生类支持单继承、abstract class、abstract method、final 和方法覆盖。父类和子类都必须显式声明 `#[Native]`，原生类与普通 ZendVM class 不能互相继承：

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

继承关系需要动态分派时，TypePHP 通过 C++ 虚方法选择对应实现。原生类遵循 PHP 的命名规则，不能按参数签名重载同名方法。

Trait 会在编译期把属性、常量、方法和 Property Hook AST 注入原生类，随后像类自身成员一样编译。

Interface 本身仍是普通 PHP Interface，并注册到 ZendVM。原生类可以 `implements` Interface，编译器会检查方法、签名和 Property Hook 契约，但这个关系只在编译期存在：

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
echo count($counter); // 直接调用 NativeCounter::count()
```

Native Object 不能赋值或传递为 Interface 类型，ZendVM 的 Reflection 也看不到该实现关系。需要多态传参时，应使用共同的 Native 基类；需要复用实现时可使用 Trait。

## Iterator 与 ArrayAccess

实现 `Iterator` 或 `IteratorAggregate` 后可以直接用于 `foreach`。TypePHP 在编译期把循环转换为对应的方法调用：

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

没有实现 Iterator/IteratorAggregate 的 Native Object 不能 `foreach`，TypePHP 不会像普通 PHP 对象那样枚举 public 属性。引用遍历也不支持。

实现 `ArrayAccess` 后，读取、赋值、追加、`isset()`、`empty()`、`??` 和 `unset()` 会直接映射为 `offsetGet/offsetSet/offsetExists/offsetUnset` 调用。为了避免引用和临时值语义不明确，不支持元素的间接修改，例如：

```php
$bag['count']++;          // 不支持
$bag['count'] += 1;       // 不支持
$bag['nested']['x'] = 1;  // 不支持
$ref =& $bag['value'];    // 不支持
```

## Property Hook 与生成器注解

Native Class 支持 PHP 8.4 Property Hook 的直接 get/set。Hook 在编译期变成确定的方法调用，不经过 Zend property handler。间接写入、复合写入、取引用以及对 Hook 使用 `isset()`/`empty()` 不支持。

Getter、Setter、Constructor、Printer、Arrayable 等只依赖编译期 AST 生成的 Attribute 可以作用于 Native Class；生成结果与手写方法一样进入 Native Call。具体组合限制仍以各 Attribute 页面为准。

`readonly` 不支持。PHP readonly 依赖 Zend 属性初始化状态和运行时 property handler，与原生类的固定字段模型不同。

## 类型转换与语言集成

原生类不会调用 PHPX 的动态关键词转换 helper。类必须实际声明相应零参数方法，而且返回类型必须完全一致：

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

支持 `toArray()`、`toString()`、`toInt()`、`toFloat()` 和 `toBool()` 等关键词方法。`__toString(): string` 可以作为 `toString()` 的别名；字符串强转、`strval()`、拼接和 `echo` 使用同一规则。缺少对应方法或返回类型不匹配时，编译器直接报错。

实现 `Countable` 后，单参数 `count($object)` 映射为确定的 `count()` 方法调用。`__invoke()` 也支持确定调用。

Native Object 支持 `jsonEncode(int $flags = 0, int $depth = 512): string`。编译器只为实际调用涉及的类型生成具名 C++ 编码函数。同一类型作为对象直接编码或作为 Std 容器元素编码时，共用一个函数。类中已声明的同名方法优先。

编码只包含公开实例属性，可以嵌套 Native Object 和 Std 容器。编译器必须能确定所有待输出字段的类型，否则编译报错。运行时遇到循环引用时，可用 `JSON_THROW_ON_ERROR` 捕获 `JsonException`，或用 `JSON_PARTIAL_OUTPUT_ON_ERROR` 将循环引用写成 `null`。

`json_encode($result)` 仍会在编译期报错。需要自定义字段或调用 PHP 的 `json_encode()` 时，可以自行实现 `toArray()`，再调用 `json_encode($result->toArray())`。

## 生命周期与 GC

Native Object 不使用 Zend 引用计数或 `std::shared_ptr`。TypePHP/PHPX 使用独立的 tracing GC 跟踪 Native Object 字段、局部变量、TypePHP global/static slot 和保存原生对象的 Std 容器，因此对象之间可以循环引用。

完整的对象布局、root frame、回收阈值、对象复活、Fiber 和 request shutdown 流程参见[GC 机制：原生类对象的 tracing GC](gc.md#6-原生类对象的-tracing-gc)。

GC 自动运行，不提供必须由业务代码调用的收集接口。对象不可达或 request shutdown 时会执行 `__destruct()`，每个对象最多一次；继承链按最派生类到基类执行。与 PHP 引用计数对象不同，最后一个变量离开作用域时不保证立即执行析构，也不保证多个不可达对象之间的析构顺序。

因此不要依赖 `unset($object)` 立即关闭文件或提交事务。需要确定时机的资源应提供显式 `close()`、`commit()` 等方法，`__destruct()` 只作为最终清理保障。

TypePHP global 和 static local 可以保存 Native Object；ZTS 下使用 request/thread 隔离的原生 slot，并在 request shutdown 清理。字面量或编译期可求值字符串形式的 `$GLOBALS['name']` 可映射到同一 slot，动态 `$GLOBALS[$name]` 不支持 Native Object。

## ZendVM 边界与不支持功能

Native Object 没有 zval 表示。编译器会拒绝它跨越 ZendVM 边界，而不会静默装箱或退化为普通对象。不能：

- 放入普通 PHP array、普通对象属性、mixed/object 变量或 Box；
- 传给未知 PHP/扩展函数、动态方法、动态 callable 或 `call_user_func()`；
- 捕获进 Zend Closure，或作为 TypePHP Generator 的参数、局部变量、返回值、`this` 或 `yield` 值；
- 使用 Reflection、WeakReference、serialize 或直接传给 `json_encode()`；
- 在 `eval()` 或动态 PHP 代码中访问；
- 使用变量方法名 `$object->$method()`、动态属性或动态 class 创建；
- 使用 `get_class()`、`get_parent_class()`、`get_called_class()` 等运行时 class introspection。

以下动态魔术方法也不支持：

- `__call()`、`__callStatic()`；
- `__get()`、`__set()`、`__isset()`、`__unset()`；
- `__sleep()`、`__wakeup()`、`__serialize()`、`__unserialize()`；
- `__set_state()`、`__debugInfo()`。

所有这些限制都会在编译期报告 FatalError。若业务需要上述能力，请使用普通 class；不要把原生类当作普通 PHP 对象的无条件替代品。

## 选择建议

优先使用普通 class，只有在性能分析确认对象布局、属性查找或动态分派是热点时，再把边界清晰的内部数据结构改为 `#[Native]`。

适合原生类的代码通常具备以下特征：

- 对象只在 TypePHP 静态代码内流转；
- 类和调用目标都可以在编译期确定；
- 属性读写或方法调用频率很高；
- 不依赖 Reflection、序列化、动态调用和 PHP 扩展对象接口；
- 可以接受 tracing GC 的析构时机。

只要对象需要进入 PHP 框架、扩展函数或动态 API，普通 class 通常是更可靠的选择。
