# TCP Server Development

This TCP echo server uses `Swoole\Server` and listens on `127.0.0.1:9502`. A client can send multiple payloads on the same connection. The server echoes every byte it receives, including null bytes and line breaks.

The repository’s [simple.php](https://github.com/swoole/typephp/blob/master/examples/swoole/simple.php) shows how to register a `receive` callback. It adds a greeting and a newline to the response. This example sends `$data` unchanged so the client can compare the bytes. For HTTP routing and response status codes, see [Web Application Development](web-development.md).

## Write the server

Prepare a [TypePHP build environment](install.md) on Linux. Enable Swoole for both compilation and execution. This example was tested with TypePHP 0.12.0, PHP 8.5.13 NTS and Swoole 6.2.6. Check the compiler’s PHP configuration with `php --ri swoole`. If the executable uses a different `php.ini`, enable Swoole there too.

Save the following code as `echo.php`.

```php
<?php
use Swoole\Server;

function main(): void
{
    $server = new Server('127.0.0.1', 9502, SWOOLE_BASE, SWOOLE_SOCK_TCP);
    $server->set(['worker_num' => 1]);

    $server->on('receive', function (Server $server, int $fd, int $reactorId, string $data) {
        if (!$server->send($fd, $data)) {
            $server->close($fd);
        }
    });
    $server->start();
}
```

`SWOOLE_SOCK_TCP` selects TCP. This example uses `SWOOLE_BASE` mode with one worker. `start()` starts the service and waits for connections. Swoole invokes the `receive` callback whenever data arrives.

| Argument | Meaning |
| --- | --- |
| `$server` | The current Swoole server instance |
| `$fd` | The connection identifier used to send the reply to the same client |
| `$reactorId` | The reactor identifier for this event, unused in this example |
| `$data` | The bytes received in this callback |

If [`send()`](https://wiki.swoole.com/#/server/methods?id=send) fails, the example closes the connection. After a successful send it keeps the connection open for more data.

## Build and start the server

Install the Composer dependencies in the TypePHP compiler repository root and set `TYPEPHP_ROOT` to its absolute path. Run these commands in the directory containing `echo.php`.

```bash
php "$TYPEPHP_ROOT/bin/tpc.php" echo.php -o tcp_echo --job 1
./tcp_echo
```

If your project uses [Composer](composer.md), you can replace the first command with `php vendor/bin/tpc.php echo.php -o tcp_echo --job 1`. Keep the server running and test it in another terminal.

## Verify the echo

TCP provides an ordered byte stream. One write can arrive in several reads, and multiple writes can arrive in one callback. An echo service can forward each chunk directly. If a protocol needs message boundaries, define a length field or delimiter and assemble messages accordingly.

This PHP CLI client tests text, binary data and a 64 KiB payload on one connection. For each payload it writes all the bytes, reads until it has the expected length and compares the exact contents. Save it as `client.php`.

```php
<?php
$socket = stream_socket_client('tcp://127.0.0.1:9502', $errno, $error, 3);
if (!$socket) {
    throw new RuntimeException($error, $errno);
}
stream_set_timeout($socket, 3);

foreach (["hello\n", "A\0B\xff", str_repeat('01234567', 8192)] as $data) {
    $size = strlen($data);
    for ($sent = 0; $sent < $size; $sent += $n) {
        $n = fwrite($socket, substr($data, $sent));
        if (!$n) {
            throw new RuntimeException('Write failed');
        }
    }
    $reply = '';
    while (strlen($reply) < $size) {
        $chunk = fread($socket, $size - strlen($reply));
        if ($chunk === false || $chunk === '') {
            throw new RuntimeException('Timeout or unexpected EOF');
        }
        $reply .= $chunk;
    }
    if ($reply !== $data) {
        throw new RuntimeException('Echo mismatch');
    }
    echo "OK $size bytes\n";
}
fclose($socket);
```

```bash
php client.php
```

```text
OK 6 bytes
OK 4 bytes
OK 65536 bytes
```

Run the client again to verify that the server accepts a new connection. Press `Ctrl+C` in the server terminal when finished.
