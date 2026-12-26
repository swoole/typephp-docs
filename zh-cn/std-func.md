# 强类型函数

把参数声明为 `Closure`，只能限定传入的值是闭包。要同时规定闭包接收什么参数、返回什么类型，可以使用 `std::func`。**只要编译器能确定闭包的签名，类型不匹配就会导致编译失败。** `tpc` 在传入闭包时就检查签名，无需等到回调执行。

## 给闭包声明参数和返回值

假设你要让调用方自定义成绩的显示格式。`showScore` 把姓名和分数传给回调，回调负责返回一行文字。

```php
<?php
function showScore(std::func<(string, int): string> $format): void
{
    echo $format('Alice', 95), "\n";
}

function main(): void
{
    showScore(fn(string $name, int $score): string => "$name ($score)");

    showScore(function (string $name, int $score): string {
        return "$name $score/100";
    });
}
```

把代码保存为 `score.php`，用 `tpc score.php --job 1 --run` [编译并运行](compile.md)。程序会打印两行成绩。

```text
Alice (95)
Alice 95/100
```

读 `std::func<(string, int): string>` 时，先看括号里的参数，再看冒号后的返回类型。

| 写法 | 含义 |
| --- | --- |
| `(string, int)` | 第一个参数是字符串，第二个参数是整数，按位置传入 |
| `: string` | 闭包必须返回字符串 |
| `$format` | 接收闭包的变量，调用时写 `$format('Alice', 95)` |

外层 `showScore` 的 `: void` 表示它只打印结果。内层 `$format` 的 `: string` 则保证 `showScore` 能拿到一行文字。箭头函数和匿名函数都可以满足这个签名。

`std::func` 是类型声明，无需创建实例。`func` 和 `<` 之间不能加空格。没有参数时写 `()`，例如 `std::func<(): void>`。

## 哪些错误会在编译期发现

把上例 `main()` 里的两次调用换成下面任意一行，每次只试一行。

```php
// 第一个参数应为 string
showScore(fn(int $name, int $score): string => "$name ($score)");

// 返回值应为 string
showScore(fn(string $name, int $score): int => $score);

// 缺少第二个参数
showScore(fn(string $name): string => $name);

// 第二个参数应按值传递
showScore(fn(string $name, int &$score): string => $name);
```

以上四种写法都会在传入闭包时编译失败。`tpc` 会指出出错的文件和行号，并报告以下错误。

```text
std::func requires a statically known matching callback signature
```

**签名必须完全匹配**，包括参数个数、顺序、类型、每个参数的引用标记 `&` 和返回类型。参数名可以不同。`mixed` 也有明确含义，不能用它替代签名中的 `string`。

编译器还会检查另外两处。

- **闭包的返回值**。如果闭包写成 `fn(string $name, int $score): string => $score`，声明要求返回字符串，实际返回的却是整数。把箭头右侧改成 `"$score"` 即可。
- **调用点**。如果把 `showScore` 中的调用改为 `$format('Alice', '95')`，第二个实参是字符串，编译器会报告 `std::func argument type does not match its signature`。去掉 `95` 两侧的引号即可。

这些错误发生在程序运行之前，不能用 `try/catch` 捕获。

## 什么时候可以省略类型

直接把箭头函数传给 `showScore` 时，可以省略参数和返回值的类型声明。

```php
showScore(fn($name, $score) => "$name ($score)");
```

编译器从 `showScore` 的参数声明得知 `$name` 是 `string`、`$score` 是 `int`，再从插值字符串推断返回类型。省略类型不会取消检查。

如果要先把闭包存进局部变量，再传给其他函数，建议在创建时写明参数类型。单独写 `$identity = fn($x) => $x;` 时，没有目标签名可供推断，编译器不会根据后面的调用猜测 `$x` 的类型。返回类型无法推断时，请显式声明，并确保每条正常执行路径都返回符合声明的值。

## 返回闭包并保存在属性中

同一个签名也能用在函数返回类型和类属性上。下面把分数单位保存在闭包里，调用时仍然只传姓名和分数。

```php
<?php
class ScoreBoard
{
    public std::func<(string, int): string> $format;
}

function makeFormatter(string $unit): std::func<(string, int): string>
{
    return fn(string $name, int $score): string => "$name $score $unit";
}

function main(): void
{
    $board = new ScoreBoard();
    $board->format = makeFormatter('pts');
    echo ($board->format)('Alice', 95), "\n";
}
```

输出为 `Alice 95 pts`。`$unit` 是闭包捕获的变量，不占用签名里的参数位置。`($board->format)(...)` 先取出属性里的闭包，再调用它。写成 `$board->format(...)` 则是调用对象方法。

编译器会检查 `makeFormatter` 返回的闭包，也会检查写入 `$board->format` 的闭包。重新赋值时，新的闭包仍须匹配原签名。

## 通过引用修改参数

要让回调修改调用方的分数，在签名里写 `int &`，闭包实现里写 `int &$score`。

```php
<?php
function updateScore(std::func<(int &): void> $update): void
{
    $score = 95;
    $update($score);
    echo $score, "\n";
}

function main(): void
{
    updateScore(function (int &$score): void {
        $score++;
    });
}
```

程序输出 `96`。调用时直接传入可写变量 `$score`。不能传入 `95` 或 `$score + 1`。详见[强类型引用](strong-references.md)。

## 什么时候还需要运行时检查

如果希望尽早发现签名错误，请在函数参数、返回值和属性上保留 `std::func`。把闭包存入普通 PHP 数组，或通过 `mixed`、`callable`、`Closure` 等不携带完整签名的接口传递后，编译器可能无法再确定它的签名。

例如，保留前面的 `makeFormatter`，将 `main()` 的函数体替换成下面的代码。

```php
$callbacks = ['score' => makeFormatter('pts')];
$format = $callbacks['score']->toStdFunc<(string, int): string>();
echo $format('Alice', 95), "\n";
```

`toStdFunc` 在运行时核对取出的闭包。签名不匹配或缺少必要的类型信息时，转换会抛出 `TypeError`。转换成功后，编译器就能按恢复的签名检查后续调用。

## 直接传给容器算法的闭包

```php
$values = std::vector<uint16>([100, 200]);
$total = $values->reduce(fn(int $sum, int $n): int => $sum + $n, 0);
echo $total; // 300
```

这里直接传入的闭包可以编译成 C++ lambda。`$sum` 使用 PHP `int`，`$n` 从 `uint16` 存储直接传入，参与加法时按 PHP `int` 计算。这里也可以把第二个形参写成 `uint16 $n`，与元素存储类型一致。`std::func` 签名禁止使用定宽类型。`filter()`、`map()` 和 `sort()` 同样支持[编译期内联闭包](std-containers.md#编译期内联闭包)。保存或转发 `std::func` 仍遵循原有签名和捕获限制。

## 使用限制

- 支持 `int`、`float`、`bool`、`string`、`array`、`object`、类名和 `mixed`，返回类型还支持 `void`。参数数量固定，不支持默认参数、可变参数或按引用返回。
- 要调用具名函数，可以用箭头函数包一层，例如 `fn(string $s): int => strlen($s)`。不能直接把字符串函数名赋给 `std::func`。
- 不能嵌套泛型。若要在 [Std 容器](std-containers.md)中保存签名一致的回调，可以把上例的 `ScoreBoard` 对象存入 `std::vector<ScoreBoard>`。
- 签名包含[原生类](native-class.md)时，只能在编译代码中传递，不能经由 PHP 数组或 `toStdFunc` 恢复。类名匹配和原生对象的示例见[泛型语法](generics.md)。
