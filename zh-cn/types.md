# 类型系统

TypePHP 编译器在标准 `PHP` 类型之外扩展了高精度数值类型和强类型容器，并在编译期进行类型推断和检查。本文档介绍编译器支持的所有类型、类型转换方法及使用限制。

对象类型还可以通过同命名空间中的普通函数补充仅在静态编译阶段生效的实例方法，详见[扩展对象方法](object-extension-method.md)。

对对象布局和调用性能有极致要求、且不需要进入 ZendVM 的内部数据结构，可以显式声明为 [`#[Native]` 原生类](native-class.md)。原生类采用固定 C++ 字段布局和独立 tracing GC，具有比普通 PHP 对象更严格的静态类型与互操作边界。

## ZendPHP 的类型系统边界

ZendPHP 本质上仍是动态、弱类型语言。PHP 提供的参数和返回值类型声明（通常也称为 type hints）主要约束函数调用边界，而不是为函数中的变量建立不可改变的静态类型。

参数类型在进入函数时检查，但普通参数进入函数体后只是一个 `zval`，可以被重新赋值为任意其他类型：

```php
declare(strict_types=1);

function change(int $value): void
{
    $value = 'text';
    $value = ['php', 'typephp'];
}

change(1); // 合法
```

即使参数使用引用传递，参数声明本身也只负责入口检查：

```php
function changeRef(int &$value): void
{
    $value = 'text';
}

$value = 1;
changeRef($value);
var_dump($value); // string(4) "text"
```

返回类型同样是在函数退出、返回值离开函数时检查。它不会限制函数体内临时变量的类型变化。局部变量也没有独立的类型声明，其类型可以随每次赋值改变。

`declare(strict_types=1)` 只关闭函数调用边界上的部分标量隐式转换，使不匹配的参数或返回值抛出 `TypeError`；它不会让局部变量或参数在函数体内变成固定类型，因此也不会把 ZendPHP 转换成静态强类型语言。

TypePHP 始终以严格模式编译。`declare(strict_types=1)` 仍可使用但已经冗余，`declare(strict_types=0)` 会被拒绝。TypePHP 的固定局部类型来自编译期推断与存储规则，而不是 PHP 的该项声明。

在 PHP 的可变存储中，真正持续携带类型约束的是声明了类型的对象属性，包括静态属性。属性值可以修改，但属性声明的类型不能在运行期间改变；每次写入都会由 ZendVM 检查：

```php
class User
{
    public int $id = 0;
}

$user = new User();
$user->id = 42;     // 合法
$user->id = 'text'; // TypeError
```

这个约束附着在属性槽上。即使把属性作为引用传给函数，也不能通过引用绕过：

```php
$user = new User();
changeRef($user->id); // TypeError：不能向 int 属性写入 string
```

无显式默认值时，ZendPHP 的 typed property 不是类型零值，也不是 `null`，而是尚未初始化的 `IS_UNDEF` 状态。TypePHP 为了生成固定类型的 C++ 属性槽，对常见固定值类型采用确定的零值初始化，因此这里存在明确的兼容性差异：

| 属性声明 | ZendPHP 无显式默认值 | TypePHP 无显式默认值 |
|---|---|---|
| `public int $value;` | 未初始化；读取抛出 `Error` | `0` |
| `public float $value;` | 未初始化；读取抛出 `Error` | `0.0` |
| `public bool $value;` | 未初始化；读取抛出 `Error` | `false` |
| `public string $value;` | 未初始化；读取抛出 `Error` | 空字符串 `''` |
| `public array $value;` | 未初始化；读取抛出 `Error` | 空数组 `[]` |
| `public ?int $value;` | 未初始化；不会自动成为 `null` | 可空动态存储；需要显式默认值时应写 `= null` |
| `public mixed $value;` | 未初始化 | 动态值，默认 `null` |
| `public $value;` | `null` | `null` |

如果源码显式声明默认值，例如 `public int $value = 10` 或 `public ?int $value = null`，则使用声明值，不使用表中的隐式初始状态。

这项差异会影响直接读取、`isset()`、`??` 和 Reflection 初始化状态。例如 ZendPHP 中未初始化的 `public int $value` 会让 `isset($object->value)` 返回 `false`，`$object->value ?? 10` 返回 `10`；TypePHP 的固定槽已经包含 `0`，不能依赖 ZendPHP 的 uninitialized 行为。需要表达“尚未设置”时，应显式使用可空类型及 `= null`，而不要依赖无默认值的 typed property。更多限制参见[兼容性说明](compatible.md#固定值类型属性)。

PHP 8.4 也支持 typed class constant，但类常量本身不可写，不属于可变变量的存储模型。

普通 PHP 数组同样没有键和值的元素类型。一个数组可以同时保存不同类型的键和值，也可以在运行时任意改变结构：

```php
$values = [];
$values[] = 1;
$values[] = 'text';
$values['user'] = new User();
$values[10] = ['nested' => true];
```

`array` 参数或属性类型只表示这个值本身必须是 PHP 数组，不会约束数组内部元素。PHPDoc 中的 `list<int>`、`array<string, User>` 等写法仅供 IDE 和静态分析工具使用，ZendVM 不会执行这些约束。

因此，ZendPHP 并没有覆盖变量、参数、局部值和容器元素的完整强类型系统。TypePHP 在兼容 PHP 语法的基础上增加编译期类型推断、固定原生类型、[强类型 PHP 数组](typed-arrays.md)、[Std 强类型容器](std-containers.md)、[`#[Immutable]`](immutable.md) 和 [`#[Native]`](native-class.md) 等约束；这些能力才会在编译阶段限制类型变化，或生成具有固定 C++ 存储类型的代码。

## 1. 类型总览

TypePHP 编译器支持以下 C++ 存储类型（`php::*`）：

| 类型常量 | C++ 类型 | 对应 PHP 类型 | 说明 |
|---------|----------|--------------|------|
| `TYPE_VAR` | `php::Var` | `mixed` | 动态类型，使用 zval 存储 |
| `TYPE_INT` | `php::Int` | `int` | 原生 64 位整数 |
| `TYPE_FLOAT` | `php::Float` | `float` | 原生双精度浮点 |
| `TYPE_BOOL` | `php::Bool` | `bool` | 原生布尔值 |
| `TYPE_STR` | `php::Str` | `string` | 原生字符串 |
| `TYPE_ARRAY` | `php::Array` | `array` | 原生数组 |
| `TYPE_OBJECT` | `php::Object` | `object` | 通用对象（无具体类信息） |
| `TYPE_STREAM` | `php::Stream` | `resource` | 流资源类型 |
| `TYPE_RESOURCE` | `php::Resource` | `resource` | 通用资源类型 |
| `TYPE_BIGINT` | `php::BigInt` | — | 任意精度整数 |
| `TYPE_DECIMAL` | `php::Decimal` | — | 十进制高精度小数 |
| `TYPE_BIGFLOAT` | `php::BigFloat` | — | 二进制高精度浮点 |
| `TYPE_STD_VECTOR` | `php::StdVector` | — | C++ `std::vector` |
| `TYPE_STD_ARRAY` | `php::StdArray` | — | C++ `std::array`（定长） |
| `TYPE_STD_MAP` | `php::StdMap` | — | PHPX Swiss Table |
| `TYPE_STD_ORDERED_MAP` | `php::StdOrderedMap` | — | C++ `std::map`（有序） |
| `TYPE_ARGS` | `php::Args` | — | 可变参数列表 |
| `TYPE_REF` | `php::Ref` | — | 引用类型 |
| `TYPE_VOID` | `void` | `void` | 无返回值 |

## 2. 原生类型

编译器默认把推断出的 `int`、`float`、`bool` 局部变量映射为原生 C++ 类型，消除 `zval` 包装开销。原生标量的存储类型固定，后续不会被静默提升为 `php::Var`。

```php
declare(strict_types=1);

function sum(int $n): int {
    $total = 0;        // php::Int
    $pi = 3.14159;     // php::Float
    $flag = true;      // php::Bool
    $name = "hello";   // php::Str
    $items = [1, 2];   // php::Array
    return $total + $n;
}
```

### 文件级类型声明

在源文件顶部用 `use` 选择数值行为。声明只在当前文件中生效。`varint_types` 控制推断出的整数如何存储和运算，`bigint_types` 和 `decimal_types` 决定数值字面量的类型。

| 声明 | 影响范围 | 示例 |
| --- | --- | --- |
| 默认 | 推断出的整数使用原生存储，整数相除截去小数部分 | `$n = 7;` 时，`$n / 2` 得到 `3` |
| `use varint_types;` | 推断出的整数采用 ZendPHP 的运算规则，溢出时可转为浮点数 | `$n = 7;` 时，`$n / 2` 得到 `3.5` |
| `use bigint_types;` | 整数字面量自动构造为 `BigInt` | `42` 也能参与任意精度整数运算 |
| `use decimal_types;` | 浮点字面量自动构造为 `Decimal` | `0.1 + 0.2` 得到十进制数 `0.3` |

```php
<?php
use varint_types;

function main(): void
{
    $n = 7;
    var_dump($n / 2);  // float(3.5)
}
```

`varint_types` 不改变推断出的 `float` 和 `bool` 的存储方式。显式构造的 `std::int()` 仍是固定宽度整数。若只有一个值需要动态语义，可用 `std::any($n)`。

需要精确表示超出原生整数范围的值时，选择 `BigInt`。两种高精度字面量声明可以同时启用，详见[高精度运算](math.md)第 4 节。

### 标量运算的类型提升

普通标量二元算术采用以下优先级：

```text
int < float < string = var
```

两侧都是 `bool`、`int` 或 `float` 时，默认生成原生 C++ 运算。布尔值按 C++ 整数提升规则参与算术；例如 `true + true` 得到 `int(2)`。整数除法仍采用截断规则；`use varint_types` 的整数兼容路径保持不变。

任意一侧是 `string` 或动态 `var` 时，两侧统一包装为 `php::Var`，通过 PHPX 调用 Zend 运算函数。字符串字面量和字符串变量遵循相同规则，编译器不会根据字符串内容把它认定为整数或浮点数。算术结果保留运行时类型：

```php
$s = "1.5";
$a = $s * 2;       // 推断为 php::Var，运行时为 float(3)
$b = "1.5" * 2;   // 同上
$c = "1e2" / 3;   // 推断为 php::Var，运行时执行浮点除法
$d = 7 / 2;       // 原生整数运算，int(3)
```

比较运算遵循 PHP 规则，独立于算术运算的类型提升。`==`、`!=`、`<>`、`<`、`<=`、`>`、`>=` 返回 `bool`，`<=>` 返回 `int`。两侧都是原生标量且其中一侧为 `bool` 时，两侧先转换为 `bool` 再比较；例如 `false <= -7` 为 `true`，`true == 2` 为 `true`。纯 `int/float` 比较保留原生数值比较；涉及字符串、数组、对象或动态值时使用 PHPX 的 PHP 比较规则。`===`、`!==` 仍区分类型，`true === 1` 为 `false`。这些比较规则不受 `use varint_types` 影响。

一元按位取反 `~` 也按操作数类型选择路径。`bool/int/float` 先转换为原生整数，再执行 C++ 取反；`string/var` 使用 Zend 取反并保留动态结果类型。字符串按字节取反，而不是解析为数字：

```php
$s = "abc";
$inverted = ~$s;                 // php::Var，运行时为 string
var_dump(bin2hex($inverted));     // string(6) "9e9d9c"
var_dump(~true);                  // 原生路径，int(-2)
$dynamic = std::any(true);
$invalid = ~$dynamic;            // Zend 路径，抛出 TypeError
```

`~` 不支持 PHP 数组或普通对象，运行时抛出 `TypeError`。`BigInt` 使用自身的高精度取反实现。

复合赋值也先根据原始操作数选择运算路径，再把结果写回变量。固定类型的局部变量不会因此改变存储类型：

```php
$i = 2;
$i *= "1.5";      // Zend 先得到 float(3)，再写回固定整数槽，int(3)
$v = std::any(2);
$v *= "1.5";      // 动态槽保留 float(3)
```

普通对象的 typed property 在动态运算完成后由 Zend 检查写入类型；不匹配时抛出 `TypeError`，而不是提前把操作数转换为属性类型。BigInt、BigFloat、Decimal 的专用运算及转换规则见下文；PHP 数组仍采用原有数组规则。

### 2.1 原生类型与 PHP 类型声明映射

| PHP 类型声明 | AOT 类型 | 说明 |
|-------------|----------|------|
| `int` | `php::Int` | |
| `float` / `double` | `php::Float` | |
| `bool` / `false` / `true` | `php::Bool` | |
| `string` | `php::Str` | |
| `array` | `php::Array` | |
| `object` | `php::Object` | 无具体类信息 |
| `void` / `never` | `void` | |
| `mixed` | `php::Var` | |
| `null` | `php::Var` | 退化为动态类型 |
| `callable` | `php::Var` | 编译器无法追踪 |
| `iterable` | `php::Var` | 编译器无法追踪 |
| `stream` | `php::Stream` | TypePHP 专有 |

> **注意**：`null`、`callable`、`iterable` 类型声明在编译阶段会退化为 `php::Var`，无法享受原生类型的性能优势。

### 2.2 callable 参数的函数名称符号

TypePHP 允许在明确声明为 `callable` 的参数或 PHP 内置回调参数位置直接使用函数名称符号：

```php
function cube(int $value): int
{
    return $value * $value * $value;
}

$result = array_map(cube, [1, 2, 3]);
```

编译器按 `namespace` 和 `use function` 规则解析 `cube`，然后直接传递完整函数名字符串；不会创建 `Closure`。这是一项 TypePHP 专有语法，仅在 callable 参数位置生效。其他表达式中的裸名称仍按 PHP 规则视为常量。如果编译器能够静态确定存在同名常量（例如 `const` 声明、`use const` 导入或 PHP 内置常量），常量优先，继续使用常量读取或编译期展开逻辑。

## 3. 高精度数值类型

TypePHP 编译器提供三种高精度数值类型，详见 [高精度运算](math.md)。

### 3.1 构造方式

```php
declare(strict_types=1);

// 通过 std:: 工厂函数构造
$a = std::bigInt("12345678901234567890");
$b = std::decimal("0.1");
$c = std::bigFloat("1.2345e100");

// 字面量自动识别（超长整数 / 高精度浮点）
$d = 12345678901234567890;    // BigInt
$e = 3.14159265358979323846;  // Decimal
```

### 3.2 不可变性

Big* 类型是**不可变的**（immutable）——每次运算返回新值，不修改原变量。复合赋值运算（`+=`、`-=` 等）在编译时展开为 `$a = BigInt::add($a, ...)`。

## 4. Std 强类型容器

使用[泛型语法](generics.md)声明 [Std 容器](std-containers.md)的元素和键类型。下面的代码演示四种 C++ 容器。

如果数据必须保持普通 PHP `array`，但希望编译器检查属性上的直接元素写入，可以使用 [强类型 PHP 数组](typed-arrays.md)。它不会把 PHP 数组转换成 Std Container；两者的存储模型和动态边界不同。

```php
declare(strict_types=1);

class User
{
    public function __construct(public int $id) {}
}

function main(): void
{
    // std::vector — 动态数组
    $v = std::vector<int>();
    $v[] = 10;
    $v[] = 20;

    // std::array — 定长数组（编译期边界检查）
    $a = std::array<float, 5>();
    $a[0] = 3.14;

    // std::orderedMap — 有序映射
    $m = std::orderedMap<string, int>();
    $m["key"] = 100;

    // std::map — 哈希映射
    $u = std::map<int, User>();
    $u[1] = new User(1);
}
```

泛型使用类型名，如 `int`、`string` 或 `User`。从动态 Box 恢复容器时，[关键词方法](keyword-method.md)也使用相同的类型名，例如 `$box->toStdVector<User>()`。`Type::Int` 等类型常量仅用于编译期注解，例如 `#[MethodsFor(Type::Int)]`。

## 5. 类型推断

编译器在编译期通过 `detectTypeOfExpr()` 对表达式进行类型推断：

### 5.1 字面量

| 表达式 | 推断类型 |
|--------|---------|
| 整数字面量 `123` | `php::Int`（启用 `bigint_types` 时为 `php::BigInt`） |
| 浮点字面量 `3.14` | `php::Float`（启用 `decimal_types` 时为 `php::Decimal`） |
| 超出 64 位整数范围的十进制整数 `12345678901234567890` | `php::BigInt` |
| 高精度小数 `3.14159265358979323846` | `php::Decimal`，自动识别规则见[高精度运算](math.md)第 11 节 |
| 布尔字面量 `true` / `false` | `php::Bool` |
| 字符串字面量 `"hello"` | `php::Str` |
| 数组字面量 `[1, 2]` | `php::Array` |

### 5.2 类型转换表达式

| 表达式 | 推断类型 |
|--------|---------|
| `(int) $x` | `php::Int` |
| `(float) $x` | `php::Float` |
| `(bool) $x` | `php::Bool` |
| `(string) $x` | `php::Str` |
| `(array) $x` | `php::Array` |
| `(object) $x` | `php::Object`（**无类信息**） |

### 5.3 二元运算

编译器根据左右操作数类型按优先级确定结果类型：

1. 任一操作数为 `BigFloat` → 结果 `BigFloat`
2. 任一操作数为 `Decimal` → 结果 `Decimal`
3. 任一操作数为 `BigInt` → 结果 `BigInt`
4. 任一操作数为 `Float` → 结果 `Float`
5. 任一操作数为 `Int` → 结果 `Int`
6. 否则退化为 `Var`

> 默认情况下，两个原生 `Int` 相除时，结果向零截断，类型仍为 `Int`。例如，`7 / 2` 得到 `3`，`-7 / 2` 得到 `-3`。要保留小数部分，可以将其中一个操作数写成浮点数，例如 `7 / 2.0` 得到 `3.5`。

### 5.4 函数返回值

- 内置函数（如 `fopen`、`stream_socket_client`）的返回类型由编译器内置规则确定
- 用户定义函数的返回类型从 `declare` 声明推断
- 动态调用（`call_user_func`、`eval` 定义的函数）退化为 `Var`

## 6. 类型转换

> `to*` 关键词方法是实现类型转换的主要途径，详细说明见 [类型转换](type-convert.md) 文档。

### 6.1 自动类型提升

Big* 类型与普通 Int/Float 混合运算时，编译器自动进行类型提升：

| 源类型 | 目标类型 | 提升方式 |
|--------|---------|---------|
| `Int` | `BigInt` | `php::newBigInt($n)` |
| `Float` | `Decimal` (字面量) | `php::newDecimal("...")` |
| `Float` | `Decimal` (变量) | **报错**——必须使用字符串构造 |
| `Float` | `BigInt` | **报错**——禁止转换 |
| `Float` | `BigFloat` | `php::newBigFloat($f)` |
| `Int` | `Decimal` | `php::newDecimal(php::toString($n))` |
| `Int` | `BigFloat` | `php::newBigFloat($n)` |
| `BigInt` | `Decimal` | `php::newDecimal(php::BigInt::toString($n))` |
| `BigInt` | `BigFloat` | `php::BigFloat::newInstance(php::BigInt::toString($n))` |
| `Decimal` | `BigFloat` | `php::BigFloat::newInstance(php::Decimal::toString($n))` |

### 6.2 手动类型转换

编译器提供类型转换函数，也可在 ZendPHP 中通过 polyfills 兼容：

```php
// 通过 std:: 工厂构造 Big* 类型（推荐）
$a = std::bigInt("1234567890");      // string → BigInt
$b = std::decimal("0.01");           // string → Decimal
$c = std::bigFloat("1.23e100");      // string → BigFloat

// Big* → 普通类型的方法
$d = $a->toInt();                    // BigInt → Int（可能溢出）
$e = $b->toFloat();                  // Decimal → Float
$f = $c->toString();                 // BigFloat → String

// 跨 Big* 类型转换
$g = std::bigInt($a->toString());    // Decimal → String → BigInt
$h = std::decimal($a->toString());   // BigInt → String → Decimal
```

### 6.3 类型擦除

`std::any($value)` 与 `$value->toAny()` 会把确定类型擦除为动态 `php::Var` 存储。擦除后的值可以改变 PHP 类型并走 Zend 动态分发，但不再应用固定类型与 typed object 优化。

```php
$value = std::any(new User());
$value = "dynamic";
```

global/static 动态槽位与普通 PHP 数组元素也是常见的类型擦除边界。它们的存储规则和限制详见[类型擦除与恢复](type-erasure.md)。

### 6.4 类型恢复

动态值通过显式转换或断言重新进入固定存储。标量类型使用类型转换、转换函数、`toInt()` 等方法；对象使用 `toObject(ClassName::class)` 恢复具体类信息，并执行运行时类型检查。

```php
$id = $payload['id']->toInt();
$user = $payload['user']->toObject(User::class);
$user->load($id);
```

恢复过程不会记忆被擦除前的类型，程序必须声明当前期望的类型。标量、对象、Stream、高精度类型和 Std 容器的完整恢复方式详见[类型擦除与恢复](type-erasure.md)。


## 7. 类型限制

### 7.1 跨 Big* 类型禁止隐式混合

编译器阻止可能导致精度损失的跨类型隐式混合：

```php
$a = std::bigInt("100");
$b = std::decimal("2.5");
$c = $a + $b;  // ❌ 编译错误：BigInt 和 Decimal 不能直接运算
```

解决方式：显式转换为同类型后再运算。

### 7.2 Float 转 Decimal 仅限字面量

```php
$a = std::decimal("0.1");    // ✅ 推荐
$b = std::decimal(0.1);      // ✅ 字面量 —— 编译器提取原始文本 "0.1" 作为字符串处理
$pi = 3.14159;
$c = std::decimal($pi);      // ❌ 编译错误：无法从变量转换
```

> **特殊逻辑**：当 `std::decimal()` 的参数为浮点字面量时，编译器直接从 AST 提取 `rawValue` 作为字符串传递给构造函数，避免二进制浮点误差。但变量不保留原始文本，因此无法安全转换。

### 7.3 Float 禁止转 BigInt

```php
$a = 3.14;
$b = std::bigInt($a);       // ❌ 编译错误：Cannot convert float to BigInt
$b = std::bigInt("3");      // ✅ 使用字符串
```

### 7.4 Big* 类型不支持自增/自减

Big* 类型是不可变的，`++` / `--` 语义不匹配，编译器会报错：

```php
$a = std::bigInt("100");
$a++;  // ❌ 编译错误
$a--;  // ❌ 编译错误
```

### 7.5 联合类型、交叉类型、Nullable 类型退化为 Var

PHP 的联合类型（`int|float`、`int|string` 等）、交叉类型（`A&B`）和 Nullable 类型（`?A`）在编译时退化为 `php::Var`，无法享受原生类型的性能优势。编译器仍会保留运行时 type check，避免静态阶段无法处理时绕过 PHP 类型约束。

### 7.6 object 类型不保留类信息

`(object)` 转换和 `object` 类型声明只产生 `php::Object`，编译器不知道具体的类名，无法优化方法调用。必须使用 `toObject(ClassName::class)` 重建。

### 7.7 Std 容器键类型限制

`std::map<K, V>` 和 `std::orderedMap<K, V>` 的键类型 `K` 只支持 `int` 和 `string`。

### 7.8 Std 容器不能在 foreach 中删除元素

当 std 容器处于 `foreach` 循环中且启用锁定时，不能对其元素执行 `unset` 操作。

### 7.9 `unset()` 将固定类型局部变量恢复为初始状态

对固定类型局部变量调用 `unset()` 会释放当前值并恢复该类型的初始状态，不会让变量变成未定义，也不会改变类型。

| 局部变量类型 | `unset()` 后的值 |
|---|---|
| `int` | `0` |
| `float` | `0.0` |
| `bool` | `false` |
| `string` | 空字符串 |
| `array` | 空数组 |
| typed object | `null` |

PHP 没有独立的“空对象”语义，因此 `null` 是对象的初始状态。typed object 局部变量也允许直接赋值为 `null`；之后赋入非空对象时，仍必须满足已确定的类约束。动态 `php::Var` 存储则保留普通 PHP 的未定义行为。

### 7.10 对象属性类型固定，固定值类型不能 unset 或改成 null

TypePHP 编译器要求对象属性始终保持声明时的类型，不能在运行过程中改成其他类型。

```php
declare(strict_types=1);

class User {
    public int $id = 0;
    public Profile $profile;
}

$user = new User();
unset($user->id); // ❌ 不允许依赖 PHP 的属性 unset 语义
$user->id = null; // ❌ 固定值类型属性不能改成 null

unset($user->profile); // ✅ 对象属性可进入 null/unset 状态
$user->profile = null; // ✅ 对象属性可显式设置为 null
```

在 PHP 解释器中，`unset($obj->prop)` 可以让属性进入未初始化状态；对固定值类型属性赋值 `null` 也会把属性改成空值。从 AOT 的类型系统看，这等价于把属性从声明的 `int`、`float`、`bool`、`string`、`array` 改成 `null`/未初始化状态。AOT 不允许这些固定值类型属性改变类型，因此属性永远是声明时的类型。

具体类对象属性使用静态对象类型规则：非空赋值必须满足 `is-a` 关系，因此允许把子类对象赋给基类属性，不允许把无继承关系的对象或基类对象赋给子类属性。非 nullable 属性可以 `unset()`，但不能赋值为 `null`。

如果业务上需要“没有值”的状态，应显式使用可空类型并赋值：

```php
class User {
    public ?int $id = null;
}

$user->id = null; // ✅ 类型声明中允许 null
```

### 7.11 选择动态整数行为

单个值需要动态赋值或 Zend 运算语义时，使用 `std::any()`：

```php
$a = std::any(10);        // $a 的类型为 php::Var，保留溢出检测能力
$b = $a / 3;         // 浮点除法，结果为 3.333...
```

若整个文件的推断整数都需要 ZendPHP 运算语义，参见第 2 节的 `use varint_types`。
