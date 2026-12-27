## 1. 框架和类库是否编译

`vendor` 目录中的框架和类库，建议仍然使用 `Composer Autoload` 加载不编译。或者使用白名单配置的方式，单独对部分`vendor`子目录进行编译。

若`vendor`子目录中的个别`PHP`文件不支持静态编译，还可以配置`ignore`忽略部分文件。

```yaml
name: thinkphp
type: ext
version: 0.0.1
cxxflags: |
  -std=c++14
  -Wall
sources:
  - ./src/think
  - ./vendor/topthink/think-helper/src
  - ./vendor/topthink/think-orm/src
  - ./vendor/topthink/think-container/src
ignore:
  - ./vendor/topthink/think-helper/src/functions.php
```

## 2. 如何打包分发
TypePHP 编译器与`Golang`这样的静态编译方式不同，为了减少文件尺寸，采用了动态链接的方式，因此需要依赖操作系统的`.so`库。因此编译生成的二进制文件部署分发需要遵循下列规则：

1. 操作系统必须一致，安装的基础库列表需要保持一致，可使用`apt/yum/dnf`等操作系统包管理工具自动完成
2. 在编译机构建`PHP`和`PHPX`，产生`libphp.so`和`libphpx.so`，保存至包中
3. 所有`PHP`扩展均使用静态编译的方式，直接编译到`PHP`中，而不是动态加载

最终分发的软件包中，应包含下列内容：

- 编译生成的二进制可执行文件
- `libphp.so`和`libphpx.so`
- `vendor/` 目录中的开源框架和类库文件

> 若动态加载了`PHP`扩展，需要将其`.so`复制到软件包中

## 3. 是否可使用 `__FILE__` 和 `__DIR__`

由于TypePHP 编译器是在编译阶段确定 `__FILE__` 和 `__DIR__` 魔术常量的值，因此最终的目录是编译时`.php`文件的路径，而不是运行时。因此虽然可以使用魔术常量，但它的结果与预期可能不一致。建议使用 `getcwd()` 或者其他配置文件方式确定最终运行时的目录。

## 4. 是否可以继承动态类

项目中如果某个类必须要继承自`vendor`目录文件定义的动态类。则必须将整个继承链上的所有类全部作为静态编译的类。

例如：
`App\Controller\TestController` 继承自 `Framework\Controller`，而`Framework\Controller`又继承自`Framework\BaseController`。那么这`3`个类就必须全部为静态编译类。

## 5. 函数参数返回值、类属性是否不标注类型？

可以。无类型标注时将自动默认为`any`类型。例如：
```php
function foo($a, $b, $c) {
}

class Bar {
    public $prop1;
    static public $prop2;
}
```

类型是非强制性的，TypePHP 编译器将自动作为`any`类型编译生成指令。但建议对所有函数、类属性标注类型，明确类型可以让编译器生成性能更好代码。

## 6. Nullable、UnionType 与 IntersectionType
由于 `Nullable`、`UnionType` 与 `IntersectionType` 类型在静态阶段无法展开为单一确定类型，编译器在处理时会将其视为 `any` 类型，无法进行更多性能优化。运行时 type check 仍会保留，避免绕过 PHP 类型约束。

建议使用这些类型时，在逻辑链条中加入 `toObject()` 类型接续，使得编译器可以恢复具体对象类型并优化后续调用。如果希望继续保留动态行为，可使用 `toAny()` 或 `std::any()` 显式降级。

```php
function foo(): ?MyClass {
}

function bar(): MyClass1 | MyClass2 {
}

function baz(): ?MyClass {
}

function main() {
    $rs = foo();
    if ($rs == null) {
        // 失败分支
    }
    // 类型接续
    $o = $rs->toObject(MyClass::class);
    // 生成原生方法调用
    $o->someMethod();

    $rs = bar();
    if ($rs instanceof MyClass1) {
        $o1 = $rs->toObject(MyClass1::class);
        $o1->someMethod();
    } elseif ($rs instanceof MyClass2 ) {
        $o2 = $rs->toObject(MyClass2::class);
        $o2->someMethod();
    }

    $rs = baz();
    if ($rs !== null) {
        $o = $rs->toObject(MyClass::class);
        $o->someMethod();
    }
}
```

## 7. 建议减少 `readonly` 与 Property Hooks 的使用

`readonly` 与 Property Hooks 均为运行时实现，使用它们时编译器无法对属性访问做任何优化，且需要额外插入对象级钩子。密集访问场景下，相比普通属性会慢一个数量级以上。

**替代 `readonly`**：使用 `private` 属性，它在类外同样不可访问，但保留完整的优化能力；需要对外暴露只读访问时再加 `#[Getter]`。

```php
class Config
{
    #[Getter]
    private int $port;

    public function total(int $n): int
    {
        $t = 0;
        for ($i = 0; $i < $n; $i++) {
            $t += $this->port;   // 类内直接访问，不要用 getValue()
        }
        return $t;
    }
}
```

**替代 Property Hooks**：类内直接访问后备属性，把 Hook 留给对外接口。

```php
class Order
{
    public int $totalFen = 0;

    public int $totalYuan {
        get {
            return intdiv($this->totalFen, 100);
        }
    }

    public function sumFen(int $n): int
    {
        $t = 0;
        for ($i = 0; $i < $n; $i++) {
            $t += $this->totalFen;   // 而不是 $this->totalYuan
        }
        return $t;
    }
}
```

> 把 Property Hook 改写成普通方法不会带来性能提升，两者都是函数调用；`#[Getter]` 生成的方法调用同理。真正的差别在于「属性访问」与「方法调用」。非高频路径可以正常使用这两个特性。

## 8. 用原生类的静态属性代替 `global` 变量

`global` 变量没有固定的声明类型，AOT 代码和 ZendVM 共享同一个变量。即使在 AOT 代码中把它初始化为整数，动态脚本也可以通过 `$GLOBALS` 把它改为其他类型。编译器必须保留动态读写语义，无法对这个共享变量应用依赖固定类型的优化。

如果多个函数只需在 AOT 代码中共享状态，建议用原生类中声明了具体类型的 `static` 属性代替 `global` 变量。例如，统计慢请求时，可以把 `global $limitMs, $slowCount;` 换成下面两个 `int` 属性。编译器可以直接生成整数比较和自增操作。

```php
<?php
#[Native]
class RequestStats
{
    public static int $limitMs = 100;
    public static int $slowCount = 0;
}

function record(int $ms): void
{
    if ($ms >= RequestStats::$limitMs) {
        RequestStats::$slowCount++;
    }
}

function main(): void
{
    foreach ([35, 100, 42, 180] as $ms) {
        record($ms);
    }
    echo RequestStats::$slowCount; // 2
}
```

`main()` 和 `record()` 通过类名访问同一份状态，无需创建 `RequestStats` 实例。耗时达到 100 毫秒的请求有两个，程序输出 `2`。如果把属性声明为 `mixed`，即使加了 `static`，仍会丢失具体类型信息。详见[类型擦除与恢复](type-erasure.md)。

- [原生类的静态属性](native-class.md#静态属性)只供 AOT 代码访问。需要让 ZendVM 动态脚本直接读写的状态应保留在普通 PHP 对象等可访问的位置。
- 在常驻进程中，如果要按批次统计，请在每批开始前将 `RequestStats::$slowCount` 重置为 `0`。静态属性不会为每个协程自动隔离。当前用户等需要独立保存的数据，建议通过 `handle(User $user)` 这样的强类型参数传递。
