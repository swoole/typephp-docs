TypePHP 编译器提供了三种高精度数值类型，可用于编写高精度数值计算程序，例如科学计算、金融财务计算等场景。

1. **BigInt**（任意精度整数）
1. **Decimal**（任意精度十进制数）
1. **BigFloat**（任意精度浮点数）

## 1. 为什么需要高精度类型

PHP 的原生 `int` 是 64 位有符号整数，最大值为 `9223372036854775807`（约 9.22×10¹⁸）。超过这个范围的整数字面量会被 PHP 解析器静默转换为 `float`（double），丢失有效位数。

PHP 的原生 `float`（IEEE 754 double）最多只能保证约 15–16 位有效数字。对于金融计算、科学计算、密码学等场景，这远远不够。

```php
// PHP 原生行为的精度问题
$a = 123456789012345678901234567890;  // 30 位整数 → 被转为 float，精度丢失
// 实际存储：1.2345678901234568E+29，末尾数字已经不可靠

$b = 0.1 + 0.2;  // 0.30000000000000004 — 经典的浮点误差
```

TypePHP 编译器提供了三种高精度类型，底层基于成熟的 C/C++ 数学库，编译为本地机器码，**零运行时开销**：

| 类型 | 底层库 | 特点 |
|------|--------|------|
| BigInt | GMP (`libgmp`) | 任意精度整数，不会溢出 |
| Decimal | libmpdec | 十进制小数，约 50 位有效数字，无二进制浮点误差 |
| BigFloat | MPFR (`libmpfr`) | 任意精度浮点数，可调精度 |

### Nano 模式的高精度后端

使用 `--nano` 编译时，`BigInt`、`Decimal` 和 `BigFloat` 均由 PHP 源码中内置的
`libbcmath` 实现，不依赖 GMP、mpdecimal 或 MPFR。三种类型的公开 API 和常见运算
语义保持不变，但 Nano 后端不是这些高精度库的逐位等价实现：

| 类型 | 普通模式 | Nano 模式 | 一致性边界 |
|------|----------|-----------|------------|
| BigInt | GMP 任意精度整数 | libbcmath 整数运算 | 整数结果保持精确；实现和性能可能不同 |
| Decimal | mpdecimal，约 50 位有效数字 | libbcmath，最多保留 50 位小数 | 固定小数位与有效数字精度不是同一种模型，边界舍入可能不同 |
| BigFloat | MPFR，256 位二进制精度和浮点指数 | libbcmath，最多保留 64 位小数 | Nano 是定点十进制降级实现，不具备与 MPFR 相同的指数范围和舍入模型 |

> **重要：** 普通模式与 Nano 模式不保证高精度结果逐位一致。超过 Nano 小数精度的
> 部分可能被截断或产生不同的舍入结果；极大或极小的科学计数值、结果字符串格式和
> 运算性能也可能不同。需要跨模式得到相同业务结果时，应显式限制输入范围和小数位，
> 并在应用层使用明确的舍入规则。需要 MPFR 的指数范围或严格可复现结果时，不应使用
> Nano 的 BigFloat 作为 MPFR 的替代品。

---

## 2. 快速开始

使用高精度类型的前提条件：

1. 普通模式需安装对应的 C++ 库（`libgmp-dev`、`libmpdec-dev`、`libmpfr-dev`）；Nano 模式不需要这些外部库

```php
<?php
declare(strict_types=1);

function main(): void {
    // 你的高精度计算代码
    $a = std::bigInt("123456789012345678901234567890");
    $b = std::bigInt("987654321098765432109876543210");
    $sum = $a + $b;
    echo $sum->toString();
}
?>
```

编译运行：

```bash
./tpc my_program.php -o my_program
./my_program
```

> **提示**：Big* 类型只能在 TypePHP 编译模式下使用，不能在普通 PHP 解释器中运行。编译器会在编译期识别 `std::bigInt()` 等构造入口，并直接生成 C++ 代码。

---

## 3. 三种类型概览

### BigInt — 任意精度整数

适用于大整数计算，不会溢出，不会丢失精度。整数除法结果为整数（截断）。

```php
$a = std::bigInt("1234567890123456789012345678901234567890");  // 40 位
$b = $a * 2;  // 80 位，不会溢出
```

### Decimal — 任意精度十进制数

适用于金融计算等需要精确十进制表示的场景。`0.1 + 0.2` 精确等于 `0.3`，不存在二进制浮点误差。

```php
$price = std::decimal("19.99");
$quantity = 3;
$total = $price * $quantity;  // 59.97，精确
```

### BigFloat — 任意精度浮点数

适用于科学计算等需要高精度浮点运算的场景。基于 MPFR，使用二进制浮点但精度远超 IEEE 754 double。

```php
$pi = std::bigFloat("3.141592653589793238462643383279502884197");
$area = $pi * 100 * 100;  // 高精度 π × r²
```

---

## 4. 构造与声明

### 4.1 使用 `std::` 工厂函数

只需要少量高精度值时，用工厂函数逐个构造。编译器会从构造表达式推断类型。传入字符串可以保留输入的十进制数字，适合处理来自文件或网络的数据。

```php
$count = std::bigInt("12345678901234567890");
$price = std::decimal("19.99");
$pi = std::bigFloat("3.14159265358979323846");
```

这三种类型都是不可变的，运算会返回新值。复合赋值的行为见第 7 节。

### 4.2 `use bigint_types`

当文件中的整数运算都需要任意精度时，在文件顶部声明 `use bigint_types;`。即使是 `42` 这样的小整数字面量也会成为 `BigInt`，可以直接使用其方法和运算符。

```php
<?php
use bigint_types;

function main(): void
{
    $a = 42;
    $sum = $a + 10;
    echo $sum->toString(), "\n";  // 52
}
```

### 4.3 `use decimal_types`

声明 `use decimal_types;` 后，编译器按源码中的十进制文本构造 `Decimal`。这条声明只影响浮点字面量。对于运行时读入的金额，可将原始字符串直接传给 `std::decimal()`，避免先转为 `float` 时损失精度。

```php
<?php
use decimal_types;

function main(): void
{
    $a = 3.1;
    $sum = $a->add(2.5);
    echo $sum->toString(), "\n";  // 5.6
}
```

### 4.4 同时启用两种声明

同一个文件可以同时用 `BigInt` 计算整数、用 `Decimal` 计算小数。编译器根据字面量的写法区分两者。

```php
<?php
use bigint_types;
use decimal_types;

function main(): void
{
    $count = 100 + 50;
    $price = 2.5 + 0.75;
    echo $count->toString(), "\n";  // 150
    echo $price->toString(), "\n";  // 3.25
}
```

未启用声明时，编译器仍会自动识别部分超长字面量，详见第 11 节。如果需要的是 ZendPHP 的整数溢出和除法行为，参见[类型系统](types.md)中的 `use varint_types`。

---

## 5. 算术运算

### 5.1 标准运算符

所有标准二元运算符都可以直接用于 Big* 类型：

```php
$a = std::bigInt(100);
$b = std::bigInt(200);

$sum  = $a + $b;    // 加法
$diff = $a - $b;    // 减法
$prod = $a * $b;    // 乘法
$quot = $a / $b;    // 除法（BigInt 为整数除法）
$mod  = $a % $b;    // 取模
$pow  = $a ** 10;   // 幂运算（BigInt 支持）

// 一元取负
$neg  = -$a;        // 取负
```

生成的 C++ 代码示例（`$a + $b`）：

```cpp
php::BigInt::add(a, b)      // BigInt 加法
php::BigInt::sub(a, b)      // BigInt 减法
php::BigInt::mul(a, b)      // BigInt 乘法
php::BigInt::div(a, b)      // BigInt 除法
php::BigInt::mod(a, b)      // BigInt 取模
php::BigInt::pow(a, b)      // BigInt 幂运算
```

### 5.2 与 int / float 混合运算

Big* 类型可以自由地与普通 int 和 float 混合运算，编译器自动进行类型提升：

```php
$a = std::bigInt(100);

$b = $a + 50;       // BigInt + Int → BigInt
$c = 200 + $a;      // Int + BigInt → BigInt
$d = $a * 3.5;      // BigInt * Float → 编译错误！
                    // 浮点数无法精确提升为 BigInt，
                    // 应使用 Decimal 或 BigFloat
```

### 5.3 BigInt 除法注意事项

`BigInt / BigInt` 是整数除法（截断），类似于 PHP 的 `intdiv()`：

```php
$a = std::bigInt(100);
$b = $a / 3;  // 33（不是 33.333...）
```

如果需要精确的小数结果，先将操作数转换为 Decimal：

```php
$a = std::bigInt(100);
$result = std::decimal($a->toString()) / std::decimal("3");
// 33.333333333...
```

### 5.4 各类型支持的运算符汇总

| 运算符 | BigInt | Decimal | BigFloat |
|--------|--------|---------|----------|
| `+` `-` `*` | ✅ | ✅ | ✅ |
| `/` | ✅ 整数除法 | ✅ | ✅ |
| `%` | ✅ | ✅ | ❌ |
| `**` | ✅ | ❌ | ❌ |
| `-` (一元取负) | ✅ | ✅ | ✅ |
| `&` `\|` `^` `~` | ✅ | ❌ | ❌ |
| `<<` `>>` | ✅ | ❌ | ❌ |
| `&=` `\|=` `^=` | ✅ | ❌ | ❌ |
| `<<=` `>>=` | ✅ | ❌ | ❌ |

---

## 6. 比较运算

所有六种比较运算符均可用于 Big* 类型：

```php
$a = std::bigInt(100);
$b = 200;

// 比较运算返回 bool（需要 (int) 转换输出）
echo (int)($a < $b);     // 1 (true)   → cmp(a,b) < 0
echo (int)($a > $b);     // 0 (false)  → cmp(a,b) > 0
echo (int)($a <= 100);   // 1 (true)   → cmp(a,b) <= 0
echo (int)($a >= 100);   // 1 (true)   → cmp(a,b) >= 0
echo (int)($a == 100);   // 1 (true)   → cmp(a,b) == 0
echo (int)($a != 50);    // 1 (true)   → cmp(a,b) != 0

// 太空船运算符
$cmp = $a <=> $b;        // -1 ($a < $b)
echo (int)$cmp;          // -1
```

生成的 C++ 代码示例：

```cpp
php::BigInt::cmp(a, b) < 0    // a < b
php::BigInt::cmp(a, b) == 0   // a == b
php::BigInt::cmp(a, b) != 0   // a != b
php::BigInt::cmp(a, b)        // a <=> b（直接返回 -1/0/1）
```

---

## 7. 复合赋值

Big* 类型**支持** `+=`、`-=`、`*=`、`/=`、`%=` 等复合赋值运算符。

### 7.1 工作方式

Big* 类型是**不可变的**（immutable）。`$a += 50` 在编译时被展开为 `$a = BigInt::add($a, 50)`——创建一个新值然后赋值给原变量。

```php
$a = std::bigInt(100);
$a += 50;          // → a = php::BigInt::add(a, php::newBigInt(50))
echo $a->toString();  // "150"

$a -= 30;          // → a = php::BigInt::sub(a, php::newBigInt(30))
$a *= 5;           // → a = php::BigInt::mul(a, php::newBigInt(5))
$a /= 3;           // → a = php::BigInt::div(a, php::newBigInt(3))
$a %= 7;           // → a = php::BigInt::mod(a, php::newBigInt(7))
```

Decimal 和 BigFloat 同样支持：

```php
// Decimal 复合赋值
$d = std::decimal("100.50");
$d += 25.25;       // → d = php::Decimal::add(d, php::newDecimal("25.25"))
$d -= 123.45;      // → d = php::Decimal::sub(d, php::newDecimal("123.45"))
$d *= 2;           // → d = php::Decimal::mul(d, php::newDecimal(2))
$d /= 4;           // → d = php::Decimal::div(d, php::newDecimal(4))
$d %= 5.0;         // → d = php::Decimal::mod(d, php::newDecimal("5.0"))

// BigFloat 复合赋值（不支持 %=）
$bf = std::bigFloat(100.0);
$bf += 50.0;
$bf -= 30.0;
$bf *= 2.0;
$bf /= 3.0;
```

<a id="big-number-increment"></a>

### 7.2 `++` / `--` 不可用

由于 Big* 类型是不可变的，`++` / `--` 运算符在语义上不匹配。编译器会给出清晰的错误提示：

```php
$a = std::bigInt(100);
$a++;  // ❌ 编译错误：Cannot use ++ on php::BigInt. Use += 1 instead.
++$a;  // ❌ 编译错误：Cannot use ++ on php::BigInt. Use += 1 instead.
--$a;  // ❌ 编译错误：Cannot use -- on php::BigInt. Use -= 1 instead.
```

正确的替代写法：

```php
$a += 1;   // ✅ 代替 $a++
$a -= 1;   // ✅ 代替 $a--
```

---

## 8. 通用方法调用

Big* 类型支持通过 `$value->method()` 语法（通用方法/Universal Methods）调用方法。这些调用在编译时被翻译为对应的 C++ 静态函数，**零运行时开销**。

### 8.1 BigInt 方法

```php
$a = std::bigInt("12345678901234567890");

// 算术方法（均返回新的 BigInt）
$b = $a->add(1);        // 加法：$a + 1
$c = $a->sub(1);        // 减法：$a - 1
$d = $a->mul(2);        // 乘法：$a * 2
$e = $a->div(10);       // 除法：$a / 10
$f = $a->mod(1000000);  // 取模：$a % 1000000
$g = $a->pow(3);        // 幂运算：$a ** 3

// 一元方法
$h = $a->neg();         // 取负：-$a
$i = $a->abs();         // 绝对值

// 特殊方法
$j = $a->gcd(15);       // 最大公约数：gcd($a, 15)
$k = $a->divmod(3);     // 商和余数：返回 [$quotient, $remainder]
$l = $a->powmod(5, 97); // 模幂：($a ** 5) % 97
$m = $a->sqrt();        // 平方根（截断取整）

// 位运算方法
$n = $a->bitAnd(0xFF);       // 按位与：$a & 0xFF
$o = $a->bitOr(0xFF);        // 按位或：$a | 0xFF
$p = $a->bitXor(0xFF);       // 按位异或：$a ^ 0xFF
$q = $a->bitNot();           // 按位取反：~$a
$r = $a->testBit(3);         // 测试第 3 位是否为 1
$s = $a->popCount();         // 二进制中 1 的个数
$t = $a->bitShiftLeft(3);    // 左移：$a << 3
$u = $a->bitShiftRight(2);   // 右移：$a >> 2

// 比较方法
$cmp = $a->cmp(100);    // 比较：返回 -1/0/1
if ($a->cmp(100) > 0) { /* $a > 100 */ }

// 类型转换方法
echo $a->toString();    // 转字符串："12345678901234567890"
echo $a->toInt();       // 转 int（可能截断）
echo $a->toFloat();     // 转 float（可能丢精度）
```

### 8.2 Decimal 方法

```php
$d = std::decimal("123.456");

// 算术方法
echo $d->add(std::decimal("50.25"))->toString();  // "173.706"
echo $d->sub(std::decimal("50.25"))->toString();  // "73.206"
echo $d->mul(2)->toString();                      // "246.912"
echo $d->div(3)->toString();                      // "41.152"
echo $d->mod(std::decimal("5.0"))->toString();    // "3.456"
echo $d->pow(2)->toString();                      // "15241.543936"

// 特殊方法
$q = $d->divmod(std::decimal("10"));  // 商和余数：[$q, $r]
echo $d->powmod(3, std::decimal("100"))->toString();  // 模幂：($d**3) % 100
echo $d->sqrt()->toString();          // 平方根
echo $d->floor()->toString();         // 向下取整
echo $d->ceil()->toString();          // 向上取整
echo $d->round()->toString();         // 四舍五入到整数
echo $d->round(2)->toString();        // 保留 2 位小数

// 一元方法
echo $d->neg()->toString();   // "-123.456"
echo $d->abs()->toString();   // "123.456"

// 比较与转换
echo $d->cmp(std::decimal("100")) > 0 ? "greater" : "less";  // "greater"
echo $d->toInt();             // 123
echo $d->toFloat();           // 123.456
echo $d->toString();          // "123.456"
```

### 8.3 BigFloat 方法

```php
$bf = std::bigFloat(3.14159265);

echo $bf->add(1.0)->toString();   // "4.14159265..."
echo $bf->mul(2.0)->toString();   // "6.2831853..."
echo $bf->div(2.0)->toFloat();    // 1.570796325
echo $bf->neg()->toString();      // "-3.14159265..."
echo $bf->abs()->toString();      // "3.14159265..."

// 比较
echo $bf->cmp(3.0);               // > 0（$bf > 3.0）
```

### 8.4 通用方法 vs 运算符

运算符和方法调用在功能上等价，选择哪种取决于代码风格：

```php
$a = std::bigInt(100);
$b = std::bigInt(50);

// 两种等价写法
$result1 = $a + $b;             // 运算符风格
$result2 = $a->add($b);         // 方法调用风格

// 方法调用支持链式调用
$result3 = $a->add(10)->mul(2)->sub(5)->toString();  // "215"
```

---

## 9. 类型转换

### 9.1 Big* 之间的转换

```php
// BigInt → Decimal（精确，推荐方式）
$big = std::bigInt("12345678901234567890");
$dec = std::decimal($big->toString());

// Decimal → BigInt（截断小数部分）
$d = std::decimal("123.456");
$i = std::bigInt($d->toInt());  // 123

// Int → BigInt / Decimal / BigFloat
$bi = std::bigInt(42);
$dc = std::decimal(42);
$bf = std::bigFloat(42);

// Float → BigFloat（Float → Decimal 不推荐直接使用 float 字面量）
$bf2 = std::bigFloat(3.14);

// 任意类型 → BigFloat
$bf3 = std::bigFloat($big->toString());
```

### 9.2 Big* 与普通类型的转换

```php
// BigInt → 普通类型
$a = std::bigInt("99999999999999999999");
$s = $a->toString();  // "99999999999999999999"
$i = $a->toInt();     // PHP_INT_MAX（超出范围时截断）
$f = $a->toFloat();   // 1.0E+20（可能丢失精度）

// 普通类型 → BigInt（通过编译期函数）
$b = std::bigInt(42);           // int → BigInt
$c = std::bigInt("123456...");  // string → BigInt
```

### 9.3 跨类型隐式混合的限制

编译器会阻止可能导致精度损失的跨类型隐式混合运算：

```php
$a = std::bigFloat(100.5);
$b = std::bigInt(200);

$c = $a + $b;  // ❌ 编译错误：Cannot mix BigFloat and BigInt implicitly.
               //    Use std::bigFloat() to convert explicitly.

// 正确的做法：显式转换
$c = $a + std::bigFloat($b->toString());  // ✅
```

| 组合 | 是否允许 | 说明 |
|------|---------|------|
| BigInt + BigFloat | ❌ 编译错误 | 精密度量不同，需显式转换 |
| BigInt + Decimal | ❌ 编译错误 | 精密度量不同，需显式转换 |
| BigFloat + Decimal | ❌ 编译错误 | 精密度量不同，需显式转换 |
| BigInt + Int | ✅ 自动提升 Int → BigInt | 无精度损失 |
| BigInt + Float | ❌ 编译错误 | Float 无法精确提升为 BigInt |
| Decimal + Int | ✅ 自动提升 Int → Decimal | 无精度损失 |
| Decimal + Float | ✅ 自动提升 Float → Decimal | 可能有微小误差 |
| BigFloat + Int | ✅ 自动提升 Int → BigFloat | 无精度损失 |
| BigFloat + Float | ✅ 自动提升 Float → BigFloat | 无精度损失 |

---

## 10. 混合运算与类型提升

当 Big* 类型与普通 Int/Float 混合运算时，编译器按优先级确定运算类型：

```
BigFloat  >  Decimal  >  BigInt  >  Float  >  Int
```

**规则**：

1. 若任一操作数是 Var（非原生类型），则全部转为 Var，使用 ZendVM 运行时运算
2. 若两操作数均为 Int/Float，则 Float 优先（Int → Float）
3. 若任一操作数为 Big* 类型，则另一操作数自动提升为同类型（Int → BigInt 等）

```php
// 类型提升示例
$a = std::bigInt(100);
$b = 50;                // Int

$c = $a + $b;           // BigInt + Int → BigInt
                        // $b 自动提升为 BigInt

$d = std::decimal("10.5");
$e = $d + 3;            // Decimal + Int → Decimal
                        // 3 自动提升为 Decimal

$f = std::bigFloat(1.5);
$g = $f + 2.0;          // BigFloat + Float → BigFloat
                        // 2.0 自动提升为 BigFloat
```

---

## 11. 超长字面量自动识别

未启用高精度字面量声明时，编译器会检查源码中的数字。合法的数字分隔符 `_` 不计入位数。

- **整数**。超出原生 `int` 范围、被 PHP 解析器读为浮点数的纯十进制整数字面量，去掉前导零后达到 19 位时，编译器从原文构造 `BigInt`。在 64 位平台上，`1000000000000000000` 虽有 19 位，仍能放入 `int`。
- **小数与科学计数法**。尾数至少有 16 位有效数字，且转为 `float` 再写成最短可往返的十进制表示后数值发生变化时，编译器构造 `Decimal`。尾数首尾的零和指数部分不计入有效位数。

```php
$count = 12_345_678_901_234_567_890;  // BigInt
$pi = 3.14159265358979323846;          // Decimal
$epsilon = 2.220446049250313E-16;     // float
```

如果业务要求某个值始终使用指定类型，请选用第 4 节的工厂函数或文件级声明。

---

## 12. 限制与注意事项

### 12.1 不可变性

所有 Big* 类型是**不可变的**。每次运算创建新值：

```php
$a = std::bigInt(100);
$b = $a->add(50);    // $a 依然是 100，$b 是 150
$c = $a + 50;        // $a 依然是 100，$c 是 150
```

### 12.2 `++` / `--` 不支持

参见 [第 7.2 节](#big-number-increment)。使用 `+= 1` / `-= 1` 代替。

### 12.3 BigFloat 不支持 `%` 和 `**`

```php
$bf = std::bigFloat(10.0);
$bf %= 3;   // ❌ 编译错误
$bf ** 2;   // ❌ 编译错误
```

### 12.4 Decimal 不支持 `**`

```php
$d = std::decimal("10.5");
$d ** 2;    // ❌ 编译错误
```

### 12.5 跨 Big* 类型不能隐式混合

BigFloat、Decimal、BigInt 之间必须显式转换：

```php
$a = std::bigFloat(100.5);
$b = std::bigInt(200);
$c = $a + $b;  // ❌ 编译错误
// 改为
$c = $a + std::bigFloat($b->toString());  // ✅
```

### 12.6 不能在普通 PHP 解释器中运行

Big* 类型是 TypePHP 编译器的专有特性，依赖编译期代码生成和 C++ 底层库。源码不能被 `php` 命令直接解释执行。

### 12.7 保持 Big* 值的静态类型

Big* 构造函数会自动推断对应的固定高精度类型。除非确实需要动态存储，否则不要用 `std::any()` 包装它们，因为这会丢失静态类型信息。

---

## 13. 完整示例

### 13.1 大整数阶乘

```php
<?php
declare(strict_types=1);

/**
 * 计算 n 的阶乘，支持任意大的结果
 */
function factorial(int $n): void {
    $result = std::bigInt(1);
    for ($i = 2; $i <= $n; $i++) {
        $result *= $i;
    }
    echo "{$n}! = " . $result->toString() . "\n";
    echo "位数: " . strlen($result->toString()) . "\n";
}

function main(): void {
    factorial(10);   // 10! = 3628800
    factorial(50);   // 3041409320171337804361260816606476884...
    factorial(100);  // 933262154439441526816992388562667004...
}
?>
```

### 13.2 金融计算：订单明细

```php
<?php
declare(strict_types=1);

function main(): void {
    // 使用 Decimal 精确表示金额
    $price = std::decimal("19.99");
    $quantity = 3;
    $taxRate = std::decimal("0.08");

    $subtotal = $price * $quantity;
    $tax = $subtotal * $taxRate;
    $total = $subtotal + $tax;

    echo "单价: " . $price->toString() . "\n";
    echo "数量: {$quantity}\n";
    echo "小计: " . $subtotal->toString() . "\n";
    echo "税额: " . $tax->toString() . "\n";
    echo "总计: " . $total->toString() . "\n";
}
?>
```

输出：

```
单价: 19.99
数量: 3
小计: 59.97
税额: 4.7976
总计: 64.7676
```

### 13.3 高精度圆周率计算

```php
<?php
declare(strict_types=1);

function main(): void {
    // 使用 BigFloat 进行高精度数学运算
    $pi = std::bigFloat("3.141592653589793238462643383279502884197");
    $radius = 100;

    // 圆面积
    $area = $pi * std::bigFloat($radius * $radius);
    echo "圆面积: " . $area->toString() . "\n";

    // 圆周长
    $circumference = $pi * std::bigFloat(2 * $radius);
    echo "圆周长: " . $circumference->toString() . "\n";

    // 比较
    $earthRadius = 6371;
    $earthArea = $pi * std::bigFloat($earthRadius * $earthRadius);
    echo "如果半径是 {$earthRadius}km...\n";
    echo "面积约: " . $earthArea->toInt() . " km²\n";
}
?>
```

### 13.4 综合示例：多种类型混合

```php
<?php
declare(strict_types=1);

function main(): void {
    // BigInt — 大整数运算
    $big = std::bigInt("100000000000000000000");
    $big += std::bigInt("99999999999999999999");
    echo "BigInt: " . $big->toString() . "\n";

    // 运算符 + 比较
    $a = std::bigInt(100);
    echo "BigInt + Int: " . ($a + 50)->toString() . "\n";
    echo "BigInt * 5: " . ($a * 5)->toString() . "\n";
    echo "BigInt > 50: " . (int)($a > 50) . "\n";
    echo "a == 100: " . (int)($a == 100) . "\n";

    // Unary minus
    $neg = -$a;
    echo "-a: " . $neg->toString() . "\n";

    // Decimal — 精确十进制运算
    $price = std::decimal("99.99");
    $price *= 3;   // 复合赋值
    echo "价格 × 3: " . $price->toString() . "\n";

    // 比较
    $d = std::decimal("100.25");
    echo "d > 50: " . (int)($d > 50) . "\n";
    echo "d != 100: " . (int)($d != 100) . "\n";

    // BigFloat — 高精度浮点
    $bf = std::bigFloat(3.14159);
    $bf *= 2.0;
    echo "pi × 2: " . $bf->toString() . "\n";

    // 方法链式调用
    $result = std::bigInt(100)
        ->add(50)
        ->mul(3)
        ->sub(100)
        ->toString();
    echo "100 + 50 × 3 - 100 = " . $result . "\n";
}
?>
```

输出：

```
BigInt: 200000000000000000099
BigInt + Int: 150
BigInt * 5: 500
BigInt > 50: 1
a == 100: 1
-a: -100
价格 × 3: 299.97
d > 50: 1
d != 100: 1
pi × 2: 6.2831800000000000
100 + 50 × 3 - 100 = 350
```
