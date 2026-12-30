# Native enums

Use `#[Native]` for states, commands or protocol values that stay in compiled TypePHP code. The compiler passes each case by value without registering it with the Zend VM. Use an ordinary enum if you need enum objects in arrays, reflection or dynamic calls.

```php
<?php

#[Native]
enum Status: string
{
    case Pending = 'pending';
    case Finished = 'finished';

    public function isFinished(): bool
    {
        return $this === self::Finished;
    }
}

function describe(Status $status): string
{
    return match ($status) {
        Status::Pending => 'Pending',
        Status::Finished => 'Finished',
    };
}

function main(): void
{
    $status = Status::from('finished');
    echo describe($status);
    echo $status->name;
    echo $status->value;
}
```

For a state with no backing value, use a pure enum such as `#[Native] enum Light { case On; case Off; }`. The expression `Light::On->name` returns `On`.

## Types and nullability

A pure enum exposes `name`. Integer- and string-backed enums also expose `value`, `from()` and `tryFrom()`. Matching backing values do not make distinct enum types interchangeable. You cannot instantiate an enum, change a case or clone it.

`from()` throws `ValueError` for an unknown value. `tryFrom()` returns a nullable enum. Declare `?Status` and check for null or use `?->` or `??`. The input must match the backing type. The compiler diagnoses known mismatches and a wrong dynamic type throws `TypeError`.

```php
$status = Status::tryFrom($input);
if ($status !== null) {
    echo $status->name;
}
```

Native classes can store enum values in instance and static properties. A property without an initializer starts empty, so `isset()` returns false. Only nullable properties accept an explicit null. Reading an empty enum property directly throws `Error`. Passing an empty value to a non-nullable parameter throws `TypeError`.

## Crossing the Zend VM boundary

Keep native enums and containers of them in AOT code. You cannot box them, erase them to `mixed` or `object`, put them into arrays or Zend object properties, pass them to dynamic calls or export them in Zend signatures.

An ordinary class may declare a method taking or returning a native enum. Only direct AOT calls can see it. The method has no Zend registration and `method_exists()` cannot see it. Ordinary class constructors and properties cannot use native enums.

Extract the backing value or name when sending data to PHP. Look it up again using the concrete enum type on return.

```php
$data = ['status' => $status->value];
$status = Status::from($data['status']);
```

## Containers and iteration

```php
$states = Status::cases();
$byName = std::map<string, Status>();
foreach ($states as $state) {
    $byName[$state->name] = $state;
}
echo $byName['Finished']->value;
```

`Status::cases()` returns a `std::vector<Status>` in declaration order. You can assign it inside a branch or loop, reassign a local of the same type, or bind the local again after `unset($states)`. You can also pass it directly to a matching parameter or return it from a native function with that explicit return type.

```php
#[Native]
function statuses(bool $all): std::vector<Status>
{
    return $all ? Status::cases() : std::vector<Status>([Status::Finished]);
}
```

Iterating over `Status::cases()` directly avoids a temporary container. The compiler can evaluate `count(Status::cases())` from the declaration.

```php
foreach (Status::cases() as $index => $state) {
    echo $index, ' ', $state->name, "\n";
}
```

Vector, fixed Array, Map and OrderedMap can store native enum values in C++ storage without GC roots. For map keys, use the case name or backing value. See [Std Containers](std-containers.md).

## Restrictions

- Use the concrete enum type or its nullable form in signatures. Interfaces such as `UnitEnum` and `BackedEnum` cannot carry native enum values.
- Dynamic case names, dynamic method names and conversion to Zend closures are unsupported. For shared state use a native class static property. PHP globals and static locals cannot hold these values.
- Containers of native enum values can be passed to matching parameters. They cannot be returned as boxed containers.
- Use distinct cases of one enum for `switch` labels. Use `match` when branches compute expressions.
