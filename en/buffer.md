# Strings and buffers

A TypePHP `string` is an immutable sequence of bytes. Use `std::readBuffer($str)` to decode a message
and `std::writeBuffer()` to build one. Each method has a fixed return type.

| Factory | Return type | Initial state |
|---|---|---|
| `std::readBuffer(string $str)` | `Std\ReadBuffer` | Shares the input string and starts reading at byte 0. |
| `std::writeBuffer(int $capacity = 0)` | `Std\WriteBuffer` | Reserves `$capacity` bytes. Length and write position start at 0. |

If you know the packet size, use `std::writeBuffer(1024)` to reserve 1024 bytes up front and avoid repeated allocations.
Reserving space writes no data. The buffer grows automatically if you exceed the initial capacity.
A negative capacity throws `ValueError`. If you learn the size later, call `reserve()`.

`std::readBuffer('')` creates an empty reader. The classes `Std\ReadBuffer` and `Std\WriteBuffer`
can appear in parameter, return and property declarations. They require Zend and are unavailable on Nano and WASI.

## Encode and decode a packet

The first four bytes store the remaining length in big-endian order. They precede a two-byte command,
a one-byte version, a four-byte little-endian float and the body. Rewinding to write the length leaves the body intact.

```php
<?php

function encode(int $command, float $value, string $body): string
{
    $w = std::writeBuffer(11 + strlen($body));
    $w->fill(0, 4);
    $w->writeInt($command, Bin::UInt16BE);
    $w->writeByte(1);
    $w->writeFloat($value, Bin::Float32LE);
    $w->writeBytes($body);
    $w->rewind();
    $w->writeInt($w->length() - 4, Bin::UInt32BE);
    return $w->toString();
}

function main(): void
{
    $r = std::readBuffer(encode(1001, 1.5, 'OK'));
    $length = $r->readInt(Bin::UInt32BE);
    if ($length < 7 || $length !== $r->remaining()) {
        throw new ValueError('Invalid packet length');
    }
    $command = $r->readInt(Bin::UInt16BE);
    $version = $r->readByte();
    $value = $r->readFloat(Bin::Float32LE);
    $body = $r->readBytes();
    echo $command, '/', $version, '/', $value, '/', $body; // 1001/1/1.5/OK
}
```

## Positions and snapshots

All positions and lengths count bytes. Each successful transfer advances the cursor by the number of bytes transferred.
Reading keeps the original bytes. Writing overwrites bytes at the cursor and grows the buffer as needed.

| Shared method | Behavior |
|---|---|
| `length(): int` | Return the total length in bytes. |
| `tell(): int` | Return the current cursor position. |
| `seek(int $offset, int $whence = SEEK_SET): void` | Move relative to the start, current position (`SEEK_CUR`) or end (`SEEK_END`). |
| `rewind(): void` | Return to the start, equivalent to `seek(0)`. |
| `toString(): string` | Return an immutable snapshot of all bytes without moving the cursor. Casting to `string` works too. |

Neither type allows negative positions. A reader can seek up to the end of its input. A writer can seek past the end.
Moving the cursor alone allocates no storage. The next non-empty write fills any gap with zeros.

```php
$w = std::writeBuffer();
$w->seek(1024);            // Position 1024, length and capacity still 0
$w->writeByte(65);         // 1024 zero bytes followed by 'A'
$w->seek(-1, SEEK_END);
$w->writeByte(ord('B'));   // Overwrite the last byte, keeping length 1025
```

Assignment and argument passing share the same cursor. A clone starts at the same position and moves independently.
Cloning, creating a reader from a string and calling `toString()` share the underlying string.
A writer separates shared storage before modifying it, preserving existing snapshots.

## Std\ReadBuffer

| Method | Behavior |
|---|---|
| `readByte(): int` | Read an unsigned byte as an integer from 0 to 255. |
| `readInt(Bin $format): int` | Decode an integer. |
| `readBigInt(Bin $format): BigInt` | Read UInt64, Int128 or UInt128 as an exact integer. |
| `readFloat(Bin $format): float` | Decode a floating-point number. |
| `readBytes(?int $length = null): string` | Read exactly this many bytes. Omit the length or pass `null` to read the remainder. |
| `slice(int $length): Std\ReadBuffer` | Take a read-only view of the next bytes and advance the parent cursor by that length. |
| `remaining(): int` | Return `length() - tell()`. |
| `eof(): bool` | Return `true` at the end of the input. |

Insufficient input throws `UnderflowException` without moving the cursor. At the end, `readBytes()` and `readBytes(0)`
return an empty string. Reading the entire backing string can share storage. A partial read copies the selected bytes.

`slice()` shares the input string without copying bytes. Each view starts at position 0 and reports its own length.
Nested views keep independent bounds for reads and seeks. Negative lengths throw `ValueError` and short input throws
`UnderflowException`. Both errors leave the parent cursor unchanged. A small view keeps the entire input alive.
To keep only the selected bytes long term, call `toString()` on the view and release the view.

```php
$r = std::readBuffer("\x02\xac\x02Z");
$body = $r->slice($r->readInt(Bin::UVarInt));
$id = $body->readInt(Bin::UVarInt); // 300
$tail = $r->readBytes();            // 'Z'
```

## Std\WriteBuffer

| Method | Behavior |
|---|---|
| `writeByte(int $value): void` | Write one integer from 0 to 255. |
| `writeInt(int $value, Bin $format): void` | Encode an integer. |
| `writeBigInt(BigInt $value, Bin $format): void` | Write a BigInt as UInt64, Int128 or UInt128. |
| `writeFloat(float $value, Bin $format): void` | Encode a floating-point number. |
| `writeBytes(string $data): void` | Write all bytes, including embedded zeros. |
| `fill(int $value, int $length): void` | Repeat a byte at the cursor with `memset`, avoiding a temporary string. |
| `capacity(): int` | Return the total reserved capacity in bytes. |
| `reserve(int $size): void` | Reserve at least this capacity without changing the length or position. |
| `clear(): void` | Reset length and position to 0 and keep the current capacity, including any automatic growth. |
| `truncate(int $length): void` | Keep the first `$length` bytes and the current capacity. Move the cursor back to the new end if it was beyond it. |

`truncate(0)` is equivalent to `clear()`. A negative length or one exceeding the current length throws `ValueError`
without changing the contents or position. Save `$pos = $w->length()` before appending a record and call
`$w->truncate($pos)` to undo a failed append. Truncation cannot restore overwritten bytes.

When both buffers are statically typed locals, the compiler can fuse `$w->writeBytes($r->readBytes($n))` into
a direct transfer without an intermediate string. The length can be omitted, an integer literal or a simple integer local.
The read cursor still advances if a successful read is followed by a failed write. Length expressions with side effects
retain the original call sequence.

Call `clear()` between packets to reuse a `Std\WriteBuffer`. A writer with exclusive storage reuses the same allocation.
If a snapshot, reader or clone still shares the storage, `clear()` uses copy-on-write to allocate empty storage
of the same capacity. It skips copying the discarded bytes and leaves the existing data intact for other users.

```php
$w = std::writeBuffer(4096);
$w->writeBytes('first');
$packet = $w->toString();
$w->clear();              // length() and tell() are 0, capacity() is still 4096
$w->writeBytes('second'); // $packet still holds 'first'
```

Invalid seek parameters, negative lengths and out-of-range integers throw `ValueError` and preserve the position and contents.

## `Bin`

`Bin` is a global compile-time enum alongside `std` and `Type`. In global code, write `$r->readInt(Bin::UInt32BE)`.
Inside a namespace, import `use Bin;` or write `$r->readInt(\Bin::UInt32BE)`.
For PHP and IDEs, `src/polyfills.php` defines a pure enum with 75 cases.
AOT requires a literal enum case, erases the format argument and registers no `Bin` enum with Zend.
User code cannot use `Bin` as a runtime type or pass a format through a variable.

Unsuffixed fixed-width formats use native byte order. `BE` means big-endian and `LE` means little-endian.
Specify the byte order explicitly when exchanging data between machines.

| Bytes | Signed integers | Unsigned integers | Floating point |
|---|---|---|---|
| 1 | `Int8` | `UInt8` | — |
| 2 | `Int16`, `Int16BE`, `Int16LE` | `UInt16`, `UInt16BE`, `UInt16LE` | `Float16`, `Float16BE`, `Float16LE`, `BFloat16`, `BFloat16BE`, `BFloat16LE` |
| 3 | `Int24`, `Int24BE`, `Int24LE` | `UInt24`, `UInt24BE`, `UInt24LE` | — |
| 4 | `Int32`, `Int32BE`, `Int32LE` | `UInt32`, `UInt32BE`, `UInt32LE` | `Float32`, `Float32BE`, `Float32LE` |
| 6 | `Int48`, `Int48BE`, `Int48LE` | `UInt48`, `UInt48BE`, `UInt48LE` | — |
| 8 | `Int64`, `Int64BE`, `Int64LE` | `UInt64`, `UInt64BE`, `UInt64LE` | `Float64`, `Float64BE`, `Float64LE` |
| 16 | `Int128`, `Int128BE`, `Int128LE` | `UInt128`, `UInt128BE`, `UInt128LE` | — |

24-bit and 48-bit integers consume exactly 3 and 6 bytes without padding. Signed reads sign-extend the two’s complement field.
`Int24` ranges from −8,388,608 to 8,388,607 and `UInt24` from 0 to 16,777,215.
`Int48` ranges from −140,737,488,355,328 to 140,737,488,355,327 and `UInt48` from 0 to 281,474,976,710,655.
Out-of-range writes throw `ValueError` and short reads throw `UnderflowException`. Both preserve the cursor and contents.

### Big integers

`readBigInt()` always returns a `BigInt`. Pass a `BigInt` to `writeBigInt()`. For values beyond the PHP `int` range, pass a decimal string to `std::bigInt()` to avoid losing precision through a floating-point literal.

| Format (optional BE or LE suffix) | Bytes | Range |
|---|---|---|
| `UInt64` | 8 | 0 to 2⁶⁴ − 1 |
| `Int128` | 16 | −2¹²⁷ to 2¹²⁷ − 1, two’s complement |
| `UInt128` | 16 | 0 to 2¹²⁸ − 1 |

Both UInt64 reads consume eight bytes. For eight `ff` bytes, `readInt(Bin::UInt64BE)` preserves the bit pattern and returns `-1`. `readBigInt(Bin::UInt64BE)` returns the positive value `18446744073709551615`.
`writeInt(-1, Bin::UInt64BE)` still writes eight `ff` bytes. BigInt writes enforce the range and reject negative values for unsigned formats.
Only the BigInt methods accept 128-bit formats. Incompatible formats fail at compile time. Out-of-range writes throw `ValueError`. Short reads throw `UnderflowException`. Both leave the cursor and contents unchanged.

```php
$w = std::writeBuffer();
$w->writeBigInt(std::bigInt("18446744073709551615"), Bin::UInt64BE);
$w->writeBigInt(std::bigInt("-2"), Bin::Int128LE);
$r = std::readBuffer($w->toString());
echo $r->readBigInt(Bin::UInt64BE)->toString(), "/", $r->readBigInt(Bin::Int128LE)->toString();
// 18446744073709551615/-2
```

### Floating point

`Float32` rounds to single precision on write and returns a double-precision PHP `float` on read.

`Float16` uses IEEE 754 binary16 (5 exponent bits and 10 fraction bits). `BFloat16` has 8 exponent bits and 7 fraction bits, trading precision for range.
Use `writeFloat()` and `readFloat()`. Writes round directly from PHP double precision to nearest, ties to even. Overflow produces signed infinity.
Reads return PHP `float`. Both formats support subnormals, signed zero, infinity and NaN. NaN payloads are not preserved.

### Unsigned packed BCD

Use `readInt()` and `writeInt()`. Each byte holds two decimal digits, tens in the high nibble and units in the low nibble. The number denotes bits, so `BCD24` stores six digits in three bytes.
Writes pad on the left with zeros. Unsuffixed formats use native byte order. `LE` reverses the bytes while preserving digit order within each byte.
For example, 1234 is `12 34` in `BCD16BE` and `34 12` in `BCD16LE`. Integer reads drop leading zeros.

| Bytes | Decimal digits | Formats |
|---|---|---|
| 1 | 2 | `BCD8` |
| 2 | 4 | `BCD16`, `BCD16BE`, `BCD16LE` |
| 3 | 6 | `BCD24`, `BCD24BE`, `BCD24LE` |
| 4 | 8 | `BCD32`, `BCD32BE`, `BCD32LE` |
| 5 | 10 | `BCD40`, `BCD40BE`, `BCD40LE` |
| 6 | 12 | `BCD48`, `BCD48BE`, `BCD48LE` |
| 7 | 14 | `BCD56`, `BCD56BE`, `BCD56LE` |
| 8 | 16 | `BCD64`, `BCD64BE`, `BCD64LE` |

Negative values, integers exceeding the field capacity and nibbles A–F throw `ValueError`. Short reads throw `UnderflowException`. Both errors preserve cursor and contents. Use `readByte()` to separate flag bits from digits in device registers.

```php
$w = std::writeBuffer();
$w->writeInt(20261228183549, Bin::BCD56BE);
$w->writeFloat(1.5, Bin::Float16BE);
$w->writeFloat(1.5, Bin::BFloat16BE);
$w->writeInt(300, Bin::VLQ);
echo bin2hex($w->toString()); // 202612281835493e003fc0822c
```

### Variable-length integers

Variable-length formats work with `readInt()` and `writeInt()`, use 1 to 10 bytes and take no byte-order suffix.

| Format | Encoding | Example |
|---|---|---|
| `Bin::UVarInt` | Unsigned LEB128, preserving all 64 bits like `UInt64` | 300 encodes as `ac 02` |
| `Bin::VarInt` | ZigZag mapping followed by unsigned LEB128 | -123 encodes as `f5 01` |
| `Bin::VLQ` | Unsigned, most significant seven-bit group first, preserving all 64 bits like `UInt64` | 300 encodes as `82 2c` |

The high bit of each VLQ byte signals continuation. Writes use the shortest encoding. Reads accept up to 10 bytes. Enforce any smaller protocol-specific limit separately.

Incomplete input throws `UnderflowException`. Encodings exceeding 64 bits throw `ValueError`. Neither advances the cursor.
Numeric methods require a statically known buffer type and a literal `Bin` case. Write a value of the matching numeric type.
The compiler selects C++ templates for fixed widths and direct codec calls for variable-length integers. No runtime format lookup is needed.
Format variables, dynamic calls, unknown formats and mismatched integer and floating-point formats trigger compile-time errors.

## Migrating from buffer

To keep short names, add `use Std\ReadBuffer;` and `use Std\WriteBuffer;` at the top of your file.
Use fully qualified names in reflection and class name strings. The `std::readBuffer()` and `std::writeBuffer()` calls are unchanged.

Update PHPX and rebuild. The old `std::buffer()` factory, global `buffer` class, indexing, `read()`, `write()`, `append()` and `resize()` have been removed.

- To replace `$buf[$i]`, use `$r->seek($i)` and then `chr($r->readByte())` for a one-byte string. Use `readByte()` directly for an integer.
- To edit a string, create a writer, call `writeBytes($str)`, then use `seek($i)` and `writeByte(ord('A'))` to overwrite a byte.
  ASCII character `'A'` has value 65. For multibyte strings, `ord()` reads only the first byte.
- To append, use `seek(0, SEEK_END)`. To copy a range, position the reader and call `$w->writeBytes($r->readBytes($n))`.
- Create a reader with `std::readBuffer($w->toString())` to read the current snapshot from the beginning.
