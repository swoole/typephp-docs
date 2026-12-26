# Strings and mutable buffers

A TypePHP `string` is an immutable sequence of bytes. You can read its bytes or replace the whole value. To edit binary data, create a buffer with `std::buffer()` and call `toString()` when you need a string again.

```php
<?php

function main(): void
{
    $str = 'hello world';
    $buf = std::buffer($str);
    $buf[5] = '_';
    $buf->write(6, 'TypePHP');

    echo $str, "\n";             // hello world
    echo $buf->toString(), "\n"; // hello_TypePHP
}
```

To migrate code that writes `$str[$i] = $byte`, write to `$buf[$i]` as shown above. For concatenation you can keep using `.=`. Update PHPX and rebuild the program together.

## Create a buffer

```php
$body = std::buffer();            // Length starts at 0
$body->reserve(4096);             // Capacity grows, length stays at 0
$body->append('hello');
$body->append("!\0");
echo $body->length();             // 7
echo $body->read(1, 3);           // ell
```

`std::buffer(string $str = ''): buffer` returns an instance of the global class `\buffer`. You can use `buffer` as a parameter, return or property type inside namespaces. Buffers can go into PHP arrays, pass through the Zend VM and be stored in `mixed`. The factory requires the Zend runtime and is unavailable for Nano and WASI.

## Write bytes

```php
$buf = std::buffer('abcdef');
$buf->write(1, 'XYZ', 2);   // aXYdef
$buf->write(4, '123');      // aXYd123
$buf->write(8, '!');        // aXYd123\0!
```

`write()` overwrites bytes in place. The optional third argument limits how many bytes to take from the start of the input. Pass `null` or omit it to write the entire input. A length of zero leaves the buffer unchanged. A negative offset, a negative length or a length larger than the input throws `ValueError` without changing the buffer. Writing beyond the end fills the gap with zero bytes.

Each indexed assignment requires a one-byte string. A multibyte character can span several positions. Negative indices count from the end, so `$buf[-1]` reads the last byte. You cannot take a reference to a byte or call `unset()` on it. Use `append()` to add bytes.

## Assemble a packet

```php
function packet(int $command, string $body): string
{
    $buf = std::buffer();
    $buf->reserve(6 + strlen($body));
    $buf->resize(4);  // Reserve four bytes for the length
    $buf->append(pack('n', $command));
    $buf->append($body);
    $buf->write(0, pack('N', $buf->length() - 4));
    return $buf->toString();
}
```

## Aliases and snapshots

```php
$buf = std::buffer('abc');
$alias = $buf;
$copy = clone $buf;
$snapshot = $buf->toString();
$alias[0] = 'X';

echo $buf->toString();   // Xbc
echo $copy->toString();  // abc
echo $snapshot;          // abc
```

Assignment and argument passing share one buffer object. Use `clone` for independent edits. Construction from a string, cloning and `toString()` share the underlying `zend_string` until a write separates the storage. Earlier snapshots and hashes used in array keys remain valid.

You can replace a string through `string &$s`. Writing, incrementing, unsetting or taking a reference to `$s[$i]` is forbidden, including compound assignments. A known string triggers a compile-time diagnostic. Writing through a dynamic value that holds a string throws `Error` at runtime.

## Methods

| Method | Behavior |
| --- | --- |
| `length(): int` | Return the number of bytes in use. |
| `capacity(): int` | Return the total reserved capacity in bytes. |
| `reserve(int $size): void` | Reserve at least this capacity without changing length or content. |
| `resize(int $size): void` | Truncate or grow to this length, filling new bytes with zeros. |
| `clear(): void` | Empty the buffer and keep capacity when storage is unshared. |
| `append(string $data): void` | Append all input bytes. |
| `write(int $offset, string $data, ?int $length = null): void` | Overwrite bytes at a non-negative offset. |
| `read(int $offset, int $length): string` | Read the entire range. Negative or out-of-bounds ranges throw `ValueError`. |
| `toString(): string` | Return an immutable snapshot. Casting to `string` also works. |
