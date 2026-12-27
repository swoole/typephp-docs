# TCP 通信服务器开发

本例使用 `Swoole\Server` 编写 TCP Echo 服务器，监听 `127.0.0.1:9502`。同一条连接可以连续发送多段数据。服务器原样回传收到的每个字节，包括零字节和换行符。

[仓库中的 simple.php](https://github.com/swoole/typephp/blob/master/examples/swoole/simple.php) 演示如何注册 `receive` 回调。它会给回复添加问候语和换行符。这里直接发送收到的 `$data`，方便客户端按字节校验。需要处理 HTTP 路由和响应状态码时，参见 [Web 应用开发](web-development.md)。

## 编写服务器

在 Linux 上准备 [TypePHP 编译环境](install.md)。编译和运行时都要启用 Swoole 扩展。本例使用 TypePHP 0.12.0、PHP 8.5.13 NTS 和 Swoole 6.2.6。用 `php --ri swoole` 检查编译器所用 PHP 的配置。如果可执行文件使用另一份 `php.ini`，也要在那里启用 Swoole。

将以下内容保存为 `echo.php`。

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

`SWOOLE_SOCK_TCP` 选用 TCP。示例使用 `SWOOLE_BASE` 模式和一个工作进程。`start()` 启动服务并等待连接。每次收到数据时，Swoole 调用 `receive` 回调。

| 参数 | 含义 |
| --- | --- |
| `$server` | 当前 Swoole 服务器对象 |
| `$fd` | 当前连接的标识，用于向同一个客户端发送数据 |
| `$reactorId` | 处理该事件的 Reactor 标识，本例无需使用 |
| `$data` | 这次收到的字节串 |

[`send()`](https://wiki.swoole.com/#/server/methods?id=send) 返回失败时，示例关闭该连接。发送成功后保留连接，等待下一段数据。

## 编译并启动

在 TypePHP 编译器仓库根目录安装 Composer 依赖，并将 `TYPEPHP_ROOT` 设为仓库的绝对路径。在 `echo.php` 所在目录执行以下命令。

```bash
php "$TYPEPHP_ROOT/bin/tpc.php" echo.php -o tcp_echo --job 1
./tcp_echo
```

如果项目已通过 [Composer](composer.md) 安装 TypePHP，可以将第一条命令改为 `php vendor/bin/tpc.php echo.php -o tcp_echo --job 1`。保持服务器运行，在另一个终端测试。

## 验证回显

TCP 提供有序的字节流。一次写入可能分多次收到，多次写入也可能合并到一次回调中。回显服务可以直接转发每一段数据。如果协议需要区分消息，可以约定长度字段或分隔符，再按协议组装消息。

下面的 PHP CLI 客户端在同一连接上依次测试文本、二进制数据和 64 KiB 数据。每次都循环写完所有字节，再读满预期长度并严格比较。保存为 `client.php`。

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

再次运行客户端可以验证服务器接受新连接。测试结束后，在服务器终端按 `Ctrl+C` 停止服务。
