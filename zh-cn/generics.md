# 泛型语法

泛型语法让你定义强类型的容器和回调。你可以指定容器里能放什么数据，也可以规定回调接收什么参数、返回什么结果。写入错误类型的值或传错回调，编译时就能发现。

## 创建一个整数列表

假设要保存用户编号。你希望每个编号都是整数，就把 `int` 写在尖括号里。下面用 `vector` 创建一个可以不断追加元素的容器。

把代码保存为 `ids.php`。

```php
<?php
function main(): void
{
    $ids = std::vector<int>([10, 20]);
    $ids[] = 30;
    echo $ids[2], "\n";
}
```

用 [TypePHP 编译器](compile.md) 编译并运行。

```bash
./tpc ids.php -O2 --run
```

你会看到 `30`。列表里原来有两个编号，追加的第三个编号下标是 `2`。

试着把 `$ids[] = 30;` 改成 `$ids[] = 'hello';`，再编译一次。编译器会指出这里需要整数。修正这一行后再运行。

`std::vector<int>` 表示类型，后面加 `()` 就创建了一个空容器。括号里也可以像上例那样放入一组初始值。即使有初始值也要写明元素类型。

浮点容器也能接收整数。例如，向 `std::vector<float>` 追加 `3`，读出的是 `3.0`。反过来，向整数容器写入 `3.0` 或 `"3"` 都会报错。映射的键也要符合声明的类型。

## 选哪种容器

如果只是按顺序收集数据，先用 `vector`。要按名字查找数据，可以用 `map`。下表列出了其他常见选择。

| 构造表达式 | 适用场景 |
| --- | --- |
| `std::array<int, [3, 4]>()` | 3 行 4 列的定长数组 |
| `std::vector<string>(['a', 'b'])` | 连续索引，需要追加 |
| `std::map<string, int>(['hits' => 1])` | 按键查找，无遍历顺序保证 |
| `std::orderedMap<int, string>()` | 遍历时按键排序 |
| `std::list<int>([10, 20])` | PHP 数组，允许稀疏整数键和追加 |
| `std::dict<string, int>()` | PHP 数组，每次写入显式指定键 |

前四种是 [Std 容器](std-containers.md)。如果要继续按 PHP 数组的方式传递数据，可以选最后两种[强类型数组](typed-arrays.md)。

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

这里 `list` 保存三个整数，`dict` 用字符串 `total` 记录总数。程序输出 `3`。

## 把容器传给函数

在参数和返回值的位置写上相同的类型。下面的函数向原来的向量追加一个分数，再把它返回。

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

输出为 `42 / 2`。为什么副本里只有两个分数？

- 调用 `addScore($scores)` 时，函数和调用方使用同一个向量。函数追加的 `42` 也能通过 `$scores[2]` 读到。这里不用写 `&`。
- `std::vector<int>($scores)` 在调用函数前复制了当时的两个分数。后来追加的分数不会出现在副本里。如果元素是对象，复制后仍指向同一个对象。
- `list` 和 `dict` 沿用 PHP 数组的写时复制规则。要在函数内修改调用方的数组，参数需要写成引用，例如 `std::list<int> &$ids`。

如果从动态值中取回已经存在的容器，`$box->toStdVector<int>()` 会检查类型并共享原向量。要得到副本，用 `std::vector<int>($box)`。详见[类型恢复](type-erasure.md)。

| 类型 | 从已有值恢复 |
| --- | --- |
| Vector | `$box->toStdVector<int>()` |
| Array | `$box->toStdArray<int, [3, 4]>()` |
| Map | `$box->toStdMap<string, User>()` |
| OrderedMap | `$box->toStdOrderedMap<int, string>()` |
| List | `$rows->toStdList<User>()` |
| Dict | `$counts->toStdDict<string, int>()` |

四种 Box 恢复方法的结果都可以直接使用，也可以在分支或循环中赋给局部变量。见[局部变量的类型和生命周期](std-containers.md#局部变量的类型和生命周期)。List 和 Dict 使用普通 PHP 数组，保留写时复制。类型写在尖括号中，类名直接写 `User`。所有转换方法的圆括号都留空。

## 按名字查找或排序

已有 PHP 数组可以直接放进构造表达式。下面的成绩表先写入 bob，再写入 alice。用 `orderedMap` 遍历时，名字会按键排序。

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

`string` 表示姓名是字符串，`int` 表示分数是整数。不需要排序时可以改用 `std::map<string, int>`。两种映射和 `dict` 都支持 `int` 和 `string` 键。两种映射还支持定宽整数键，例如 `std::map<uint16, float32>`。`float32` 只能用作值。详见 [Std 容器](std-containers.md)中的转换风险。

## 创建多维数组

要表示 3 行 4 列的数据，把行数和列数写成 `[3, 4]`。下标从 0 开始，右下角的元素就是第 3 行第 4 列，写作 `$grid[2][3]`。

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

程序输出 `42`。只有定长数组支持多维结构。每一维都要直接写出非负整数，不能把另一个泛型类型嵌在里面。

## 给回调指定类型

如何用 `std::func` 在编译期限制闭包的参数和返回值，以及如何读懂签名不匹配的报错，见[强类型函数](std-func.md)。

假设你需要一个计算文字长度的函数。它接收字符串，返回整数。把这条规则写进参数类型，传入回调时编译器就能检查。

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

程序输出 `3`。读 `std::func<(string): int>` 时，先看括号里的输入类型 `string`，再看冒号后的返回类型 `int`。如果传入的函数返回字符串，编译就会失败。

可以传入箭头函数或匿名函数，也可以传入已保存的同签名回调。比如先写 `$length = fn(string $s) => strlen($s);`，再调用 `measure($length, 'abc')`。编译器会推断返回类型为 `int`。直接写 `measure(fn($s) => strlen($s), 'abc')` 时，编译器还能从参数声明中推断出 `$s` 是字符串。

同一个强类型变量只能换成签名相同的回调。参数名称可以不同，类型、顺序、数量、引用标记和返回类型都必须相同。按位置传参，不支持默认值和可变参数。调用具名函数时，用箭头函数包一层，例如 `fn(string $s) => strlen($s)`。

用 `if`、三元表达式或 `match` 选择回调时，能确定各分支签名相同，编译器就会保留签名，包括引用参数。已知签名冲突会在编译时报错。没有指定目标签名且有分支类型未知时，结果按动态值处理。如果所有赋值都是参数个数和引用位置一致的闭包，按位置调用时仍可回写引用参数。需要强类型调用时，用 `$fn->toStdFunc<(int &): void>()` 等方法显式校验并恢复签名。

### 把回调保存在对象里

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

如果一组回调都要接收相同的参数、返回相同的类型，可以把签名写在类属性上。上面的 Map 只存放 `FnObject` 对象。取出 `$check` 后，编译器仍然知道它接收字符串和整数，返回布尔值。也可以直接写 `($handlers[1]->check)('ok', 2)`。

Zend Class 和 Native Class 都支持 `std::func` 实例属性和静态属性。先给属性赋值，再调用回调。编译器能确定签名时，匹配就直接写入，不匹配就报编译错误。从 PHP 数组或 `mixed` 变量取出的回调会在写入时检查。检查失败会抛出 `TypeError`，原值不变。

回调属性默认是空的。用 `isset($item->check)` 判断是否已经绑定回调。空回调的 `isset()` 返回 `false`，`empty()` 返回 `true`。可以用 `??` 选择备用回调。直接调用空回调会抛出 PHP `Error`，可以用 `catch (Error $e)` 捕获。

`unset($item->check)` 或 `$item->check = null` 会清除绑定，保留属性的签名。之后仍可以绑定签名相同的回调。原先复制到 `$check` 的回调仍然可用。静态属性遵循相同规则。

TypePHP 不支持泛型嵌套。不能直接写 `std::map<int, std::func<(string, int): bool>>`，也不能在 `std::func` 的参数或返回值中写标准容器类型。多维数组用 `std::array<int, [3, 4]>` 指定各维长度。

### 用类名约束回调

参数和返回值都能写类名。例如 `std::func<(User): User>` 接收一个用户对象，返回一个用户对象。赋值时，两边声明的类名必须一致。调用时可以传入子类实例。类名按当前命名空间和 `use` 别名解析。

下面的回调同时接收原生对象和普通 PHP 对象。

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

如果签名只涉及 Zend Class 和普通 PHP 类型，Zend Class 和 Native Class 都能保存这个回调。将它存入 PHP 数组后，可以用 `toStdFunc` 恢复签名。恢复时会核对每个类名，`object` 不能代替指定的类。

只要参数或返回值中出现 Native Class，这个回调就只能在 TypePHP 编译的代码中使用。可以把它存到 Native Class 的属性，或通过同签名的函数参数和返回值传递。编译器直接检查签名，无需在运行时再次比对。不能将它放入 Zend Class 的属性或方法签名，也不能通过 PHP 数组、`mixed` 或 `toStdFunc` 传递。保存或转发的此类回调只支持按值捕获普通 PHP 值，原生对象需通过参数传入。直接写在容器算法中的[编译期内联闭包](std-containers.md#编译期内联闭包)也可以按值捕获原生对象。

### 从数组中取出回调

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

写入 PHP 数组或通过 `mixed`、`object`、`callable`、`Closure` 传递后，编译器无法直接知道回调的签名。使用 `toStdFunc` 恢复类型时，程序会检查一次实际签名。值不是匿名闭包、缺少类型信息或签名不匹配时，会抛出 `TypeError`。转换保留闭包捕获的变量。

泛型名称要紧贴 `<`，例如 `std::func<(): void>` 和 `->toStdFunc<(): void>()`。

### 让回调修改原变量

在需要修改的参数类型后加 `&`。下面的回调会同时修改编号、姓名和启用状态。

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

程序依次输出 `2`、`"Bob"`、`true` 和 `2`。签名里的 `int &` 要和实现里的 `int &$id` 对应。调用时直接写 `$fn($id, $name, $active)`，编译器会根据签名传递引用。也可以混合使用两种参数，例如 `std::func<(int &, string): void>` 只有第一个参数按引用传递。

引用参数支持 `int`、`string`、`float`、`bool`、`array` 和 `mixed`。实参必须可写，不能传常量或计算结果。固定类型的对象、流、Box 和 Std 容器不能作为引用传入，即使形参写成 `mixed &` 也一样。详见[强类型引用](strong-references.md)。

## 从 PHP 数组导入时出错怎么办

编译器能检查直接写在代码里的值。文件、网络或数据库返回的数据，只有程序实际读到后才能检查。遇到错误时，先看异常类型。

| 异常 | 先检查什么 |
| --- | --- |
| `TypeError` | 每个键和值是否符合声明。例如 PHP 会把键 `'0'` 存成整数，`'01'` 仍是字符串 |
| `ValueError` | 向量和定长数组的键是否从 0 连续递增。定长数组每一维的长度也要符合声明 |

可以用 `array_is_list($data)` 检查索引。只有在允许丢弃原键时才用 `array_values($data)` 重新编号。创建空的字符串键映射时直接写 `std::map<string, int>()`。运行时传入的空 PHP 数组按列表处理，只能初始化整数键映射。

## 深入了解容器的行为

### 共享和复制的区别

普通 Std 容器由一个 Box 持有。函数返回传入的容器时，调用方和函数使用同一个 Box。函数每次都创建新容器时，多次调用就会得到不同的 Box。

下面把同一组数据分成两份。先修改共享向量，再检查副本。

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

`$direct` 和 `$shared` 都能修改 `$source`。`$copy` 在修改前已经复制了向量，所以仍然只有一个值 `10`。从 Box 构造时会检查完整类型，包括元素类型、键类型和定长数组的维度。

### 编译时能确定哪些信息

- `std::array<int, [3, 4]>` 的行列数在编译时就已确定。`std::vector<float>(1024)` 的数字表示创建时已有 1024 个元素，下一次追加写入下标 1024。
- 类名按当前命名空间和 `use` 别名解析，例如 `std::vector<User>`。同一局部变量接收构造结果、Box 转换结果或函数返回值时，完整的容器类型必须一致。`unset()` 后仍然如此。
- `std::func<(string): int>` 在编译期约束回调签名。参数可用 `int`、`float`、`bool`、`string`、`array`、`object`、类名和 `mixed`，返回值还可以是 `void`。没有参数和返回值时写 `std::func<(): void>`。
- 从运行时 PHP 数组构造容器时，来源表达式只执行一次。编译器按目标类型生成检查，任一元素不合格就抛出异常，调用方不会收到只填了一半的容器。
- 继承的可读写属性必须保留完整泛型类型。例如，父类的 `std::list<int>` 属性不能在子类中改成 `std::list<string>`。TypePHP 还禁止子类声明与父类私有属性同名的属性。

### 在类中保存数据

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

Zend Class 和 Native Class 都会自动初始化容器属性。每个新对象都有自己的容器，静态属性在同一请求内共享。Vector、Map、OrderedMap、List 和 Dict 默认有 0 个元素。Array 保留声明的长度，例如 `std::array<int, 3>` 初始就有 3 个元素。

空容器已经可以使用，因此 `isset()` 返回 `true`。要判断容器里有没有元素，用 `empty()` 或 `count()`。

[原生类](native-class.md)的静态属性仅供 AOT 代码访问，请求结束时清理。含原生对象的 Std 容器可由局部变量、原生类实例属性或静态属性持有。参数按强类型引用传递，原生函数和原生类方法可以按值返回容器。返回的容器独立，元素仍指向同一批对象。不能把这类容器装入 Box 或转换为 PHP 数组。

目前只支持内置泛型。在具名函数和方法中可以声明泛型参数和返回值。泛型返回值要求编译器能确定调用目标。生成器和匿名函数的签名中不能声明泛型。交给 ZendVM 或 OPcache 的文件仍须使用标准 PHP 语法。
