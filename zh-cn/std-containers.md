# Std 容器

`std::array`、`std::vector`、`std::map` 和 `std::orderedMap` 都是对象。函数与调用方共享同一个容器，形参不能加 `&`。List 和 Dict 属于[强类型数组](typed-arrays.md)，与普通数组一样，默认按值传递。

| 类型 | 数据语义 | 默认传参方式 |
| --- | --- | --- |
| 普通数组（`array`） | 值类型 | 按值传递，写时复制 |
| List / Dict | 强类型数组 | 按值传递，写时复制 |
| Std 容器 | 对象类型 | 传递对象引用 |
| [原生类](native-class.md)实例 | 对象类型 | 传递对象引用 |

## Vector 动态数组

```php
<?php
function main(): void
{
    $scores = std::vector<int>([80, 90]);
    $scores[] = 95;
    $scores[0] += 5;
    foreach ($scores as $score) {
        echo $score, "\n";
    }
}
```

把代码保存为 `scores.php`，用 [TypePHP 编译器](compile.md) 运行。

```bash
./tpc scores.php -O2 --run
```

程序依次输出 `85`、`90`、`95`。`<int>` 规定每个分数都是整数。`[]` 在末尾追加一个分数，`[0]` 访问第一个分数。用 `count($scores)` 可以得到当前长度 `3`。

- `std::vector<int>()` 创建空的 Vector，适合逐个收集分数。
- `std::vector<int>(3)` 创建三个值为 `0` 的元素。现在再追加一个元素，它的下标就是 `3`。

## Array 定长数组

```php
<?php
function main(): void
{
    $rounds = std::array<int, 3>();
    $rounds[0] = 80;
    $rounds[1] = 90;
    $rounds[2] = 95;
    echo count($rounds), "\n";
}
```

如果每人只参加三轮比赛，用 Array 就能固定长度。程序输出 `3`。可以改写下标 `0` 到 `2` 的分数，不能追加第四个分数。直接写 `$rounds[3]` 会在编译时报错。下标来自变量时，程序会在运行时检查范围。

### 多维数组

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

`[3, 4]` 表示 3 行 4 列。行和列都从 0 开始，所以 `$grid[2][3]` 是右下角。程序取出最后一行，输出 `42`。这四种容器中只有 Array 可以声明多维结构。

## Map 按键查找

```php
<?php
function main(): void
{
    $scores = std::map<string, int>();
    $scores['bob'] = 80;
    $scores['alice'] = 90;
    $scores['bob'] += 5;
    echo $scores['bob'], "\n";
    unset($scores['alice']);
    echo count($scores), "\n";
}
```

程序先输出 Bob 的分数 `85`，再输出剩余人数 `1`。`<string, int>` 中，前一个类型是姓名，后一个类型是分数。键可以使用 `int`、`string` 或定宽整数。

给新键赋值会添加一条记录。直接读取不存在的键会抛出 `Error`，所以第一次记录分数时要用 `=`，之后才能用 `+=`。

## OrderedMap 按键排序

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

虽然先写入了 `bob`，遍历时 `alice` 排在前面。OrderedMap 按键排序。要按姓名依次打印成绩，选 OrderedMap。只按姓名查分，选 Map，它不保证遍历顺序。两者读写和删除的用法相同。

## 定宽整数和 float32

如果传感器编号在 0 到 65535 之间，可以用 `uint16` 存储编号。如果温度只需单精度，可以用 `float32` 存储读数。

```php
#[Native]
class Reading
{
    public uint16 $sensor;
    public float32 $temperature;
}

function main(): void
{
    $r = new Reading();
    $r->sensor = 7;
    $r->temperature = 23.5;

    $latest = std::map<uint16, float32>();
    $latest[$r->sensor] = $r->temperature;
    $latest[8] = 21;
    var_dump($latest[7], $latest[8]);
}
```

输出为 `float(23.5)` 和 `float(21)`。第一条写入直接使用原生对象的同类型字段。第二条写入把整数键 `8` 转为 `uint16`，把整数值 `21` 转为 `float32`。

| 类型 | Map 和 OrderedMap 的键 | Array、Vector、Map 和 OrderedMap 的值 | 读入 PHP 表达式 |
| --- | --- | --- | --- |
| `int8`、`int16`、`int32` | 支持 | 支持 | `int` |
| `uint8`、`uint16`、`uint32`、`uint64` | 支持 | 支持 | `int` |
| `float32` | 不支持 | 支持 | `float` |

这些类型只用于上述 C++ 容器、[容器算法的直接内联闭包](#显式指定位宽)和[原生类属性](native-class.md)，包括构造器提升属性。`std::list`、`std::dict`、普通类属性、普通函数和方法的参数及返回类型、`std::func` 签名以及 `std::thread()` 入口都不能使用。可以传递或返回整个容器，声明中的类型必须完全匹配。例如，`std::vector<uint8>` 不能传给要求 `std::vector<int>` 的函数。

写入时，编译器先检查 PHP 值类型，再按目标类型转换。只有原生属性与目标存储类型完全相同时才能省略转换，位宽相同但符号不同也需要转换。查询、更新和删除使用相同的键转换规则。将元素传给 ZendVM 或把容器转成 PHP 数组时，定宽整数键和值都变成 PHP `int`，`float32` 值变成 PHP `float`。

定宽整数元素的复合赋值与原生类属性使用相同的规则。先按有符号 `int` 计算，再转换回元素类型。例如，`std::vector<uint64>` 的元素值为 `7` 时，执行 `$values[0] %= -3` 会写入 `1`。

> **请自行保证数值范围、符号和精度。** 赋值、复制和导入数组时不会额外检查数值是否能无损转换。整数可能溢出、截断或改变符号。`uint64` 超过 `PHP_INT_MAX` 后读回可能为负数。`float32` 可能溢出或丢失精度，例如 `16777217.0` 可能变成 `16777216.0`。转回 `float` 也无法恢复丢失的精度。
>
> 转换还可能让不同的键指向同一项。例如 `std::map<uint8, int>` 中的 `1` 和 `257` 都会存为键 `1`，后写入的值会覆盖之前的值。

## 从 PHP 数组导入数据

```php
<?php
function main(): void
{
    $data = [10 => 80, 20 => 90];
    $byId = std::map<int, int>($data);
    $scores = std::vector<int>(array_values($data));
    echo $byId[20], ' / ', $scores[1], "\n";
}
```

程序输出 `90 / 90`。Map 保留选手编号 `10` 和 `20`。如果只需要分数，可以先用 `array_values()` 去掉原来的键，再创建 Vector。

| 容器 | 对传入的 PHP 数组有什么要求 |
| --- | --- |
| Vector | 键必须按顺序从整数 `0` 开始，不能跳号 |
| Array | 键的要求与 Vector 相同，每一维的长度还必须与声明一致 |
| Map、OrderedMap | 每个键的实际类型都要匹配。导入普通列表时，键类型必须是 `int` |

如果需要保留 PHP 数组的行为，可以选[强类型 PHP 数组](typed-arrays.md)中的 List 或 Dict。

## 传给函数后，原来的数据会变吗？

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

程序输出 `42 / 2`。`addScore()` 和调用方使用同一个 Vector，函数返回的 `$result` 也指向它。追加后，`$scores[2]` 和 `$result[2]` 都是 `42`。参数不需要加 `&`。

想保留原来的分数，可以像上面那样用 `std::vector<int>($scores)` 创建副本。`$copy` 里仍然只有两个分数。其他三种容器也可以这样复制。如果元素是对象，两个容器里的元素仍然指向同一个对象。

### 直接赋值会共享容器吗？

直接赋值和传入同类型参数都会共享整个容器。修改元素对所有别名可见。给某个变量重新赋值或执行 `unset()` 只改变它自己的绑定。容器类型必须完全一致。

| 写法 | 结果 | 修改目标元素会影响 `$src` 吗？ |
| --- | --- | --- |
| `$dst = $src;`，无论目标是新变量还是同类型容器 | 共享原容器 | 是 |
| `$dst = $src->copy();` | 创建独立的容器副本 | 否 |
| `$dst = std::vector<int>($src);` | 创建独立的向量副本 | 否 |
| `$dst = (array) $src;` | 将普通容器转换为 PHP 数组 | 否 |
| `$dst = $src->toStdVector<int>();` | 校验并共享原向量 | 是 |

多维定长数组的行嵌在数组内部。将一行赋给变量或传入对应的 Std 参数时，会复制出一个独立的定长数组，保留剩余维度。对象元素仍指向同一个对象。

```php
$matrix = std::array<int, [4, 8]>();
$matrix[2][0] = 5;
$row = $matrix[2];  // 新的 std::array<int, 8>
$alias = $row;      // 共享行副本
$alias[0] = 9;
var_dump($matrix[2][0], $row[0]); // 5, 9
$matrix[2] = $row;  // 复制回原数组
```

### 从动态值恢复类型

```php
<?php
function update($box): void
{
    $scores = $box->toStdVector<int>();
    $scores[0] = 95;
}

function main(): void
{
    $scores = std::vector<int>([80]);
    update($scores);
    echo $scores[0], "\n";
}
```

程序输出 `95`。`toStdVector<int>()` 校验类型后继续使用原容器。若只想修改副本，把这行改成 `$scores = std::vector<int>($box);`，输出就会变成 `80`。更多用法见[类型恢复](type-erasure.md)和[关键词方法](keyword-method.md)。

## 局部变量的类型和生命周期

普通 Array、Vector、Map 和 OrderedMap 的局部变量可以在 `if`、循环或 `try` 中首次赋值。构造容器、用 `toStd*()` 恢复 Box、接收函数返回值，都可以让变量指向另一个同类型的容器。

下面的 `$scores` 在两条分支中都是 `std::vector<int>`。执行 `unset()` 后，它还可以接收 `defaultScores()` 返回的向量。

```php
<?php
function defaultScores(): std::vector<int>
{
    return std::vector<int>([60]);
}

function showScores(array $boxes): void
{
    if (isset($boxes['scores'])) {
        $scores = $boxes['scores']->toStdVector<int>();
    } else {
        $scores = std::vector<int>([0]);
    }

    echo $scores[0], ' / ';
    unset($scores);
    $scores = defaultScores();
    echo $scores[0], "\n";
}

function main(): void
{
    $saved = std::vector<int>([95]);
    showScores(['scores' => $saved]); // 95 / 60
    showScores([]);                   // 0 / 60
}
```

**变量的类型在整个函数内固定。** 即使两个分支不会同时执行，或中间调用了 `unset()`，容器种类、元素类型、键类型和定长数组各维长度也必须完全一致。上例中改用 `std::vector<float>()` 会编译失败。Vector 的初始长度可以不同。

如果只有一条分支给变量赋值，分支外可以先用 `isset($scores)` 判断是否已经绑定。未执行赋值或已经 `unset()` 时，直接读写、计数、遍历、传参或返回这个变量都会抛出 `Error`。要读取向量的第一项，可以用 `if (!empty($scores))` 同时排除未绑定和长度为零的情况。

只用一次时，可以直接写 `count($box->toStdVector<int>())`，也可以对恢复结果取下标、用 `foreach` 遍历、传参或返回。动态 Box 的类型不匹配时会抛出 `TypeError`。如果右侧转换失败，左侧变量仍指向原来的容器。

## 常见问题

### 如何提前分配容量

```php
$scores = std::vector<int>();
$scores->reserve(1000);
$scores[] = 95;
echo count($scores);  // 1

$byId = std::map<string, int>();
$byId->reserve(1000);
$byId['alice'] = 95;
```

如果大致知道要保存多少个元素，可以在写入前调用 `reserve()`，减少扩容次数。Vector 按元素数估算，Map 按不同键的数量估算。传入的是预计的总数，不用减去已有元素。预留空间不会添加元素、改变已有值或缩小容量。实际写入超过预计数量时，容器会继续扩容。

只有 Vector 和 Map 支持这个方法。参数必须是非负整数，负数会抛出 `ValueError`。遍历容器时不能调用它。用数组初始化 Map 时，容器会按数组元素数预留空间。

创建空 Map 后，在简单的 `for` 或 `foreach` 循环中写入数据时，编译器可以自动估算容量。直接用循环下标或原数组的键建立索引时，可以一次预留。用元素的值当键时，多个元素可能会写入同一个键。默认的 Swiss Tables 实现会等到第一次写入时分配空间，再根据实际插入的不同键数量分阶段扩容。带条件的写入也可以使用这种策略。

如果已知不同键的数量，直接调用 `reserve()` 即可。比如十万条访问记录只来自一千个用户，按用户 ID 统计访问量时可以预留一千个位置。

### 查询和复制容器

Vector、Array、Map、OrderedMap、List 和 Dict 都支持以下方法。`K` 表示键类型，`T` 表示元素类型。Vector、Array 和 List 使用 `int` 下标。

下表中的方法使用固定数量的位置参数，不能使用命名参数、参数展开、调用处的 `&` 或第一类 callable 语法（如 `$v->copy(...)`）。

| 方法 | 行为 |
| --- | --- |
| `count(): int` | 返回当前元素数。多维 Array 返回第一维长度。 |
| `isEmpty(): bool` | 等价于 `count() === 0`。定长 Array 调用 `clear()` 后仍保留所有位置。 |
| `keyExists(K $key): bool` | 判断键或下标是否存在。即使值为 `null`，已存在的位置也返回 `true`。 |
| `contains(T $value): bool` | 逐个严格比较元素值。Map 和 OrderedMap 查的是值，查键用 `keyExists()`。 |
| `getOrDefault(K $key, T $default): T` | 仅在键不存在或下标越界时返回默认值，不插入元素。 |
| `copy()` | 返回同类型的独立容器，保留键、元素类型和定长数组的形状。 |

单参数 `contains($value)` 会检查元素类型并严格比较。List 和 Dict 还保留 PHP 数组的 `contains($value, $strict)`，对应 `in_array($value, $array, $strict)`。传 `false` 时使用宽松比较。C++ 容器只接受单参数形式。

```php
$scores = std::map<string, uint16>(['alice' => 90]);
$backup = $scores->copy();
$scores->clear();
var_dump($scores->isEmpty(), $backup->count());       // true, 1
var_dump($backup->keyExists('alice'));                 // true
var_dump($backup->contains(90));                       // true
echo $backup->getOrDefault('bob', 0);                  // 0
```

`getOrDefault()` 和普通方法一样，调用前会计算所有参数。即使键存在，默认值表达式也会执行。List 可以有不连续的下标，查找时以实际存在的键为准。多维 Array 的元素是一整行，传给 `contains()` 或作为默认值的行必须匹配元素类型和剩余维度。

键和元素沿用写入时的类型检查与转换规则。已知类型不匹配会编译失败，动态值类型不匹配会抛出 `TypeError`。定宽整数和 `float32` 在转换时可能丢失精度、改变符号或溢出，请自行保证取值范围。读取结果按 PHP 的 `int` 或 `float` 使用。

`copy()` 复制容器结构，List 和 Dict 使用 PHP 数组的写时复制。对象元素仍指向同一对象，`contains()` 也按对象身份判断。修改副本中的对象属性，原容器可见，删除副本中的元素则不影响原容器。包含原生对象的副本仍须使用匹配的强类型容器接收，不能转为 `any`。

### 直接编码 JSON

Vector、定长 Array、Map 和 OrderedMap 支持 `jsonEncode(int $flags = 0, int $depth = 512): string`。编译器只为实际调用涉及的每种具体容器类型生成一个具名 C++ 函数，直接读取容器内容，无需先构造 PHP 数组。

```php
final class Order {
    public int $id = 7;
    public std::vector<int> $items;
}

$order = new Order();
$order->items = std::vector<int>([3, 5]);
$orders = std::vector<Order>([$order]);
echo $orders->jsonEncode(); // [{"id":7,"items":[3,5]}]
```

- 支持整数、浮点数、布尔值、字符串、多维定长数组，以及结构确定的普通类和 `#[Native]` 类。对象只输出公开实例属性，属性可以继续包含 Std 容器。
- 编译器检查所有参与输出的类型，即使容器为空。遇到 `any`、`mixed`、普通 PHP 数组、动态类、存在子类的基类、属性读取钩子或 `JsonSerializable` 会编译报错。重复引用同一对象可以正常编码，实际循环引用在运行时报告 `JSON_ERROR_RECURSION`。
- Map 按当前哈希表遍历，OrderedMap 按键排序，两者均不保证插入顺序。默认情况下，空映射及键按遍历顺序恰好为 `0..n-1` 的映射输出 JSON 数组，其余输出 JSON 对象。可传入 `JSON_FORCE_OBJECT`。
- 与 PHP 数组的通用方法一样，编码失败时抛出 `TypeError`，可使用 `JSON_THROW_ON_ERROR` 或 `JSON_PARTIAL_OUTPUT_ON_ERROR`。函数形式的 `json_encode()` 和 `json_decode()` 保持原有行为。

### 从 Vector 取出并删除元素

```php
$v = std::vector<int>([10, 20, 30]);
echo $v->remove(1); // 20
echo $v[1];         // 30
echo $v->pop();     // 30
echo $v->count();   // 1
```

- `pop(): T` 取出末尾元素，时间复杂度为 O(1)。空 Vector 抛出 `UnderflowException`。
- `remove(int $index): T` 取出指定位置的元素，把后续元素向前移动一位，最坏时间复杂度为 O(n)。下标为负数或超出范围时抛出 `OutOfBoundsException`。
- 两个方法都会缩短 Vector。`unset($v[$index])` 只重置该位置，长度不变。遍历期间在同一个 Vector 上调用 `pop()` 或 `remove()` 会抛出 `Error`，通过别名调用也一样。

### 写入 Vector 和填充数组

```php
$v = std::vector<uint16>();
$v->reserve(8);
$v->push(10);
$v->push(30);
$v->insert(1, 20);    // [10, 20, 30]
echo $v->first();     // 10
echo $v->last();      // 30
$v->resize(5);        // [10, 20, 30, 0, 0]
$v->fill(7);          // [7, 7, 7, 7, 7]
echo $v->count();     // 5
var_dump($v->capacity() >= 8); // true
```

- `push(T $value): void` 等价于 `$v[] = $value`。`insert(int $index, T $value): void` 在指定位置插入，后续元素向后移动。允许在 `count()` 处追加。下标为负数或大于 `count()` 时抛出 `OutOfBoundsException`。
- `resize(int $size): void` 改变长度。缩短时移除尾部元素，增长时用元素类型的默认值补齐，例如整数为 `0`，原生对象槽为 `null`。负长度抛出 `ValueError`。
- `capacity(): int` 返回已分配空间能容纳的元素数。`reserve()` 预留空间，保留原长度。实际容量可能大于申请值。
- 遍历期间不能对同一个 Vector 调用 `push()`、`insert()` 或 `resize()`。

Vector 和定长 Array 都支持 `first()`、`last()` 和 `fill()`。前两个方法读取首尾元素，保留原长度，容器为空时抛出 `UnderflowException`。`fill(T $value): void` 覆盖所有已有元素，参数只计算一次。传入对象时，所有位置指向同一个对象。

多维 Array 的 `first()` 和 `last()` 返回独立的行副本，`fill()` 填充所有维度。也可以只填充指定的一行。

```php
$grid = std::array<int16, [2, 3]>();
$grid->fill(-1);
$grid[1]->fill(9);
echo $grid->first()->last(); // -1
echo $grid[1][2];            // 9
```

### 插入、删除和提取 Map 数据

```php
$scores = std::orderedMap<string, float32>();
var_dump($scores->insert('bob', 90.5)); // true
var_dump($scores->insert('bob', 80.0)); // false
$scores->insert('alice', 95.0);
$names = $scores->keys();     // std::vector<string>
$points = $scores->values();  // std::vector<float32>
echo $names->first();         // alice
echo $points->last();         // 90.5
var_dump($scores->remove('bob')); // true
var_dump($scores->remove('bob')); // false
```

Map 和 OrderedMap 的 `insert(K $key, T $value): bool` 只在键不存在时插入。键已存在时返回 `false` 并保留原值。需要覆盖时使用 `$scores[$key] = $value`。`remove(K $key): bool` 返回是否删除了该键。遍历期间不能调用这两个方法。

`keys()` 和 `values()` 分别按遍历顺序生成独立的 `std::vector<K>` 和 `std::vector<T>`。OrderedMap 按键排序，Map 不保证顺序。两次提取之间请保持容器不变，以便按下标对应键和值。两种操作都需要 O(n) 时间和额外空间，逐项处理时可直接使用 `foreach`。

结果保留定宽存储类型。插入前请检查取值范围，转换后的键可能与已有键相同。原生对象的 `values()` 仅复制对象引用，保持对象身份，仍需使用匹配的强类型 Vector 接收或传递。

### 查找、切片和排序

```php
$v = std::vector<int>([10, 20, 30, 40, 50]);
echo $v->indexOf(20);     // 1
echo $v->swapRemove(1);   // 20
// [10, 50, 30, 40]
$v->sort();               // [10, 30, 40, 50]
$tail = $v->slice(-2);    // [40, 50]
$v->reverse();            // [50, 40, 30, 10]
echo $tail->first();      // 40
```

- Vector 的 `swapRemove(int $index): T` 用末尾元素补位，返回被删除的元素。耗时 O(1)，可能改变顺序。下标越界时抛出 `OutOfBoundsException`。需要保序时使用 `remove()`。
- Vector 和 Array 的 `indexOf(T $value): int` 按 `contains()` 的规则查找，返回第一个匹配位置，未找到返回 `-1`。`reverse(): void` 原地反转。多维 Array 按第一维查找和反转整行。
- Vector 和一维 Array 的 `slice(int $offset, int $length): std::vector<T>` 返回独立的强类型 Vector。省略长度时取到末尾。负偏移从末尾起算，负长度表示排除末尾的相应数量，超出范围返回空 Vector 或截取有效部分。
- Vector 和一维 Array 的 `sort(): void` 原地稳定升序排序，支持数字、布尔值和字符串。字符串按字节比较。对象需要传入比较函数。比较函数接收两个元素，返回负整数、零、正整数分别表示前者在前、顺序不变、后者在前。

```php
$v = std::vector<int>([1, 3, 2]);
$v->sort(fn(int $a, int $b): int => $b <=> $a);
echo $v->first(); // 3
```

### 统计、去重和合并

```php
$a = std::array<uint8, 3>([200, 2, 200]);
$v = $a->unique();        // std::vector<uint8> [200, 2]
echo $a->sum();           // 402
$all = $v->merge($a);     // [200, 2, 200, 2, 200]
$v->appendAll($v);        // [200, 2, 200, 2]
```

以下方法支持 Vector、一维 Array、Map 和 OrderedMap，映射容器按值统计。

| 方法 | 行为 |
| --- | --- |
| `sum()` | 整数用 PHP `int` 累加，浮点数用 `float` 累加。空容器返回对应类型的零。整数累加溢出抛出 `ArithmeticError`。 |
| `min()`、`max()` | 接受数值、布尔值和字符串，比较规则与默认 `sort()` 一致。空容器抛出 `ValueError`。 |
| `unique()` | 支持与 `min()` 相同的类型。按遍历顺序保留首次出现的值，字符串按字节判断相等。序列返回重新编号的 Vector，映射保留原容器种类和首次出现的键。Map 遍历顺序不固定。 |
| `column('id')` | 按遍历顺序读取普通类或 `#[Native]` 类的公开实例属性，返回按属性 PHP 类型声明的 Vector。属性名必须是字符串字面量，属性须声明为非空的 `int`、`float`、`bool` 或 `string`。 |
| `merge($other)` | Vector 和一维 Array 可以互相拼接，返回新的 Vector。两个同种映射合并后保留键，包括整数键，重复键取右侧的值。元素和键的类型、存储位宽必须一致。对象保留原引用。 |
| `appendAll($other): void` | 仅 Vector 支持，将元素类型和存储位宽相同的 Vector 或一维 Array 追加到末尾。追加自身或别名时只复制一次原有元素。 |

### 用强类型回调筛选、映射和累加

```php
$numbers = std::vector<uint8>([1, 2, 3, 4]);
$scores = $numbers
    ->filter(fn(int $n): bool => $n > 2)
    ->map(fn(int $n): int => $n * 100);
$total = $scores->reduce(fn(int $sum, int $n): int => $sum + $n, 0);
echo $total; // 700
```

| 方法 | 回调签名 | 结果 |
| --- | --- | --- |
| `filter($predicate)` | `std::func<(T): bool>` | 保留返回 `true` 的元素及原存储类型。 |
| `map($transform)` | `std::func<(T): U>` | 用每次调用的返回值构建元素类型为 `U` 的新容器。 |
| `reduce($combine, $initial)` | `std::func<(A, T): A>` | 从初始值开始，依次传入累计值和当前元素，返回最终累计值。空容器直接返回初始值。 |
| `removeIf($predicate): int` | `std::func<(T): bool>` | 删除满足条件的值，返回删除数量。Vector 保持剩余元素顺序，映射保留剩余键。定长 Array 不支持删除。 |
| `transform($transform): void` | `std::func<(T): T>` | 原地更新值，保留键、长度和元素存储类型。显式声明的返回位宽必须与元素一致。 |

`removeIf()` 和 `transform()` 会修改原容器，所有别名都能看到变更。算法先执行全部回调，分别暂存删除标记或键、转换后的值，再统一写回。额外空间最多为 O(n)。回调抛出异常时，算法不会写回，回调自己的副作用仍然保留。

Vector 和一维 Array 的 `filter()`、`map()` 返回新的 Vector。Map 和 OrderedMap 返回同种映射容器，保留键及其存储类型，回调只接收值。`reduce()` 按遍历顺序处理，结果依赖顺序时请使用有序容器。List 和 Dict 沿用 PHP 数组方法。

可传入闭包或签名已知的 `std::func`。编译器检查参数个数、参数类型和返回类型，不接受引用参数。`reduce()` 的初始值、累计参数和返回值的 PHP 类型必须一致。`std::func` 签名中定宽整数使用 `int`，`float32` 使用 `float`。示例中的筛选结果保留 `uint8`，映射结果为 `std::vector<int>`，可以保存 `300` 和 `400`。

原生对象按身份查找，切片和筛选保留原对象引用。回调签名中出现原生类时，编译器直接传递原生对象。含原生对象的结果仍需匹配的强类型容器。非空原生对象参数遇到 `null` 槽位会抛出 `Error`。

避免在回调中修改源容器。遍历或执行回调期间不能通过别名改变源 Vector 或映射容器的结构。比较函数抛出异常时，排序不会提交新的顺序，回调自身的副作用仍然保留。

### 编译期内联闭包

直接传给 `filter()`、`map()`、`reduce()` 和 `sort()` 的 `fn` 或匿名函数，如果签名已知、不会逃逸且捕获方式受支持，编译器会生成局部 C++ lambda。无需额外注解。算法直接调用它，无需为每个元素经过 ZendVM 分派。C++ 编译器决定是否把函数体展开到调用位置。

```php
$v = std::vector<uint8>([1, 2, 3, 255]);
$result = $v->filter(fn(int $n): bool => $n > 2)
            ->map(fn(int $n): int => $n * 10);
echo $result->last(); // 2550
```

闭包按容器的实际存储类型接收元素，函数体仍遵循 TypePHP 的运算规则。

| 容器元素 | PHP 形参 | C++ 入参 | 函数体内的行为 |
| --- | --- | --- | --- |
| 定宽整数 | `int` 或对应定宽整数 | 对应的定宽整数，如 `uint8_t` | 按 PHP `int` 运算，`uint64` 高位值沿用现有有符号转换规则。 |
| `float32` | `float` 或 `float32` | `float` | 转为 PHP `float` 精度运算，写入容器时已经丢失的精度无法恢复。 |
| 原生类 `Item` | `Item` | 原生对象指针 | 保留对象身份和非空检查，修改属性会影响原对象。 |

上例中 `filter()` 保留 `uint8`，`map()` 按声明返回 `std::vector<int>`。可确定的标量和原生对象直接返回，动态表达式仍会检查返回类型。

#### 显式指定位宽

```php
$v = std::vector<uint8>([100, 200]);
$wide = $v->map(fn(uint8 $n): int => $n * 10);    // [1000, 2000]
$bytes = $v->map(fn(uint8 $n): uint8 => $n * 10); // [232, 208]
$sum = $v->reduce(fn(uint16 $a, uint8 $n): uint16 => $a + $n, 0); // 300
```

- 定宽类型只允许用于原生类属性、C++ Std 容器及其算法的直接内联闭包。元素形参可以写 `int` 或 `float`，显式写定宽类型时必须与容器值的存储类型完全一致，包括符号。映射容器只传值。
- 位宽约束传入和返回时的存储。函数体内的运算和局部赋值仍用 `int` 或 `float`。`map()` 按声明或推导的返回类型创建结果容器。上例第二次映射在返回时转为 `uint8`。开发者须自行防止截断、溢出、符号变化及 `float32` 精度丢失。
- `reduce()` 默认按初始值的类型累计。显式指定累计位宽时，首个形参与返回值必须声明相同的定宽类型。初始值和每轮结果都转换到该类型，空容器也会转换初始值。最终结果在 PHP 中为 `int` 或 `float`。
- `filter()` 的判定函数仍返回 `bool`，`sort()` 的比较函数仍返回 `int`。有定宽声明的闭包必须直接写在算法调用处并能内联。引用捕获、绑定 `$this`、保存后再传入、`std::func` 和 `std::thread()` 入口均不允许使用定宽签名。无法内联时编译报错。
- 显式定宽签名要求对应的 PHP 标量使用原生运算模式。启用 `varint_types` 或 `bigint_types` 时不能声明定宽整数形参或返回值，启用 `decimal_types` 时不能声明 `float32` 形参或返回值。
- 不指定宽度时，可复用签名匹配的 `std::func`。编译器拒绝签名未知的 PHP `callable`、函数名字符串及普通可调用对象。

按值捕获在创建闭包时取快照。内联闭包可以捕获原生对象，快照保留同一对象的引用。引用捕获、绑定 `$this` 或经变量转发的回调沿用原有闭包和 `std::func` 的规则及限制。闭包内部的函数调用遵循各自的调用规则。

### 算法融合

对 Vector 和一维 Array 连续调用两次或更多次 `filter()`、`map()` 时，TPC 会尝试将它们合并为一次遍历。可以按任意顺序组合和重复，无需额外注解。如果能提前确定切片范围，或在遍历时按匹配数量取值，`slice()` 也能参与融合。

```php
$v = std::vector<uint8>([100, 200]);
$result = $v->map(fn(uint8 $n): uint8 => $n * 10)
            ->filter(fn(uint8 $n): bool => $n > 220)
            ->map(fn(uint8 $n): uint16 => $n * 2);
echo $result->first(); // 464
```

融合后，每个元素依次经过各个阶段。筛选失败就跳过当前元素，只有最终结果写入新 Vector。编译器省去中间容器，但保留每个 `map()` 的类型转换。上例先把 `1000` 和 `2000` 分别转成 `uint8` 的 `232` 和 `208`，只有 `232` 通过筛选。类似地，返回 `float32` 时先舍入到单精度，再交给下一步按 PHP `float` 运算。

- 仅对签名已知的内联闭包尝试融合。支持直接写出的箭头函数和只含一条 `return` 的匿名函数，可以按值捕获类型已知的局部标量。常见可融合表达式包括数值加减乘除、整数取模、比较和布尔运算。原生整数的 `/` 和 `%` 允许使用变量作为除数。融合不会增加运行时零检查，请确保除数非零，否则程序可能异常终止。
- 函数调用、写对象属性、引用捕获、动态类型、可能抛出异常的操作和转发的 `std::func` 都会阻止跨该步骤融合。原生对象属性的读取规则见下文。原有的签名检查仍然有效。
- 只有编译器能确认重排安全时才融合。否则仍先执行完前一个阶段，再执行下一个阶段，保留副作用、捕获和异常的先后顺序。给中间结果起一个局部变量名，仍然可以融合。
- 输出 Vector 通常按输入长度预留空间。如果筛选后还有其他阶段，且最终元素比输入元素更宽，则按需扩容。`capacity()` 可能与分阶段执行不同，请用 `count()` 获取实际元素数。

在 1,048,576 个 `uint16` 元素的本地测试中，`filter → map` 从 4.114 ms 降到 2.533 ms（约 1.62 倍），`map → filter → map → filter → map` 从 9.529 ms 降到 2.187 ms（约 4.36 倍）。这是 Windows x64 上 MSVC `/O2` 的实测示例，实际收益取决于平台、筛选比例和回调开销。基准代码见 TypePHP 仓库的 `benchmark/container-fusion/`。

#### 给相邻语句中的中间结果命名

可以把调用链拆成几条相邻的语句，给每一步的结果取一个易懂的名字。例如，选出价格不低于 30 的商品，每件减 5，再计算折后总价。

```php
$prices = std::vector<int>([10, 20, 30, 40]);
$selected = $prices->filter(fn(int $n): bool => $n >= 30);
$discounted = $selected->map(fn(int $n): int => $n - 5);
$total = $discounted->reduce(fn(int $sum, int $n): int => $sum + $n, 0);
echo $total; // 60
```

结果是 `25 + 35 = 60`。每个中间变量都只在紧接着的下一条语句中读取一次。TPC 可以在一次遍历中完成筛选、映射和求和，省去 `$selected` 和 `$discounted` 两个中间容器。

- 从已有的 Std 容器变量开始，例如局部 Vector 或强类型 Map 参数。在函数或方法体的最外层，把 `filter()`、`map()`、`slice()`、`keys()` 或 `values()` 的结果赋给新的局部变量。各阶段仍需满足原有融合条件。
- 下一条语句可以把计算结果赋给另一个新变量、直接返回结果，或用符合融合条件的 `foreach` 按值遍历。查询、下标读取和内置 `count()` 也可以参与。例如，在第一条筛选语句后直接写 `return count($selected);` 就能省去筛选后的 Vector。
- 将中间结果传给其他函数、被闭包捕获、重新赋值，或在使用前插入其他语句时，TPC 会保留该结果。再次读取时通常也会保留，下面的双项统计是例外。有副作用的阶段仍按原顺序执行。这项优化不跨越控制流边界，暂不处理嵌套语句块、闭包体、生成器和调试模式。
- 每一步仍按声明执行定宽类型转换和 `float32` 舍入，原生对象保持身份和必要的检查。如果重建普通 Map 会影响可观察的迭代顺序，TPC 会保留该步骤。

在 Windows x64 上对 131,072 个 ID 进行测试。用相邻语句筛选、限幅并求和，相比上一版编译器加速 6.38 倍。筛选原生对象并读取首个匹配项时，首个命中的 ID 为 1,024，计入指针检查后加速 30.15 倍。两项数据均取 15 轮配对测试加速比的中位数。

#### 一次遍历计算两项统计值

如果既想知道有多少个价格达标，又想知道它们的总和，可以把两条统计语句紧接在筛选语句之后。

```php
$prices = std::vector<int>([10, 20, 30, 40]);
$selected = $prices->filter(fn(int $price): bool => $price >= 30);
$count = $selected->count();
$total = $selected->reduce(fn(int $sum, int $price): int => $sum + $price, 0);
var_dump($count, $total); // 2, 70
```

达标的价格是 `30` 和 `40`。每次命中时，TPC 可以同时计数和累加，无需保存筛选出的价格。两个统计结果仍按原语句顺序赋值。

- 从已有的 Vector 或一维 Array 变量开始。在函数或方法体的最外层，将 `filter()`、`map()` 或 `slice()` 组成的算法链赋给新局部变量。只在紧接着的两条语句中各使用它一次，分别把统计结果赋给两个不同的新局部变量。
- `count()` 和标量 `reduce()` 可以按任意顺序组合，也可以使用两个互相独立的标量 `reduce()`。单参数内置 `count($selected)` 同样适用。每个归约都保留自己的初始值、元素顺序、定宽转换和 `float32` 舍入。筛选结果为空时，归约返回按声明类型转换后的初始值。
- 使用无副作用的内联闭包。可以只读访问原生对象属性，同一个对象可以出现在多个槽位中，必要的非空检查仍会执行。负数切片可能需要先遍历一次来定位范围。
- 如果第二项统计用 `$count` 作为初始值，或在闭包里捕获它，TPC 会先完成第一项统计。还有第三次使用、中间插入其他语句、存在可观察的副作用、源为 Map 或 OrderedMap，或使用 `first()` 等短路查询时，都会保留中间容器。

在 Windows x64、MSVC `/O2` 下筛选 131,072 个 `uint16` 值，约一半命中时，计数加求和加速 8.65 倍，求和加平方和加速 1.48 倍。使用相同源码分别在优化前后编译，数据取 15 轮配对测试加速比的中位数。

#### 用三元表达式选择映射结果

如果只统计正数，而且每项最多计入 100，可以在 `map()` 中用三元表达式设置上限。这里的 `$limit` 是按值捕获的局部整数。

```php
$values = std::vector<int>([-2, 0, 3, 125]);
$limit = 100;
$total = $values->filter(fn(int $n): bool => $n > 0)
                ->map(fn(int $n): int => $n > $limit ? $limit : $n)
                ->reduce(fn(int $sum, int $n): int => $sum + $n, 0);
echo $total; // 103
```

筛选保留 `3` 和 `125`。映射保留 `3`，把 `125` 改为 `100`，最后相加得到 `103`。这三个步骤可以在一次遍历中完成，无需创建中间 Vector。

- `filter()`、`map()` 和 `reduce()` 的内联回调可以使用 `条件 ? 值一 : 值二`、嵌套三元表达式和简写 `$x ?: $fallback`。简写在 `$x` 为真值时保留它。条件只求值一次，运行时只执行选中的分支。
- TPC 在编译期检查条件和两个分支是否有副作用。两个分支的结果必须是相同且已知的标量类型。例如，另一分支为 `float` 时，零值可以写成 `0.0`。任一分支中有函数调用或属性写入时，即使后续只读取首项，也会保留该阶段的独立执行顺序。
- 声明返回 `uint8` 时，结果仍会在进入下一阶段前截断，`float32` 也会在该位置舍入。条件可以读取符合融合要求的原生对象属性，必要的对象检查仍会执行。选择不同对象作为结果的三元表达式不参与此类融合。

在 Windows x64 上对 131,072 个 `uint16` ID 进行测试，筛选奇数、把每项限制在 32,767 以内再求和，融合后的加速比为 9.32 倍。对原生对象的 ID 属性执行相同操作，加速比为 4.73 倍。两项数据均取 15 轮配对测试加速比的中位数。

#### 直接累加或计数

如果只需要一个数值，可以在一次或多次 `filter()`、`map()` 后直接调用 `reduce()` 或 `count()`。满足上面的融合条件时，TPC 最多遍历一次源容器，无需创建结果 Vector。

```php
$bytes = std::vector<uint8>([100, 200, 1]);
$sum = $bytes->map(fn(uint8 $n): uint8 => $n * 10)
             ->filter(fn(uint8 $n): bool => $n > 200)
             ->reduce(fn(uint16 $s, uint8 $n): uint16 => $s + $n, 0);
$count = $bytes->filter(fn(uint8 $n): bool => $n >= 100)->count();
echo $sum, ' ', $count; // 440 2
```

映射后的三个值是 `232`、`208`、`10`。前两个通过筛选，按输入顺序累加。初始值和每次累加的结果都会转换为累加器的存储类型，包括定宽整数截断和 `float32` 舍入。输入为空或全部被过滤时，`reduce()` 返回转换后的初始值，`count()` 返回 `0`。

累加回调也要满足内联和无副作用的条件。初始值可用字面量或类型已知的局部标量。若初始值来自函数调用，TPC 会先完成前面的转换，再计算初始值，以免改变执行顺序。

同一组测试中，对照组已融合 `filter → map`，并把结果保存到局部变量。直接串联 `reduce()` 后耗时从 2.821 ms 降到 0.860 ms（约 3.28 倍），串联 `count()` 后从 2.325 ms 降到 0.533 ms（约 4.36 倍）。

#### 使用内置 `count()` 统计结果

直接对 Std 容器调用链计数时，`count($pipeline)` 和 `$pipeline->count()` 可以在相同条件下融合。

```php
$ids = std::vector<uint16>([1, 2, 3, 4, 5, 6]);
$n = count($ids->filter(fn(uint16 $id): bool => $id % 2 === 1)
               ->slice(1, 2));
echo $n; // 2
```

筛选保留 `1`、`3`、`5`，切片跳过第一个命中项，因此 `count()` 返回 `2`。整个过程无需创建筛选结果和切片结果两个 Vector。

- 单参数内置 `count()` 可以直接统计 Vector、一维 Array、Map 和 OrderedMap 的算法结果。例如，`count($map->values()->filter(...))` 可以直接统计符合条件的值，省去投影用的 Vector。
- 对于无副作用且结果值未被使用的 `map()`，TPC 可以省去映射运算。如果后续筛选需要这些值，仍会先执行定宽类型转换和 `float32` 舍入。即使原生对象位于请求的页面之外，必要的空槽检查也会保留。
- 修改对象的回调仍会执行。两项独立统计可以按上面的规则共享一次遍历。普通 PHP 数组、`Countable` 对象和双参数 `count()` 的行为保持不变。

在 Windows x64 上对 131,072 个元素进行测试，与先生成筛选结果 Vector 再计数相比，统计奇数 `uint16` 值的加速比为 4.55 倍，统计 ID 为奇数的原生对象的加速比为 3.41 倍。两项数据均取 15 轮配对测试加速比的中位数。

#### 比较结果确定后提前停止计数

如果只关心满足条件的元素是否足够，可以直接比较数量。一旦后续命中不再影响判断结果，TPC 就可以停止遍历。

```php
$scores = std::vector<int>([60, 90, 85, 75, 95]);
$enough = $scores->filter(fn(int $n): bool => $n >= 80)->count() >= 2;
$exact = count($scores->filter(fn(int $n): bool => $n >= 80)) === 2;
var_dump($enough, $exact); // true, false
```

第一个查询读到 `85` 就找到了第二个达标的分数，可以返回 `true`。第二个查询要确认是否恰好有两个分数达标，因此会继续读到第三个达标的分数 `95`，返回 `false`。如果恰好只有两个分数达标，判断相等仍需读完输入。

| 比较条件 | 最早停止的位置 |
| --- | --- |
| `> 0`、`=== 0`、`!== 0` | 第 1 个命中项 |
| `>= 10`、`< 10` | 第 10 个命中项 |
| `> 10`、`<= 10`、`== 10`、`!= 10`、`=== 10`、`!== 10` | 第 11 个命中项 |

- `->count()` 和单参数内置 `count()` 都支持与非负整数字面量比较，常量也可以写在左侧，例如 `2 <= count($selected)`。上一条语句中只使用一次的筛选结果也可以参与融合。如果先把计数存入变量，或使用变量作为阈值，仍按原有方式计数。
- 适用于可融合的 Vector、一维 Array、Map 和 OrderedMap 算法链。只统计经过筛选和切片后留下的元素。筛选使用映射值时，仍会先执行定宽类型转换和 `float32` 舍入。
- 有副作用的调用和可能触发运算错误的操作会保留。原生对象槽位可能为空时，提前返回前仍需检查。负数切片也可能需要额外遍历。普通 PHP 数组、`Countable` 和双参数 `count()` 的行为保持不变。

在 Windows x64、MSVC `/O2` 下，对 131,072 个 `uint32` 值判断匹配数量是否 `>= 10`。靠近开头就命中时，相比完整计数加速 302.92 倍。匹配项仅可能出现在最后 15 个位置时，加速 1.08 倍。两项数据均取 15 轮配对测试加速比的中位数。

#### 什么时候可以省去 map()

纯 `map()` 只改变元素的值，保留元素数量和键。TPC 先检查回调签名和定宽类型，再判断后面的步骤是否需要映射结果。

```php
$v = std::vector<uint8>([100, 200, 1]);
$total = $v->map(fn(uint8 $n): uint8 => $n * 10)->count();
$kept = $v->filter(fn(uint8 $n): bool => $n >= 100)
          ->map(fn(uint8 $n): uint8 => $n * 10)->count();
$large = $v->map(fn(uint8 $n): uint8 => $n * 10)
           ->filter(fn(uint8 $n): bool => $n > 220)->count();
echo $total, ' ', $kept, ' ', $large; // 3 2 1
```

- `$total` 直接读取源容器大小，时间复杂度为 O(1)，无需生成循环或映射闭包。`map(...)->isEmpty()` 同理。对于 `map(...)->slice(1, 2)->count()`，TPC 只计算切片边界，无需读取元素。
- `$kept` 只执行筛选并统计匹配数量，后面的乘法不影响计数。
- `$large` 的筛选条件依赖映射结果，因此保留乘法。转换为 `uint8` 后的值依次为 `232`、`208` 和 `10`，只有 `232` 通过筛选。后续条件使用 `float32` 结果时，同样会先舍入到单精度。

如果映射不影响要查询的键或下标，`keyExists()` 也可以省去映射。例如，`$prices->map(...)->keyExists('tea')` 可以直接查询原键。OrderedMap 后续只取 `keys()` 时，也能省去只改变值的映射。如果哈希表重建会影响可观察的遍历顺序，TPC 会保留重建步骤。

这项优化仅适用于符合条件的内联回调。带副作用的调用、通过 `std::func` 传入的回调和必要的原生对象参数非空检查都会保留。对含除法或取模的映射，TPC 保守地保留运算，不增加除零检查。把中间 Vector 保存到变量后，仍能读到映射后的值。可用 `benchmark/container-fusion/map-elision-workload.php` 与上一版已融合的实现对比。

#### 在筛选前后使用切片

Vector 和一维 Array 的 `slice()` 可以与其他操作融合。切片放在 `filter()` 前后，偏移量的计数方式不同。

```php
$v = std::vector<int>([1, 2, 3, 4, 5, 6, 7, 8]);
$sum = $v->slice(-4, -1)->reduce(fn(int $s, int $n): int => $s + $n, 0);
echo $sum; // 18

$page = $v->filter(fn(int $n): bool => $n % 2 === 0)
          ->slice(1, 2)
          ->map(fn(int $n): int => $n * 10);
// [40, 60]
```

- **先切片再筛选**时，输入长度已知，偏移量和长度可以是整型局部变量，也可以是负数。上例求和只读取 `5`、`6`、`7`。连续切片会逐步缩小同一段范围。直接调用 `slice($offset, $length)->count()` 或 `slice($offset, $length)->isEmpty()` 时，只需计算边界。
- **先筛选再切片**时，偏移量按通过筛选的元素计数。偏移量和长度均非负时，可以边筛选边取值。第二个例子跳过 `2`，处理 `4` 和 `6`，取满后就停止，连 `7` 都不需要读取。每次切片只统计到达该步骤的元素。省略长度时取到末尾。

切片后可以继续变换、累加或查询。每次 `map()` 仍在原来的位置转换定宽整数或将 `float32` 舍入到单精度。多次使用的切片仍是独立的 Vector，其中的原生对象仍指向同一实例。对原生对象容器，可以在无副作用的筛选前后切片。先切片按源容器的位置计数，先筛选则按命中项计数。

在 `slice-workload.php` 基准中，对中间一半元素求和加速了 2.36 倍。筛选偶数后取同样大小的分页求和，靠前的一页加速了 35.39 倍，最后一页加速了 1.11 倍。两页各有 8,192 个元素，只有前者可以跳过大部分遍历。

#### 使用动态分页参数

筛选后调用 `slice()` 时，可以直接传入 `int` 类型的函数参数或局部变量。在原生整数模式下，还支持简单的加、减、乘运算。下面的例子从第 1 页开始计数。

```php
function evenPage(std::vector<int> $v, int $page, int $size): std::vector<int> {
    return $v->filter(fn(int $n): bool => $n % 2 === 0)
             ->slice(($page - 1) * $size, $size)
             ->map(fn(int $n): int => $n * 10);
}

function main(): void {
    $v = std::vector<int>([1, 2, 3, 4, 5, 6, 7, 8]);
    $result = evenPage($v, 2, 2);
    echo $result->first(), ' ', $result->last(); // 60 80
}
```

TPC 在遍历前对每个边界参数求值一次。取第 2 页时偏移量为 2，先跳过符合条件的 `2` 和 `4`，再对 `6` 和 `8` 执行 `map()`。偏移量和长度均非负时，无需创建中间 Vector。长度为 0 时返回空页，省略长度时保留剩余所有匹配项。

偏移量和长度可以使用整数字面量或有明确类型的局部整数变量，正负数都支持。`slice($i++, $size)` 等带副作用的参数仍按原顺序求值，TPC 不会跨过该切片融合。

#### 取最后几个匹配项

负偏移从**筛选结果的末尾**向前计数。负长度表示去掉末尾指定数量的匹配项。结果仍按原顺序排列。

```php
$v = std::vector<int>([1, 2, 3, 4, 5, 6, 7, 8, 9]);
$tail = $v->filter(fn(int $n): bool => $n % 2 === 0)->slice(-2);
$middle = $v->filter(fn(int $n): bool => $n % 2 === 0)->slice(-3, -1);
echo $tail[0], ' ', $tail[1], "\n";     // 6 8
echo $middle[0], ' ', $middle[1], "\n"; // 4 6
```

满足条件的元素依次是 `2、4、6、8`。第一次切片取最后两项。第二次从倒数第三项 `4` 开始，去掉最后一项 `8`。长度为 0 时返回空 Vector。负偏移超过匹配总数时，从第一个匹配项开始取。

- 对 Vector、一维 Array 和 OrderedMap 投影，筛选后的第一个切片可以从末尾反向定位边界，再正向处理选中的范围。`slice(0, -2)` 可以很快找到截止位置，但处理保留下来的前面部分仍可能需要扫描几乎整个容器。
- 普通 Map 的投影只能正向遍历。后续切片也可能依赖前面切片的计数。遇到这些情况，TPC 会先正向统计匹配数，再按边界处理，无需保存全部匹配项。每次切片都按到达该步骤的元素重新计数。
- 定位边界时可能重复执行纯筛选条件和为它提供输入的映射。每一步仍保留定宽转换和 `float32` 舍入。定位尾部边界前，TPC 会先检查传给原生对象回调的槽位。回调有副作用或运算可能触发异常时，会保留原有求值顺序。

切片后的 `reduce()`、查询、下标读取和符合融合条件的 `foreach` 可以直接处理结果。多次使用切片时，仍会创建只包含所选元素的独立 Vector。

在本机 MSVC `/O2` 基准中，输入 262,144 个 `uint16`，取最后 1,024 个偶数求和，耗时从 691.670 µs 降到 6.995 µs。去掉最后 1,024 个偶数再求和，耗时从 1,330.175 µs 降到 568.090 µs。具体收益取决于匹配项的数量和分布。

#### 找到结果就停止遍历

在一次或多次 `filter()`、`map()` 后直接调用下列查询方法时，满足融合条件的链可以跳过剩余元素，无需创建结果 Vector。

| 查询 | 何时停止 | 没有匹配项 |
| --- | --- | --- |
| `first()` | 从头找到第一个通过筛选的元素 | 抛出 `UnderflowException` |
| `last()` | 从尾部找到第一个通过筛选的元素 | 抛出 `UnderflowException` |
| `isEmpty()` | 有一个元素通过筛选就返回 `false` | 返回 `true` |
| `contains($value)` | 找到相等的结果就返回 `true` | 返回 `false` |
| `indexOf($value)` | 找到相等的结果就返回它在结果序列中的下标 | 返回 `-1` |
| `keyExists($key)` | 确认结果中存在该下标或键就返回 `true` | 返回 `false` |
| `getOrDefault($key, $default)` | 找到该下标或键就返回对应的值 | 返回类型转换后的默认值 |

```php
$values = std::vector<uint8>([1, 100, 2, 200]);
$index = $values->filter(fn(uint8 $n): bool => $n >= 100)
                ->map(fn(uint8 $n): uint8 => $n * 10)
                ->indexOf(208);
echo $index; // 1
```

筛选后只剩 `100` 和 `200`，乘以 10 再转为 `uint8` 得到 `232` 和 `208`。`indexOf()` 从 0 开始计数，所以返回 `1`。`contains()` 和 `indexOf()` 按最终元素的存储类型转换查找值，沿用普通容器的比较规则。

如果查找值来自函数调用，TPC 会先完成前面的转换，再调用函数取得查找值。带副作用的回调仍会按原顺序执行，不会因提前命中而少调用。

#### 按下标或键查询

```php
$v = std::vector<int>([1, 2, 3, 4, 5, 6]);
$value = $v->filter(fn(int $n): bool => $n % 2 === 0)
           ->map(fn(int $n): int => $n * 10)
           ->getOrDefault(1, -1);
$found = $v->filter(fn(int $n): bool => $n % 2 === 0)->keyExists(3);
var_dump($value, $found); // int(40), bool(false)

$prices = std::map<string, int>();
$prices['tea'] = 12;
$price = $prices->filter(fn(int $n): bool => $n >= 10)
                ->getOrDefault('tea', 0);
echo $price; // 12
```

对 Vector 和一维 Array，查询使用**结果序列的下标**，从 0 开始计数。第一次查询跳过偶数 `2`，把 `4` 映射为 `40` 后就能停止。第二次查询要找第 4 个偶数，实际只有 3 个，因此返回 `false`。负下标按越界处理。

- 只有 `map()` 和 `slice()` 时，TPC 可以直接定位元素，`keyExists()` 只需检查边界。筛选后，只有到达查询步骤的元素才参与下标计数。
- Map 和 OrderedMap 的 `filter()`、`map()` 保留原键。上例可以先查找 `'tea'`，只对该键对应的值做判断。调用 `keys()` 或 `values()` 后，查询参数改为遍历顺序中的下标。TPC 会保留维持该顺序所需的哈希表重建步骤。
- `getOrDefault()` 先求出键，再对默认值求值一次，即使命中也会计算默认值。默认值会转换成最终的存储类型，包括定宽整数和 `float32`。键或默认值中有函数调用、变量修改时，查询仍分阶段执行。如果原生对象槽位可能为空，TPC 会在查找键之前检查传给第一个对象回调的槽位。

在 `benchmark/container-fusion/lookup-workload.php` 中，靠前命中时只需检查 1,048,576 个输入中的前 16,385 个，`getOrDefault()` 和 `keyExists()` 分别加速约 197.96 倍和 149.01 倍。需要遍历全部输入才能确认未命中时，分别加速约 2.85 倍和 2.39 倍。实际收益取决于多早能找到目标位置。

#### 直接处理 Map 和 OrderedMap 的键或值

如果只需要消费键或值，可以直接在 `keys()` 或 `values()` 后串联算法。对于标量容器，TPC 可以逐项读取键或值，省掉中间 Vector。多次使用 `keys()` 或 `values()` 的结果时，仍会得到独立的 Vector。

```php
$prices = std::orderedMap<string, uint16>();
$prices['pear'] = 8;
$prices['apple'] = 12;
$prices['lime'] = 3;

$names = $prices->filter(fn(uint16 $p): bool => $p >= 8)->keys();
echo $names->first(); // apple

$total = $prices->values()
                ->map(fn(uint16 $p): uint16 => $p * 2)
                ->reduce(fn(int $sum, uint16 $p): int => $sum + $p, 0);
echo $total; // 46
```

第一条链按键顺序筛选价格，把符合条件的键直接写入结果 Vector。第二条链依次读取价格、翻倍并累加，不创建临时容器。内联闭包的定宽参数要与当前元素的存储类型一致。`keys()` 后使用键类型，`values()` 后使用值类型。

| 写法 | 融合规则 |
| --- | --- |
| Map 或 OrderedMap 先调用 `keys()`、`values()` | 后续可融合 `slice()`、`filter()`、`map()`、累加、计数和查询。`keys()->count()` 和 `values()->isEmpty()` 等直接读取源容器大小。 |
| OrderedMap 直接调用 `filter()`、`map()` | 按键顺序处理值，保留原键及其存储类型。可以继续累加、查询或提取键和值。 |
| Map 直接调用 `filter()`、`map()` | 以 `count()`、`isEmpty()`、`contains()`、`keyExists()`、`getOrDefault()` 结束时可以省去中间 Map。其他情况会保留可能改变遍历顺序的重建步骤，之后仍可融合提取键或值的操作。 |

普通 Map 没有固定的遍历顺序。`$map->values()->last()` 返回当前遍历顺序中的最后一个值，需要正向扫描整张表。若业务依赖键顺序，请使用 OrderedMap。动态值和带副作用的回调仍走原有分阶段路径。

#### 对提取的键或值切片

在 `keys()` 或 `values()` 后直接调用 `slice()` 取一页数据，可以省去复制全部键或值的开销。即使 Map 使用字符串键，偏移量也表示从 0 开始的整数位置，长度表示要取的元素个数。

```php
$prices = std::orderedMap<string, uint16>();
$prices['tea'] = 12;
$prices['apple'] = 8;
$prices['milk'] = 10;
$prices['pear'] = 9;

$page = $prices->keys()->slice(1, 2);
echo $page->first(), ' ', $page->last(), "\n"; // milk pear

$total = $prices->values()->slice(-2)
                ->reduce(fn(int $sum, uint16 $n): int => $sum + $n, 0);
echo $total; // 21
```

OrderedMap 按键顺序依次访问 `apple`、`milk`、`pear`、`tea`。第一个示例得到独立的 Vector，包含 `milk` 和 `pear`。求和示例直接累加最后两个价格（`9 + 12`），无需创建完整的值列表或切片 Vector。

- **Map** 按哈希表当前的遍历顺序从头跳过指定数量的元素，取满即可停止。取最后一页仍可能需要扫描整张表。如果前面的操作会重建哈希表，TPC 会先保留该重建步骤，再按新表的顺序选取元素。
- **OrderedMap** 在边界已知时可以从较近的一端定位，输出顺序保持不变。两种容器直接调用 `keys()->slice(1, 2)->count()` 时，都只需根据容器大小计算切片长度。
- 筛选前的负偏移和负长度按投影总长度计算。筛选后按匹配项计数，遵循相同的[动态分页规则](#使用动态分页参数)。带副作用的参数仍按原顺序求值。
- 对原生对象的值列表切片时，结果元素仍指向原来的对象。即使元素位于请求的页面之外，TPC 也会保留必要的原生对象参数检查。

在 `benchmark/container-fusion/projection-slice-workload.php` 的 65,536 个元素中，每页取 1,024 个元素求和。Map 靠前的一页加速约 41.13 倍，最后一页约 1.23 倍。OrderedMap 对应的结果为 72.61 倍和 60.14 倍。实际耗时受哈希表布局和分页位置影响。

#### 用 `[]` 读取一个结果

如果要求指定位置或键必须存在，可以直接在调用链后使用下标。满足融合条件时，TPC 只读取需要的元素，省去存放结果的临时容器。

```php
$v = std::vector<uint8>([1, 100, 2, 200]);
$first = $v->map(fn(uint8 $n): uint8 => $n * 10)[1];
$second = $v->filter(fn(uint8 $n): bool => $n >= 100)
            ->map(fn(uint8 $n): uint8 => $n * 10)[1];
echo $first, ' ', $second, "\n"; // 232 208
```

第一次读取只对下标 `1` 的元素执行映射。第二次按过滤后的顺序从 0 编号，下标 `1` 对应第二个匹配项 `200`。两次乘法的结果都先按返回类型 `uint8` 截断。`float32` 同样保留每一步的舍入。

- Vector 和一维 Array 的 `map()` 保持元素位置。过滤前的切片可以直接调整起始位置。算法步骤数固定时，这些读取的时间复杂度为 O(1)。经过 `filter()` 后，TPC 会依次扫描，找到目标匹配项就停止。
- Map 和 OrderedMap 保留原键时，直接按键查找并检查对应条目。经过 `keys()` 或 `values()` 投影后，`[1]` 表示遍历顺序中的第二项。若普通 Map 重建可能改变顺序，仍会先完成重建。
- 序列下标越界会抛出 `Error`，错误信息包含下标和结果的实际长度。即使下标为负数，也可能需要统计全部匹配项。映射的键不存在或对应条目被过滤掉时，也会抛出 `Error`。允许查找失败时可用 `getOrDefault()`。

融合要求使用无副作用的内联闭包，下标也不能有副作用，例如可以使用字面量或有明确类型的局部变量。遇到 `[$i++]` 或 `[nextIndex()]` 时，TPC 会先算完调用链，再计算下标。原生对象槽位可能为空时，仍会先检查所有需要访问的槽位。写入和引用操作仍遵循原有规则。

在 Windows x64、MSVC `/O2` 下，对 262,144 个 `uint16` 元素执行 `map()` 后读取一项，耗时从 848.9 µs 降到 29.7 ns。先过滤出偶数时，读取下标 1,024 附近的结果从 791.46 µs 降到 1.83 µs，读取末尾附近的结果从 752.04 µs 降到 253.98 µs。每次查询都重新执行调用链。

#### 直接用 `foreach` 遍历算法结果

如果只需要累加或取前几项，可以把调用链直接写在 `foreach` 中。满足条件时，TPC 会把容器算法和循环体合成一次遍历，省去存放结果的临时容器。

```php
$v = std::vector<uint8>([1, 100, 2, 200, 3]);
$sum = 0;
foreach ($v->filter(fn(uint8 $n): bool => $n >= 100)
           ->map(fn(uint8 $n): uint8 => $n * 10) as $i => $value) {
    $sum += $value;
    if ($i === 1) {
        break;
    }
}
echo $sum, "\n"; // 440
```

前两个满足条件的元素是 `100` 和 `200`。乘以 10 后，`map()` 按返回类型 `uint8` 截断为 `232` 和 `208`，循环体再把它们相加。`float32` 也会在每一步按声明精度舍入。闭包在循环开始前按值捕获变量，循环体修改同名变量不会改变已捕获的值。

- Vector、一维 Array 和 `keys()`、`values()` 的投影结果从 0 连续编号。被过滤的元素不占编号，`continue` 会用掉当前编号。保留键的 OrderedMap 仍使用原键。
- `break` 和 `return` 会立即停止遍历。结果为空时，已有的键和值变量保持不变。
- 回调需要是无副作用的内联闭包，循环按值遍历。循环体可以操作局部标量，也可以读取当前原生对象的标量属性。过滤前后的切片都可以使用运行时参数和负数边界。

如果循环体调用函数、输出内容或通过别名写入，TPC 会先算完调用链。例如，在循环中清空源容器不会丢掉剩下的结果。原生对象槽位可能为空时也会先完成检查，避免 `break` 掩盖后面未初始化的槽位。普通 Map 重建后顺序可能改变，需要按当前顺序直接遍历时，可以先用 `keys()` 或 `values()` 投影。

在 Windows x64、MSVC `/O2` 下，遍历 262,144 个 `uint16` 元素并累加全部命中项，耗时从使用临时 Vector 时的 639.122 µs 降到 371.673 µs（1.72 倍）。命中 1,024 项后退出的耗时从 607.920 µs 降到 1.645 µs。这个用例的前 1,024 项恰好全部命中，命中项稀疏时需要扫描更多元素。

#### 在 `foreach` 中动态选择分页

可以在 `slice()` 中直接计算偏移量，在指定页和最后几项之间切换。符合融合条件时，循环无需为每一步创建临时 Vector。

```php
$v = std::vector<int>([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]);
$page = 2;
$size = 2;
$fromEnd = false;
$sum = 0;
foreach ($v->filter(fn(int $n): bool => $n % 2 === 0)
           ->slice($fromEnd ? -$size : ($page - 1) * $size, $size)
           ->map(fn(int $n): int => $n * 10) as $i => $value) {
    $sum += $value;
    if ($i === 0) {
        break;
    }
}
echo $sum, "\n"; // 60
```

筛选出的偶数是 `2、4、6、8、10`。每页两项，第 2 页是 `6、8`。页内第一个键为 `0`，所以累加 `60` 后就退出循环。把 `$fromEnd` 改为 `true`，就会选中最后两项 `8、10`，输出 `80`。

- 源容器只求值一次，偏移量和长度在进入循环前确定。循环中修改 `$page` 或 `$size` 不会改变当前页。空页不会覆盖已有的键和值变量。
- 偏移量和长度都可以用三元表达式选择。条件可以是有明确类型的布尔变量或整数比较，两条分支都应为整数表达式。条件和分支均不能有副作用。遇到 `slice(nextOffset(), $size)` 这样的函数调用，TPC 会保留原来的求值顺序。
- 数据源可以是局部容器、定长数组中的一行、原生类的容器属性，或函数和方法返回的容器。使用 `$rows[$i++]` 时，先选行，再让切片参数或闭包读取 `$i`。临时源容器在整个循环期间保持有效。
- `break` 和 `return` 会停止正向遍历。使用负偏移时，可能还需要先扫描并定位页面。如果循环体可能通过函数调用或别名修改源容器，TPC 会在进入循环前先算出结果。

在本机 MSVC `/O2` 基准中，输入 262,144 个 `uint16`，用条件表达式选页后处理 1,024 个偶数，耗时从 781.600 µs 降到 6.550 µs。处理 16 项后提前退出，耗时从 673.293 µs 降到 3.143 µs。直接使用整数变量作为偏移量的写法此前已支持融合。

#### 读取原生对象的属性

Vector、一维 Array、Map 和 OrderedMap 可以在同一次遍历中筛选原生对象、读取标量属性并累加。Map 仍遵守上面的遍历顺序限制。

```php
#[Native]
class Sample {
    public uint8 $id;
    public function __construct(int $id) {
        $this->id = $id;
    }
}

function main(): void {
    $rows = std::vector<Sample>();
    $rows->push(new Sample(100));
    $rows->push(new Sample(200));
    $sum = $rows->filter(fn(Sample $r): bool => $r->id >= 100)
                ->map(fn(Sample $r): uint8 => $r->id * 10)
                ->reduce(fn(int $s, uint8 $n): int => $s + $n, 0);
    echo $sum; // 440
}
```

两个对象都通过筛选。`map()` 将 `1000` 和 `2000` 分别转换成 `uint8` 的 `232` 和 `208`，再用 `int` 累加得到 `440`。整个过程无需创建筛选后的对象容器或保存映射结果的 Vector。

- 可以直接读取闭包参数的公开、非空、无读取钩子的标量实例属性，包括定宽整数和 `float32`。可以按值捕获原生对象，用 `===` 或 `!==` 比较对象身份。
- `filter()` 和原样返回参数的 `map(fn(Sample $r): Sample => $r)` 保留同一个对象。结果容器独立，修改其中对象的属性会影响持有同一对象的其他变量。编译器保留必要的非空检查和 GC 根保护。
- `count()` 和使用标量累加器的 `reduce()` 可以与前面的步骤融合。下标读取、`keyExists()` 和 `getOrDefault()` 也支持原生对象融合。
- 写属性、调用方法、创建或克隆对象、读取嵌套对象属性以及使用对象累加器时，保留相应的分阶段执行。

#### 什么时候能省去非空检查？

沿用上面的 `Sample` 类。这里每个元素都由 `new Sample(...)` 创建。TPC 找到 ID 为 `10` 的对象就可以停止，无需预先扫描其余指针。

```php
$items = std::vector<Sample>();
for ($i = 0; $i < 200; ++$i) {
    $items->push(new Sample($i));
}
$hit = $items->filter(fn(Sample $r): bool => $r->id >= 10)->first();
echo $hit->id; // 10
```

- TPC 跟踪函数体内创建的局部 Vector、一维 Array、Map 和 OrderedMap。空 Vector 没有空槽位。指定长度的 Vector 和定长 Array 则含有未初始化的槽位。用 `fill(new Sample(0))` 会让所有槽位共享同一对象。需要不同对象时，可以按常量下标逐个赋值。
- 直接写入 `new` 或 `clone` 的结果可以证明该槽位非空，循环中追加元素也适用。融合后，短路查询和 `foreach` 可以省去预扫描，完整遍历可以省去逐个元素的回调参数检查。
- 作为参数传入的容器和对象属性中的容器保留检查。把局部容器传给其他函数、调用 `resize()` 或写入可能为空的值后，TPC 会停止使用之前的结论。即使第一项就命中，后面的空槽位仍应触发 `Error`。结果为空时，`first()` 仍抛出 `UnderflowException`。

在 Windows x64、MSVC `/O2` 下，从含有 131,072 个对象的 Vector 中查找靠近开头的首个匹配项，省去预扫描后耗时 0.200 µs，保留预扫描时为 83.963 µs。统计全部匹配项时，两者分别为 237.944 µs 和 500.481 µs。两版都已融合，耗时取 15 轮配对测试的中位数。命中靠后或未命中时，仍需访问大部分或全部元素。

#### 用对象变量填充容器

可以先创建对象、设置属性，再将变量写入容器。下面的循环每次都在 `push()` 前创建一个新的 `Sample`，因此 TPC 能证明写入的每个对象都非空。

```php
$ids = std::vector<int>([2, 8, 15]);
$items = std::vector<Sample>();
foreach ($ids as $id) {
    $item = new Sample(0);
    $item->id = $id;
    $items->push($item);
}
$hit = $items->filter(fn(Sample $r): bool => $r->id >= 8)->first();
echo $hit->id; // 8
```

- 用 `new` 或 `clone` 给局部变量赋值后，可将它用于 `push()`、`insert()`、`fill()`、下标写入和字面量初始化。TPC 还可以识别函数体顶层的简单赋值，例如 `$copy = $item`。修改属性时对象身份不变。之后给 `$item` 重新赋值，也不会替换容器里已经存入的对象。
- 非空对象参数（例如 `Sample $seed`）在函数入口接受检查。只要参数仍指向该对象，就可以用 `$items->fill($seed)` 填充局部容器，所有槽位共享一个对象。传入整个容器时，容器参数的类型无法保证每个槽位都非空。
- 可空参数、未证明非空的属性值、仅在部分分支创建的对象，以及在下一轮循环可能变成 `null` 的变量，都保留检查。变量可能通过引用被修改时，TPC 也会停止使用之前的非空结论。

在 Windows x64、MSVC `/O2` 下，通过局部变量向 Vector 写入 131,072 个对象后查找靠近开头的匹配项，单次耗时从 165.825 µs 降至 0.219 µs。统计全部匹配项时，从 600.913 µs 降至 279.350 µs。数据取 15 轮配对测试的耗时中位数，实际收益取决于查询能多早停止。

#### 原生对象的短路查询

沿用上例中的两个 `Sample` 对象。筛选后只留下 ID 为 `200` 的对象。它的位置从 `1` 变为 `0`，仍然是原来的对象。

```php
$target = $rows[1];
$first = $rows->filter(fn(Sample $r): bool => $r->id > 100)->first();
$index = $rows->filter(fn(Sample $r): bool => $r->id > 100)->indexOf($target);
var_dump($first === $target, $index); // bool(true), int(0)
```

对于无副作用的内联回调，TPC 可以直接查询结果，省去保存筛选或映射结果的 Vector。结果为对象时，`first()` 和 `last()` 返回原对象。结果为空时，两者都抛出 `UnderflowException`。`isEmpty()` 找到第一项就可以返回 `false`。

- `contains($target)` 和 `indexOf($target)` 按对象身份比较。另一个 ID 相同的对象不会命中。未命中时，两者分别返回 `false` 和 `-1`。如果先映射为标量，比较前仍会按每一步的声明完成定宽整数转换和 `float32` 舍入。
- 槽位可能为空时，TPC 会在搜索前扫描传给第一个原生对象回调的指针。即使第一项就命中，后面的未初始化槽位仍会触发 `Error`。`map(...)->isEmpty()` 可以省略无用的映射计算，也会保留这项检查。扫描耗时随输入槽位数线性增长。先调用 `slice()` 可以将检查限制在切片范围内。没有对象回调的单纯投影不会增加这项检查。
- 建议用局部变量传入查找值。如果查找值由函数计算，或回调会修改对象，TPC 会保留原来的求值顺序。普通 Map 可以先用 `values()` 投影再筛选，按当前迭代顺序查找。OrderedMap 保留键顺序。

在 Windows x64、MSVC `/O2` 下，用 `indexOf()` 按对象身份查找 131,072 个原生对象中筛选后的第 1,024 项，融合后耗时 82.64 µs，使用临时 Vector 时为 2,367.96 µs。未命中时分别为 337.34 µs 和 2,395.78 µs。融合后的耗时均包含完整的指针检查。

#### 按下标或键查找原生对象

确定元素存在时用 `[下标]`，只需判断是否存在时用 `keyExists()`，允许查找失败时用 `getOrDefault()`。沿用上面的 `Sample` 示例，只有 ID 为 `200` 的对象通过筛选。

```php
$fallback = new Sample(0);
$row = $rows->filter(fn(Sample $r): bool => $r->id > 100)[0];
$exists = $rows->filter(fn(Sample $r): bool => $r->id > 100)->keyExists(1);
$other = $rows->filter(fn(Sample $r): bool => $r->id > 100)
              ->getOrDefault(1, $fallback);
var_dump($row === $rows[1], $exists, $other === $fallback);
```

依次输出 `true`、`false`、`true`。筛选后的第 0 项指向原来的第二个对象。下标 `1` 已经不存在，所以最后一次查询返回传入的 `$fallback` 对象。三次查询分别执行。

- 对于 Vector 和一维 Array，无副作用的 `map()` 保留元素位置。TPC 可以只映射目标元素，调用 `keyExists()` 时还可以省略映射计算。`filter()` 的命中项从 0 重新编号。下标越界时抛出 `Error`，错误信息包含筛选后的实际元素数，负下标也遵循这一规则。
- Map 和 OrderedMap 保留原键。TPC 可以先定位键，再对该项应用筛选条件。没有通过筛选的项按缺键处理。调用 `keys()` 或 `values()` 后，下标表示迭代顺序中的位置。
- 槽位可能为空时，TPC 会在提前返回前检查传给第一个原生对象回调的槽位。即使未命中或省略了映射计算，也会执行这次线性扫描。先调用 `slice()` 可以缩小检查范围。没有对象回调时，值为 `null` 的已有槽位仍然存在，`getOrDefault()` 会返回 `null`。
- 默认值必须与结果类型匹配。对象结果可以直接传入局部原生对象或 `null`。即使命中，`getOrDefault($i, makeFallback())` 也会计算一次默认值。参数可能有副作用时，TPC 会保留中间结果。

在 Windows x64、MSVC `/O2` 下，筛选 131,072 个原生对象后读取下标 `1023`，融合后耗时 79.50 µs，使用临时 Vector 时为 2,303.90 µs。`getOrDefault()` 查询最后一个命中项之后的位置时，两者分别耗时 283.26 µs 和 2,280.28 µs，均包含指针检查。

#### 筛选原生对象后切片

沿用上面 ID 为 `100` 和 `200` 的两个 `Sample` 对象。要取最后两个符合条件的对象，可以把 `slice(-2, 2)` 放在 `filter()` 后面。

```php
$rows->push(new Sample(50));
$rows->push(new Sample(150));
$offset = -2;
$page = $rows->filter(fn(Sample $r): bool => $r->id >= 100)
             ->slice($offset, 2);
var_dump($page[0] === $rows[1]); // bool(true)

$sum = $rows->filter(fn(Sample $r): bool => $r->id >= 100)
            ->slice($offset, 2)
            ->map(fn(Sample $r): uint8 => $r->id * 10)
            ->reduce(fn(int $s, uint8 $n): int => $s + $n, 0);
echo $sum; // 428
```

筛选后留下 ID 为 `100`、`200`、`150` 的三个对象。切片按原顺序取出 `200` 和 `150`，下标从 0 开始。结果 Vector 拥有独立的槽位，仍指向原对象。第二次查询在 `map()` 返回时把 `2000` 和 `1500` 按 `uint8` 截断为 `208` 和 `220`，再相加得到 `428`。

- 回调是无副作用的内联闭包时，TPC 可以只把选中的对象写入结果 Vector。直接接上 `count()`、使用标量累加器的 `reduce()`、查询方法或下标读取，还可以省去切片容器。每条调用链独立执行。
- 偏移量和长度可以使用有明确类型的局部整数。负长度表示从末尾排除相应数量的命中项。取尾部或多次切片时，可能需要额外扫描来定位边界。Map 和 OrderedMap 可先用 `values()` 投影，再按迭代位置切片。普通 Map 重建后顺序可能改变。
- `slice(0, 2)->filter(...)` 最多把两个对象交给筛选回调。槽位可能为空时，`filter(...)->slice(0, 2)` 会先检查传给筛选回调的所有指针。即使页面为空，后面的未初始化槽位仍会触发 `Error`。这一步的耗时随输入规模线性增长。
- 回调写属性或通过函数计算切片参数时，TPC 会保留原有求值顺序。定宽整数转换和 `float32` 舍入仍在每一步声明的类型边界上执行。

在 Windows x64、MSVC `/O2` 下，筛选 131,072 个原生对象并返回最后 1,024 个匹配项，融合后耗时 176.46 µs，使用临时 Vector 保存全部命中项时为 2,536.40 µs。将末页映射为 `uint16` 再求和，两者分别耗时 183.92 µs 和 2,567.28 µs。以上耗时均包含指针检查。

#### 用 `foreach` 遍历原生对象

沿用上例中的 `$rows`，可以直接读取符合条件的对象。循环变量指向原对象，即使多个对象的 `id` 相同，也可以用 `===` 判断它们是否为同一个对象。

```php
$sum = 0;
foreach ($rows->filter(fn(Sample $r): bool => $r->id >= 100) as $i => $row) {
    $sum += $row->id;
    if ($i === 0) {
        break;
    }
}
echo $sum; // 100
```

TPC 可以将命中的对象直接交给循环，省去保存筛选结果的 Vector。原样返回参数的 `map(fn(Sample $r): Sample => $r)` 保留原指针。映射为标量时，例如 `map(fn(Sample $r): uint8 => $r->id * 10)`，每项先按 `uint8` 截断，再交给循环。普通 Map 可先调用 `values()`，按当前顺序遍历。OrderedMap 可以保留原键。

- 槽位可能为空时，TPC 会在首次给循环的键和值赋值前检查传给第一个原生对象回调的槽位。这一步只扫描指针。即使循环提前 `break`、`return`，或回调后切片长度为零，后面未初始化的槽位仍会触发 `Error`。
- 需要扫描时，`slice(0, 1)->filter(...)` 只检查第一个槽位，`filter(...)->slice(0, 1)` 会检查全部输入。单独切片或投影不会增加回调参数检查。
- 循环体直接读取属性时，限制与回调相同。如果写属性或调用方法，TPC 会先生成结果容器。这样，即使两个槽位指向同一个对象，处理第一项时修改属性也不会改变第二项的筛选结果。

在 Windows x64、MSVC `/O2` 下，筛选 131,072 个原生对象并累加命中的 65,536 个 ID，融合后耗时 655.49 µs，使用临时 Vector 时为 2,787.05 µs。处理前 1,024 个匹配项后退出，两者分别耗时 86.02 µs 和 2,315.46 µs。两组融合结果均包含完整的指针检查。

### 如何清空容器

```php
$scores = std::vector<int>([80, 95]);
$scores->clear();
$scores[] = 100;
echo $scores[0];  // 100
```

Vector、Map 和 OrderedMap 清空后长度为 0。共享容器的其他变量也会看到这个变化。定长 Array 保留各维长度，元素重置为初始值。遍历可变长容器时不能清空它。

### 如何提前释放容器

对未共享的局部存储，`unset($scores)` 立即释放容器存储。对共享的 Box，它解除当前变量的绑定。其他变量仍可使用同一个容器。最后一个引用释放时，容器随即销毁。重复调用 `unset()` 是安全的。

```php
<?php
function main(): void
{
    $scores = std::vector<int>([80, 95]);
    $alias = $scores->toStdVector<int>();

    unset($scores);
    var_dump(isset($scores), empty($scores)); // false, true
    echo count($alias), "\n";                 // 2

    $alias->clear();
    var_dump(isset($alias), empty($alias));   // true, true
    unset($alias);
}
```

`clear()` 会修改共享容器的内容，并保留变量与容器的绑定。`unset($scores[0])` 只操作一个元素。遍历某个变量期间，不能对该变量执行 `unset()` 或重新绑定。

### 可以直接读取函数返回的容器吗？

如果 `items()` 返回 `std::vector<int>`，可以直接写 `items()[0]`、`count(items())` 或 `foreach (items() as $item)`。每处调用只执行一次。需要多次读写同一份数据时，先写 `$items = items();`。

### 删除后，长度会变吗？

- Vector 和 Array 中，`unset($scores[0])` 把该位置恢复为元素类型的默认值。整数会变成 `0`，长度不变，后面的元素也不会前移。
- Map 和 OrderedMap 中，`unset($scores['bob'])` 删除这条记录。如果这个键原来存在，长度就会减一。
- 在 `foreach` 中可以修改已有元素。要追加元素、插入新键或删除键，请等遍历结束再操作。通过另一个指向同一容器的变量修改结构也会受到这个限制。

### 数据不匹配时怎么处理？

编译器能确定的类型错误会在编译时报告。从运行时数据构造容器时，要区分两种异常。

- `TypeError` 表示类型不对。例如，把字符串 `'80'` 放进整数向量，或用字符串键导入整数键映射。导入时按 PHP 实际保存的键检查，数字字符串 `'0'` 可能已经变成整数 `0`。
- `ValueError` 表示数组的结构不合要求。例如，给长度为 3 的 Array 传入了只有两个元素的 PHP 数组变量。

运行时传入的空 PHP 数组也属于列表。要创建一个空的字符串键映射，直接写 `std::map<string, int>()`。

### 如何保存回调？

标准容器不支持将 `std::func` 作为元素类型。可以用 `Closure` 保存闭包，再用 `toStdFunc` 恢复签名。

```php
<?php
function main(): void
{
    $callbacks = std::map<int, Closure>();
    $callbacks[1] = fn(string $s, int $n): bool => strlen($s) === $n;
    $check = $callbacks[1]->toStdFunc<(string, int): bool>();
    var_dump($check('ok', 2)); // bool(true)
}
```

写入时只检查值是否为闭包。取出后，若[回调签名](std-func.md)不匹配，`toStdFunc` 会抛出 `TypeError`。

如果所有回调都要使用同一个签名，可以把回调声明为[类属性](std-func.md)，再用 `std::map<int, FnObject>` 保存对象。

### 声明和传参有哪些限制？

- 用独立赋值语句绑定普通容器局部变量。不能用任意动态值、`null` 或 PHP 数组覆盖它。要从 PHP 数组创建新容器，请显式调用构造方法。
- 参数和返回值的容器种类、键类型、元素类型及各维长度必须匹配。Vector 的初始长度不属于类型。实现接口或重写方法时也要保持参数的泛型类型一致。
- 普通容器参数不支持 `&`、默认值、可变参数或构造器属性提升。修改元素会影响调用方。对形参执行 `unset()` 或重新绑定到同类型容器，只影响函数内的形参。优先直接调用函数或方法，动态调用可能将参数转换成 PHP 数组。
- 容器属性、List 和 Dict 不允许整体 `unset()`。保存 Native Object 的容器另有[所有权规则](native-class.md)。

### 高精度数值和流

```php
<?php
declare(strict_types=1);

function main(): void
{
    // BigInt vector —— 写入时 int 字面量自动转换为 BigInt
    $bigVec = std::vector<bigint>();
    $bigVec[] = 99;
    $bigVec[] = std::bigInt("12345678901234567890");
    var_dump($bigVec[0]->toString());  // "99"

    // BigFloat map —— key 为 int，value 为 BigFloat
    $bigMap = std::orderedMap<int, bigfloat>();
    $bigMap[0] = 3.14;
    $bigMap[1] = 2.71;
    var_dump($bigMap[0]->toString());

    // Decimal array —— 定长 Decimal 数组
    $decArray = std::array<decimal, 3>();
    $decArray[0] = 0.1;
    $decArray[1] = 0.2;
    var_dump($decArray[0]->toString());  // "0.1"

    // Stream vector —— 存放多个流资源
    $streamVec = std::vector<stream>();
    $fp = fopen('php://memory', 'w+');
    $fp->write('hello');
    $fp->seek(0);
    $streamVec[] = $fp;
    var_dump($streamVec[0]->read(5));
    $streamVec[0]->close();
}
```

写入高精度数值时，编译器会根据目标类型插入转换。取出元素后可以直接调用相应的[关键词方法](keyword-method.md)。

## 内部实现

### C++ 类型对照

| 容器 | PHPX 类型 | 底层存储 |
| --- | --- | --- |
| Vector | `php::StdVector<T>` | `std::vector<T>` |
| Array | `php::StdArray<T, N>` | `std::array<T, N>` |
| Map | `php::StdMap<K, V>` | PHPX Swiss Table |
| OrderedMap | `php::StdOrderedMap<K, V>` | `std::map` |

Map 用哈希表存储，平均查找复杂度为 O(1)。OrderedMap 维护键的顺序，查找复杂度为 O(log n)。字符串键按字节比较。多维 Array 用嵌套的定长数组表示。

Map 默认使用 Swiss Tables。编译时给 `tpc` 加上 `-D PHPX_USE_SWISS_MAP=0` 可以切换到 `std::unordered_map`，移除该选项或设为 `1` 即可切回。两种实现的内存布局不同，共享 Map 的代码和扩展必须使用相同的设置并一起重新编译。不要依赖 Map 的遍历顺序。

### 局部容器何时可以省去 Box

当容器元素为整数、浮点数、布尔值或字符串，并且编译器能证明所有操作都在局部完成时，TPC 可以直接使用 C++ 存储。例如下标读写、按值遍历、`count()` 和 `jsonEncode()`。循环中反复创建的私有 Vector 在容量不可观察时还可以复用小缓冲区。

如果只有部分分支需要共享句柄，TPC 可以等到首次走到共享操作时再注册 Zend 资源。注册时容器地址不变，无需复制元素。之后即使原变量重新绑定，已有别名也能继续使用原容器。

### 共享容器的工作原理

下面摘取 `addScore()` 示例中创建向量的 C++ 代码。

```cpp
php::Var scores = php::Var(new php::StdContainerBox<php::StdVector<php::Int>>(1));
auto &scores_ref = scores.toBox<php::StdContainerBox<php::StdVector<php::Int>>>()->container;
```

`scores` 持有 Box，`scores_ref` 引用里面的向量。函数传递和返回的是 Box 句柄，所以不需要逐个复制元素。示例中的 `1` 是编译器分配的类型编号。函数入口和类型恢复时会校验编号，类型不匹配会抛出 `TypeError`。

对于可能尚未赋值、会重新绑定或允许 `unset()` 的局部变量，TPC 用一个指针记录当前绑定。未绑定时无需分配占位容器。TPC 能证明变量已绑定时会省去检查，例如赋值成功后的连续读取、`isset()` 成立的分支，以及所有分支都完成赋值之后的读取。

### 元素的存储类型

| 类型符号 | 映射类型 | C++ 存储 |
|---------|---------|----------|
| `int` | `php::Int` | `php::Int` |
| `int8` / `int16` / `int32` | `php::Int` | `int8_t` / `int16_t` / `int32_t` |
| `uint8` / `uint16` / `uint32` / `uint64` | `php::Int` | `uint8_t` / `uint16_t` / `uint32_t` / `uint64_t` |
| `float32` | `php::Float` | `float` |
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
| `ClassName` | `php::Object`（带类信息） | `php::Object` |
