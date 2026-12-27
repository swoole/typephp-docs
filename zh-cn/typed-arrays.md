# 强类型 PHP 数组

`std::list<T>` 和 `std::dict<K, V>` 使用普通 PHP 数组存储，保留写时复制。它们与 [Std 容器](std-containers.md)共享[泛型语法](generics.md)，传参和修改行为各有不同。两者的键和值都不支持定宽整数或 `float32`。需要定宽存储时，可使用 `std::vector<uint8>` 或 `std::map<uint16, float32>`。

## 声明和索引

```php
$list = std::list<int>();
$list[-5] = 10;
$list[100] = 20;
$list[] = 30; // PHP 追加规则，此处键为 101

$dict = std::dict<int, string>();
$dict[-5] = 'hello';
$dict[100] = 'world';
// $dict[] = 'no'; // 编译错误：dict 必须显式提供键

class MyUser { public int $id = 0; }
$users = std::list<MyUser>();
$users[] = new MyUser();
```

list 的键固定为整数，允许负数、不连续和稀疏索引，不进行 vector 式边界检查。整数键 dict 使用相同的 PHP 索引行为，但操作契约不同：只有 list 允许 `[]` 追加，两者不是同一种参数类型。

`dict` 的键限 `int` 和 `string`。两种数组的值类型均支持 `int`、`float`、`bool`、`string`、`array`、`object`、`any` 和具体的 Zend 类名。普通 PHP 数组不能保存 Native Object。

保留 PHP 数组的底层键规则，例如字符串 `'123'` 会存为整数键。TypePHP 在字符串键 dict 的 `foreach` 取键时生成 `str` 转换，保证循环中的 key 为声明的字符串类型，不修改 phpx 或 PHP 数组机制。`array_keys()` 等内置函数仍返回普通 PHP 结果。

## 从现有值转换

泛型构造与对应的关键词方法执行相同的转换。以下两组写法均可使用。

```php
$raw = [4, 5];
$list = std::list<int>($raw);
$other = $raw->toStdList<int>();
$list[] = 6;

$counts = ['alice' => 2];
$dict = std::dict<string, int>($counts);
$otherDict = $counts->toStdDict<string, int>();
$dict['bob'] = 3;

$copy = $list->toStdList<int>(); // 同契约：普通数组赋值，保留写时复制
```

若来源已经是完全相同契约的 `std::list` 或 `std::dict`，转换等同于赋值，不遍历元素。普通数组会在运行时逐项检查 key 和 value，要求与声明类型严格匹配；不匹配时抛出 `TypeError`。其他值先执行 `toArray()`，再按普通数组校验。泛型写作 `std::list<MyUser>($raw)`，对应的关键词方法写作 `$raw->toStdList<MyUser>()`。这两种写法都会检查元素是否为该类或其子类的实例。来源数组不会被修改。

普通数组中的引用元素会按转换时的值复制。之后修改外部变量不会改变 List 或 Dict 中的元素。对象仍然指向同一个实例。没有引用元素时，数组继续使用写时复制。

List 和 Dict 也支持 `count()`、`isEmpty()`、`keyExists()`、`contains()`、`getOrDefault()` 和 `copy()`。详见[查询和复制容器](std-containers.md#查询和复制容器)。

单参数 `contains($value)` 会检查元素类型并严格比较。List 和 Dict 还保留 PHP 数组的 `contains($value, $strict)`，对应 `in_array($value, $array, $strict)`。传 `false` 时使用宽松比较。C++ 容器只接受单参数形式。

这六种容器方法使用位置参数。下例中 `$ids` 的元素为整数，双参数形式允许显式选择比较规则。

```php
$ids = std::list<int>([1, 2]);
var_dump($ids->contains(1));          // true
var_dump($ids->contains('1', false)); // true
var_dump($ids->contains('1', true));  // false
```

用 `$list->clear()` 或 `$dict->clear()` 清空数据。不能用 `unset($list)` 删除容器变量。写入 `foreach ($rows as $list[])` 时，每个值都必须符合元素类型。写入指定下标时还会检查键。已知类型不匹配会导致编译错误，动态键或值不匹配会抛出 `TypeError`。

**性能风险：** 需要校验的转换会遍历整个数组，时间复杂度为 O(n)。非数组来源还要先执行 `toArray()`。大数组或循环内反复转换可能明显增加耗时，应谨慎使用；尽量在进入强类型边界时转换一次，并复用结果。

校验依据 PHP 数组实际保存的 key 类型。数字字符串键（例如 `'123'`）会被 PHP 规范化为整数键，因此含有这种键的普通数组无法通过 `toStdDict<string, V>()` 的严格校验；已是同契约的强类型 dict 则直接赋值，不重新校验。

## 静态类型约束

```php
$list = std::list<int>();
// $list['1'] = 10; // 编译错误：键不是 int，不会隐式转换
// $list[] = '10';  // 编译错误：值不是 int

$key = std::any(1);
$list[$key] = 10; // 自动生成内部严格检查：运行时 key 必须为 int

$textKey = std::any('1');
$list[$textKey->toInt()] = 20; // 用户显式要求将字符串转换为整数
```

`any` / `var` 可以直接作为 key。TypePHP 自动调用 phpx 内部严格类型检查：list / 整数键 dict 要求运行时值确实为 int，字符串键 dict 要求确实为 string，否则抛出 `TypeError`。不会隐式转换数字字符串、float、bool 等不匹配的运行时类型；读写、存在性检查和删除均遵守同样规则。内部 Exact API 不是用户关键词方法。

非 var 的 key 类型不匹配时直接编译报错。强类型 value 仍要求静态类型匹配（`any` 值除外）；动态值需要用户显式使用现有的 `toInt()`、`toString()` 等关键词方法。普通下标操作及原生函数入口不会重新检查整个数组；显式导入普通数组时才逐项校验。

直接下标读写、`isset()`、`empty()` 和元素 `unset()` 均支持。当前不支持元素引用、引用 `foreach`、嵌套数组写入及 `+=`、`??=`、`++` 等复合修改；请使用类型明确的普通元素赋值。启用 `varint_types` 时，可能溢出并变为 float 的整数表达式也需要显式类型恢复。

## 复制、引用与 foreach

```php
$list = std::list<int>();
$list[] = 1;
$copy = $list;       // 传导类型；PHP 写时复制
$alias = &$list;     // 相同类型的静态引用
$copy[] = 2;         // 不修改 $list
$alias[] = 3;        // 修改 $list

foreach ($list as $key => $value) {
    // $key 和 $value 均为明确的 int 类型
    echo $key, ':', $value, "\n";
}
```

类元素的 `foreach` 值保持声明的类类型。闭包按值捕获也保留类型和写时复制行为，不允许按引用捕获。

## 参数和返回值

具名函数和方法直接声明泛型参数与返回类型。以下示例使用上文的 `MyUser` 类。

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

实参与形参的数组种类、键类型和值类型必须完全一致。List 和 Dict 默认按值传递，按值传参和返回都保留写时复制行为。

调用须能静态解析，不能通过动态 PHP、字符串回调或 Zend 多态分派调用。暂不支持闭包泛型参数、默认值、可变参数、属性提升或按引用返回。

### 按引用传递 List 和 Dict

**List 和 Dict 都支持按引用传递。** 在形参名之前加 `&`，调用时直接传入变量。函数内追加或替换元素时，调用方的数组也会更新。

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

这里的 `&` 引用整个数组。单个元素不能按引用传递。

## 属性

```php
class State
{
    public std::list<int> $values = [];
    public std::dict<string, MyUser> $users = [];
    public std::list<string> $names = [];
}

$state = new State();
$state->values[-5] = 10;
$state->values[100] = 20; // 允许稀疏索引与空洞
$state->values[] = 30;
```

普通类的实例属性和静态属性、原生类的数组属性可声明为 `std::list<T>` 或 `std::dict<K, V>`。直接写入时检查键和值，允许稀疏的整数索引。

动态代码仍可能替换整个属性。对静态可解析且无属性钩子的属性，读取下标和按值遍历时校验当前元素。复制整个属性得到普通 PHP 数组，使用 `std::list<int>($state->values)` 显式恢复类型。

## 动态 PHP 边界

```php
$list = std::list<int>();
$list[] = 1;
var_dump(array_search(1, $list, true), array_keys($list)); // 允许：只读
// array_push($list, 2); // 编译错误：动态引用修改
// sort($list);         // 编译错误：动态引用修改
// array_walk($list, $callback); // 编译错误：可能修改元素
// $callback(std::ref($list));   // 编译错误：引用逃逸
// $callback($list->toRef());    // 同样禁止
```

只读内置函数及对应 TypePHP 通用方法可使用。例如 `$list->keys()` 返回普通数组。需要保留元素类型和键约束时，请使用容器的 `copy()` 方法。动态 PHP 按值调用只能接收值快照，不能通过写回改变原容器；未知回调的实际引用签名仍可能产生 Zend 警告。

传给 TypePHP 定义的函数或方法时，形参须声明匹配的泛型类型。普通 `array` 或 `mixed` 参数无法传递完整类型信息。
