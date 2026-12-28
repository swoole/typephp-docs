# Web 应用开发

| 场景 | 请求路径 | 本页示例 |
| --- | --- | --- |
| 传统 Web 应用 | Nginx 或 Caddy 通过 FastCGI 调用独立的 PHP-FPM 程序 | 浏览商品、加入购物车、计算优惠和提交模拟订单 |
| 常驻协程服务 | Swoole 直接接收 HTTP 请求，在请求协程中执行业务代码 | `GET /hello` 在协程中等待后返回文本 |

以下示例在 Linux x86-64 上使用 TypePHP 0.12.0 验证。先按[安装说明](install.md)准备构建环境，在 [TypePHP 编译器仓库](https://github.com/swoole/typephp)根目录安装 Composer 依赖，并在该目录执行 `export TYPEPHP_ROOT="$PWD"`。

## 传统 Web 应用与独立 PHP-FPM

[迷你商城](https://github.com/swoole/typephp/tree/master/examples/shop-fpm)用 `php-builder` 将 PHP-FPM、PHPX、所需扩展、业务逻辑和页面脚本打包成一个 `shop_fpm` 可执行文件。运行机器无需另装 PHP-FPM。Nginx 或 Caddy 负责接收 HTTP 请求，SQLite 保存商品和订单，会话保存购物车。

![TypePHP 商城首页，含商品分类、搜索、排序和优惠规则](../images/shop-fpm-home.png)

### 1. 了解项目结构

| 文件 | 用途 | 构建方式 |
| --- | --- | --- |
| `src/catalog.php`、`src/pricing.php` | 商品目录、购物车报价 | AOT 编译 |
| `../promo-ext/src/promo.php` | 会员折扣、满减、优惠券和免运费规则 | 与商城一起 AOT 编译 |
| `public/` | 首页、购物车、结算、订单和 JSON 接口 | [内嵌文件](embedded-files.md) |
| `lib/` | 会话、SQLite 和页面渲染 | 内嵌文件 |
| `conf/` | FPM 进程池和 Web 服务器配置 | 部署时提供 |

以 `public/catalog.php` 为例，FPM 执行内嵌入口脚本，脚本直接调用已编译的 `shop_catalog()`。这个接口只返回第一件商品的编号和价格，适合先验证请求链路。

```php
<?php
header('Content-Type: application/json; charset=utf-8');
$product = shop_catalog()[0];
echo json_encode([
    'sku' => $product['sku'],
    'price' => $product['price'],
], JSON_THROW_ON_ERROR), "\n";
```

### 2. 构建独立的 FPM 程序

`examples/shop-fpm/project.fpm.yml` 将 `mode` 设为 `bin`，将 `sapi` 设为 `fpm`。FPM 根据每次请求的 `SCRIPT_FILENAME` 选择脚本，无需配置 CLI 的 `entry` 或定义 `main()`。下面是项目配置。

```yaml
name: shop-fpm
mode: bin
php-version: 8.5
sapi: fpm
php-builder:
  extensions: [session, pdo, pdo_sqlite]
  zts: off
sources:
  - src
  - ../promo-ext/src
embedded-files:
  - lib
  - public
build-dir: build/fpm
```

准备 PHP 8.5 NTS、C/C++ 工具链、Make、CMake、pkg-config 和 SQLite 开发包。首次构建时，[PHP Builder](php-builder.md) 会下载并编译 PHP 源码。之后可以复用兼容的运行时缓存。内嵌 PHP 脚本会生成 opcode，生成工具使用的 PHP 版本须与目标运行时的补丁版本一致。本例的编译端和 FPM 均使用 PHP 8.5.13。修改业务代码或内嵌文件后都要重新构建。

```bash
cd "$TYPEPHP_ROOT/examples/shop-fpm"
php "$TYPEPHP_ROOT/bin/tpc.php" project.fpm.yml -o shop_fpm --job 1
./shop_fpm -n -v
ldd ./shop_fpm
```

如果出现 `Build PHP version changed while compiling`，先确认 PHP CLI 和 Embed 开发库的完整版本一致。`php-version: 8.5` 选择的是发行分支，首次下载时可能得到更新的补丁版本。下面的命令适用于编译器源码仓库，在独立缓存中准备与 CLI 匹配的官方稳定版源码，再用同一个缓存重新构建。请在 `examples/shop-fpm` 目录运行，保留原有 `PHP_HOME` 和 `PHPX_HOME` 设置。

```bash
BUILD_HOME="$PWD/build/php-$(php -r 'echo PHP_VERSION;')"
mkdir -p "$BUILD_HOME"
HOME="$BUILD_HOME" php -r '
require getenv("TYPEPHP_ROOT") . "/vendor/autoload.php";
use TypePhp\Build\OfficialPhpSource;
$source = new OfficialPhpSource(OfficialPhpSource::defaultCacheDirectory(), "print_r");
echo $source->prepare(PHP_VERSION), PHP_EOL;
'
HOME="$BUILD_HOME" php "$TYPEPHP_ROOT/bin/tpc.php" project.fpm.yml -o shop_fpm --job 1
```

### 3. 启动 PHP-FPM

将可执行文件和配置放在单独的发布目录中。这里不复制 `public/`、`lib/` 或 `src/`。发布时要提供 `ldd` 列出的系统共享库，以及用于数据库、会话和日志的可写目录。

```bash
mkdir -p release/tmp release/session
cp shop_fpm conf/php-fpm.conf conf/Caddyfile release/
sed -e "s|__RUN_DIR__|$PWD/release|g" \
    -e "s|__NGINX_PORT__|8081|g" \
    -e "s|__DOCROOT__|$PWD/public|g" \
    conf/nginx.conf > release/nginx.conf
cd release
export SHOP_DB="$PWD/shop.db"
./shop_fpm -n -p "$PWD" -y "$PWD/php-fpm.conf" -t
./shop_fpm -n -p "$PWD" -y "$PWD/php-fpm.conf" -d "session.save_path=$PWD/session" -F -O
```

请用普通用户运行。`-n` 跳过系统的 `php.ini`，`-p` 为日志和 PID 文件设置前缀。示例的 [FPM 配置](https://www.php.net/manual/en/install.fpm.configuration.php)启动两个进程池，每个池有两个工作进程。

| 进程池 | FastCGI 地址 | 访问日志 |
| --- | --- | --- |
| `shop_a` | `127.0.0.1:9910` | `shop-a.log` |
| `shop_b` | `127.0.0.1:9911` | `shop-b.log` |

两个池使用同一个 `SHOP_DB` 和 `session.save_path`，所以切换后端时购物车仍然可用。本例在一台机器上演示轮询。扩展到多台机器时，需统一内嵌脚本路径，使用各节点都能访问的会话服务和数据库。

## 配置 Web 前端负载均衡

Nginx 和 Caddy 都可以直接转发 FastCGI 请求。选择其中一个即可，也可以分别在两个终端启动，比较两条路径。以下命令都在 `release/` 中执行。

**保留构建时的脚本路径。** FPM 按绝对路径匹配内嵌文件。即使机器上没有 PHP 脚本，前端也要把构建时的 `public/` 绝对路径用于 `SCRIPT_FILENAME`。迁移时可以调整日志目录和端口。不要先用 `try_files $uri =404` 检查磁盘文件，否则内嵌入口可能在到达 FPM 之前就返回 404。

### 使用 Nginx

项目的 `conf/nginx.conf` 使用 [upstream](https://nginx.org/en/docs/http/ngx_http_upstream_module.html) 定义两个等权重的后端，默认轮询。下面摘录关键配置。完整模板还设置了请求方法、查询参数和表单所需的 [FastCGI 参数](https://nginx.org/en/docs/http/ngx_http_fastcgi_module.html)。

```nginx
upstream php_fpm {
    server 127.0.0.1:9910;
    server 127.0.0.1:9911;
}
```

在匹配页面的 `location` 中，`fastcgi_pass php_fpm;` 将请求交给上游组，`fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;` 指定入口脚本。使用前面生成的完整配置启动。

```bash
nginx -p "$PWD/" -c "$PWD/nginx.conf" -t
nginx -p "$PWD/" -c "$PWD/nginx.conf"
```

### 使用 Caddy

项目的 `conf/Caddyfile` 使用 [`reverse_proxy`](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) 和 FastCGI 传输。下面的配置将请求轮流发送给两个进程池。完整配置还会将 `/` 改写为 `/index.php`，只放行示例中的页面。

```caddyfile
reverse_proxy 127.0.0.1:9910 127.0.0.1:9911 {
    lb_policy round_robin
    transport fastcgi {
        split .php
    }
}
```

在构建机器上，`release/` 的上级目录就是商城项目目录。如果把产物复制到了其他机器，直接将 `SHOP_ROOT` 设为构建时的绝对路径。

```bash
export SHOP_ROOT="$(dirname "$PWD")/public"
caddy validate --config Caddyfile
caddy run --config Caddyfile
```

### 验证两个后端

在另一个终端进入 `release/`，选择 Nginx 的 `8081` 或 Caddy 的 `8082`。连续请求四次，查看两个池各自的访问日志。`9910` 和 `9911` 是 FastCGI 端口，不能直接用 HTTP 请求。

```bash
PORT=8081
for i in 1 2 3 4; do
    curl -fsS "http://127.0.0.1:$PORT/catalog.php"
done
tail -n 2 shop-a.log shop-b.log
```

在没有其他流量时，每个池应收到两次请求。每次响应内容相同。

```json
{"sku":"BK-1001","price":129}
```

### 验证购物车和订单

在浏览器中打开 `http://127.0.0.1:8081/` 或 `http://127.0.0.1:8082/`，将实战手册、机械键盘和视频课程各加入购物车一次。选择 `gold` 和 `OFF10`，商品小计为 ¥627.00，会员折扣和优惠券各减 ¥62.70，满减 ¥80.00，免运费，应付 ¥421.60。

![购物车中的会员折扣、满减、优惠券和应付金额](../images/shop-fpm-cart.png)

使用页面上的虚构资料提交模拟订单。购物车会清空，重启 FPM 后仍能从 SQLite 读取订单。此示例用于本机演示，请勿填写真实支付信息。

## Swoole 常驻协程 Web 服务

[仓库中的 HTTP 示例](https://github.com/swoole/typephp/blob/master/examples/swoole/http.php)用 `Swoole\Http\Server` 直接处理请求。本例启用请求协程，增加路由判断，并通过 `Coroutine::getCid()` 检查回调是否在协程中运行。请在新目录中创建 `http.php`。

编译和运行时使用的 PHP 环境都要启用 Swoole。本例使用 Swoole 6.2.6。先运行 `php --ri swoole` 确认 CLI 已加载扩展。如果编译出的服务使用另一份 `php.ini`，请在对应配置中也启用 Swoole。

```php
<?php
use Swoole\Coroutine;
use Swoole\Http\Server;

function main(): void
{
    $http = new Server('127.0.0.1', 9501, SWOOLE_BASE);
    $http->set(['worker_num' => 1, 'enable_coroutine' => true]);

    $http->on('request', function ($request, $response) {
        $response->header('Content-Type', 'text/plain; charset=utf-8');
        if ($request->server['request_uri'] !== '/hello') {
            $response->status(404);
            $response->end("Not found\n");
            return;
        }
        if (Coroutine::getCid() < 0) {
            $response->status(500);
            $response->end("No coroutine\n");
            return;
        }

        Coroutine::sleep(0.05);
        $response->end("Hello from TypePHP\n");
    });
    $http->start();
}
```

### 编译并启动

以下命令使用仓库中的编译器。如果项目已通过 [Composer](composer.md) 安装 TypePHP，也可将 `php "$TYPEPHP_ROOT/bin/tpc.php"` 换成 `php vendor/bin/tpc.php`。

`main()` 启动服务，`request` 回调处理每次请求。这里用 [`Coroutine::sleep()`](https://wiki.swoole.com/#/coroutine/system?id=sleep) 模拟等待 I/O。等待时当前协程让出执行权，工作进程可以处理其他请求。

```bash
php "$TYPEPHP_ROOT/bin/tpc.php" http.php -o hello_http --job 1
./hello_http
```

### 验证响应

在另一个终端执行以下命令。

```bash
curl -i http://127.0.0.1:9501/hello
curl -i http://127.0.0.1:9501/missing
```

| 请求 | HTTP 状态码 | 响应正文 |
| --- | --- | --- |
| `/hello` | `200` | `Hello from TypePHP` |
| `/missing` | `404` | `Not found` |

如果 `/hello` 返回 `500 No coroutine`，检查 `enable_coroutine` 和 Swoole 扩展配置。常驻进程会处理多次请求，请将用户身份、请求参数等数据保存在当前请求的局部变量中。重新编译后需要重启服务才能使用新代码。

以上服务都在前台运行，测试结束后在各自的终端按 `Ctrl+C` 停止。要直接处理 TCP 字节流，参见 [TCP 通信服务器开发](tcp-server.md)。
