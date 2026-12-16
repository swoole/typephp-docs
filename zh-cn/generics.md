# 泛型语法

`std::vector<int>` 表示整数向量，`std::vector<int>()` 创建一个空向量。参数、属性和返回类型都使用同一写法。以下示例可分别保存为 PHP 源文件，使用 [tpc 编译](compile.md)。由 ZendVM 执行或 OPcache 编译的脚本仍须使用标准 PHP 语法。

## 选择容器

| 构造表达式 | 适用场景 |
| --- | --- |
| `std::array<int, [3, 4]>()` | 3 行 4 列的定长数组 |
| `std::vector<string>(['a', 'b'])` | 连续索引，需要追加 |
| `std::map<string, int>(['hits' => 1])` | 按键查找，无遍历顺序保证 |
| `std::orderedMap<int, string>()` | 遍历时按键排序 |
| `std::list<int>([10, 20])` | PHP 数组，允许稀疏整数键和追加 |
| `std::dict<string, int>()` | PHP 数组，每次写入显式指定键 |

前四种是 [Std 容器](std-containers.md)。后两种是[强类型 PHP 数组](typed-arrays.md)。两种映射和 `dict` 的键限 `int` 或 `string`。即使有初始化列表，也要写出类型实参。类名按当前命名空间和 `use` 别名解析，例如 `std::vector<User>`。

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

`array` 维度按从外到内的顺序排列，每一维都必须是非负整数字面量。`4` 与 `[4]` 等价。只有定长数组支持多维结构，不能嵌套泛型类型实参。向量的 `1024` 指初始元素个数，后续追加从索引 1024 开始。

## 传参、返回与复制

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

- **共享**。普通 Std 容器通过 Box 持有。传参、返回参数本身和 `toStdVector()` 都共享同一向量，无需 `&`。返回类型已知时直接接收即可。函数若每次创建新向量，多次调用得到的向量彼此独立。
- **复制**。四种普通 Std 容器的泛型构造都会创建独立容器。从同型容器或 Box 构造时，检查完整类型并复制内容。替换副本中的元素不会修改原容器。Zend 对象元素仍指向同一个对象。
- **写时复制**。`list`、`dict` 按值传参和返回时沿用 PHP 数组语义。要在函数内修改调用者的数组，显式声明引用参数，例如 `std::list<int> &$ids`。

在函数最外层用独立赋值语句将普通 Std 容器绑定到新局部变量。具名函数和方法的每条正常返回路径都要返回匹配的类型。支持直接返回构造表达式、同型参数、局部变量和匹配的调用结果。声明泛型返回类型的函数仅供 TypePHP 静态解析的调用使用。

## 从 PHP 数组构造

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

- `vector` 和 `array` 要求输入满足 `array_is_list()`，即键按遍历顺序从 0 连续递增。定长数组还会逐维检查长度。即使输入是 `std::list<int>`，也要检查实际键。允许丢弃键时可显式使用 `array_values($data)`。
- 两种映射逐项检查 PHP 实际存储的键，保留负数和稀疏整数键。`'0'` 在 PHP 数组中会转为整数，`'01'` 仍是字符串。运行时空数组属于 list，只能初始化整数键映射。`std::map<string, int>()` 和显式空初始化列表 `std::map<string, int>([])` 都能创建空字符串键映射。
- 字面量在编译期检查。整数键映射的初始化列表可以全部省略键或全部显式写键。运行时来源只求值一次。来源、映射键或元素类型不符抛出 `TypeError`，索引序列或长度不符抛出 `ValueError`。失败时不交付部分结果。

## 属性与原生对象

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

[原生类](native-class.md)静态属性只供 AOT 代码访问，请求结束时清理。持有 Native Object 的 Std 容器称为原生容器，由局部变量或原生类静态属性持有，可按强类型引用传参。不能从 PHP 数组或 Box 构造，也不能作为返回值。

## 回调参数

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

`std::func<(int, string): bool>` 表示依次接收 `int` 和 `string` 并返回 `bool` 的回调。无参数、无返回值写作 `std::func<(): void>`。签名支持 `int`、`float`、`bool`、`string`、`array`、`object`、`mixed`，返回类型还可以是 `void`。

可以直接传入带显式类型的闭包、箭头函数、静态可解析的具名函数一等可调用语法（如 `length_of(...)`），或转发同签名参数。按位置传值，不支持动态 callable、普通变量保存的闭包、引用参数、默认值或可变参数。当前只支持内置泛型，暂不支持用户自定义泛型，也不能在生成器或匿名函数的签名中声明泛型。
