# Typed Functions

A `Closure` parameter requires a closure. Use `std::func` to specify the types of its parameters and its return value. **When the signature is known, a mismatch is a compile-time error.** The compiler checks the signature where you pass the closure, before the callback ever runs.

## Declare the parameters and return type

Suppose callers can choose how a report displays a score. The callback receives a name and a score and must return one line of text.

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

Save this as `score.php` and [compile and run it](compile.md) with `tpc score.php --job 1 --run`. The program prints two lines.

```text
Alice (95)
Alice 95/100
```

Read `std::func<(string, int): string>` from left to right. The parentheses list the inputs, and the type after the colon describes the result.

| Syntax | Meaning |
| --- | --- |
| `(string, int)` | The first argument is a string and the second is an integer. Pass them in that order. |
| `: string` | The closure must return a string. |
| `$format` | This variable holds the closure. Call it with `$format('Alice', 95)`. |

The outer `: void` belongs to `showScore`, which prints the result. The inner `: string` belongs to `$format`, which supplies the text to print. Both the arrow function and the anonymous function match this signature.

Use `std::func` as a type declaration. It has no constructor. Keep `<` immediately after `func`. An empty parameter list is `()`, as in `std::func<(): void>`.

## Catch mistakes at compile time

Replace both calls in `main()` with any one of these lines. Try one at a time.

```php
// The first parameter must be a string.
showScore(fn(int $name, int $score): string => "$name ($score)");

// The result must be a string.
showScore(fn(string $name, int $score): int => $score);

// The second parameter is missing.
showScore(fn(string $name): string => $name);

// The second parameter must be passed by value.
showScore(fn(string $name, int &$score): string => $name);
```

All four fail to compile at the point where you pass the closure. `tpc` reports the following error along with the file and line number.

```text
std::func requires a statically known matching callback signature
```

**Signatures must match exactly.** Check the parameter count, order, types, each reference marker `&` and the return type. Parameter names may differ. A parameter declared as `mixed` does not match a `string` parameter.

The compiler also checks two other places.

- **The closure body.** The closure `fn(string $name, int $score): string => $score` declares a string result but returns an integer. Change the expression after the arrow to `"$score"`.
- **The call site.** Changing the call inside `showScore` to `$format('Alice', '95')` passes a string as the second argument. The compiler reports `std::func argument type does not match its signature`. Remove the quotes around `95`.

These errors occur before the program runs, so `try/catch` cannot intercept them.

## When you can omit types

When passing an arrow function directly to `showScore`, you can omit the parameter and result types.

```php
showScore(fn($name, $score) => "$name ($score)");
```

The declaration of `showScore` tells the compiler that `$name` is a `string` and `$score` is an `int`. The compiler infers a `string` return type from the interpolated string. It still checks the signature.

When storing a closure in a local variable first, declare the parameter types where you create it. A standalone assignment like `$identity = fn($x) => $x;` has no expected signature. The compiler does not infer the type of `$x` from later calls. If it cannot infer a return type, declare one explicitly and make sure every normal path returns a matching value.

## Return a closure and store it in a property

The same signature works as a function return type and a property type. Here the closure captures the unit so callers still pass just the name and score.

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

The output is `Alice 95 pts`. The captured variable `$unit` takes no parameter slot. The parentheses in `($board->format)(...)` read the closure from the property before calling it. Writing `$board->format(...)` would call a method.

The compiler checks the closure returned by `makeFormatter` and the one assigned to `$board->format`. Any replacement must match the same signature.

## Change an argument by reference

To let a callback update the caller's score, write `int &` in the signature and `int &$score` in the closure.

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

The program prints `96`. Pass the writable variable `$score` directly. A literal like `95` or an expression like `$score + 1` cannot be passed by reference. See [Typed References](strong-references.md).

## When a runtime check is necessary

Keep `std::func` on parameters, return types and properties to catch signature errors early. Storing a closure in an array or passing it through `mixed`, `callable` or `Closure` can lose the information the compiler needs to check its signature.

Keep `makeFormatter` from the earlier example and replace the body of `main()` with the following code.

```php
$callbacks = ['score' => makeFormatter('pts')];
$format = $callbacks['score']->toStdFunc<(string, int): string>();
echo $format('Alice', 95), "\n";
```

`toStdFunc` checks the retrieved closure at runtime. It throws `TypeError` if the signature differs or required type information is missing. After a successful conversion, the compiler can check subsequent calls against the recovered signature.

## Closures passed directly to container algorithms

```php
$values = std::vector<uint16>([100, 200]);
$total = $values->reduce(fn(int $sum, int $n): int => $sum + $n, 0);
echo $total; // 300
```

The compiler can emit this closure as a C++ lambda. `$sum` uses PHP `int`. The lambda receives `$n` directly from `uint16` storage and adds it using PHP `int` semantics. You can also write `uint16 $n` for the second parameter to match the stored element type. Fixed-width types are forbidden in `std::func` signatures. `filter()`, `map()` and `sort()` also support [compile-time inline closures](std-containers.md#compile-time-inline-closures). Stored and forwarded `std::func` callbacks retain their existing signature and capture restrictions.

## Limits

- Parameters support `int`, `float`, `bool`, `string`, `array`, `object`, class names and `mixed`. Results also support `void`. Signatures require a fixed number of parameters. Default arguments, variadic parameters and returns by reference are unsupported.
- To call a named function, wrap it in an arrow function such as `fn(string $s): int => strlen($s)`. You cannot assign a string function name directly to `std::func`.
- Generic types cannot be nested. To store callbacks with one signature in a [Std container](std-containers.md), put the `ScoreBoard` objects from the example in a `std::vector<ScoreBoard>`.
- A signature containing a [Native class](native-class.md) stays in compiled code. It cannot pass through arrays or be recovered with `toStdFunc`. See [Generic Syntax](generics.md) for class matching rules and Native object examples.
