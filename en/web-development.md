# Web Application Development

| Use case | Request path | Example |
| --- | --- | --- |
| Traditional web application | Nginx or Caddy sends FastCGI requests to a standalone PHP-FPM executable | Browse products, add items to a cart, apply discounts and place a simulated order |
| Long-running coroutine service | Swoole handles HTTP directly and runs application code in a request coroutine | `GET /hello` waits in a coroutine and returns text |

These examples were tested on Linux x86-64 using TypePHP 0.12.0. Prepare your [build environment](install.md), install Composer dependencies at the root of the [TypePHP compiler repository](https://github.com/swoole/typephp) and run `export TYPEPHP_ROOT="$PWD"` there.

## Traditional web applications with standalone PHP-FPM

The [mini shop](https://github.com/swoole/typephp/tree/master/examples/shop-fpm) uses `php-builder` to bundle PHP-FPM, PHPX, the required extensions, application logic and page scripts into one `shop_fpm` executable. The target machine needs no separate PHP-FPM installation. Nginx or Caddy handles HTTP, SQLite stores products and orders, and the session holds the cart.

![TypePHP storefront with product categories, search, sorting and promotions](../images/shop-fpm-home.png)

### 1. Explore the project

| Files | Purpose | Build method |
| --- | --- | --- |
| `src/catalog.php`, `src/pricing.php` | Product catalog and cart pricing | AOT compilation |
| `../promo-ext/src/promo.php` | Membership rates, spend thresholds, coupons and free shipping | Compiled together with the shop |
| `public/` | Storefront, cart, checkout, orders and JSON endpoints | [Embedded files](embedded-files.md) |
| `lib/` | Sessions, SQLite and rendering | Embedded files |
| `conf/` | FPM pool and web server configuration | Supplied at deployment |

For example, FPM runs the embedded `public/catalog.php` script, which calls the compiled `shop_catalog()` function directly. This endpoint returns just the first product’s SKU and price, making it a simple way to verify the request path.

```php
<?php
header('Content-Type: application/json; charset=utf-8');
$product = shop_catalog()[0];
echo json_encode([
    'sku' => $product['sku'],
    'price' => $product['price'],
], JSON_THROW_ON_ERROR), "\n";
```

### 2. Build the standalone FPM executable

In `examples/shop-fpm/project.fpm.yml`, `mode` is `bin` and `sapi` is `fpm`. FPM selects the script using `SCRIPT_FILENAME` for each request. No CLI `entry` or `main()` function is needed. The project configuration is shown below.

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

Prepare PHP 8.5 NTS, C and C++ compilers, Make, CMake, pkg-config and the SQLite development package. On the first build, [PHP Builder](php-builder.md) downloads and compiles PHP source. Subsequent builds can reuse a compatible runtime cache. Embedded PHP scripts are compiled to opcodes. Match the PHP patch version used by the opcode compiler to the target runtime. This example uses PHP 8.5.13 for both the build tools and FPM. Rebuild after changing application code or embedded files.

```bash
cd "$TYPEPHP_ROOT/examples/shop-fpm"
php "$TYPEPHP_ROOT/bin/tpc.php" project.fpm.yml -o shop_fpm --job 1
./shop_fpm -n -v
ldd ./shop_fpm
```

If you see `Build PHP version changed while compiling`, first check that the CLI and Embed development library use the same patch version. The `php-version: 8.5` setting selects a release branch, so a fresh download can select a newer patch. For a compiler source checkout, the following commands prepare the matching stable PHP release in a separate cache and rebuild with that cache. Run them in `examples/shop-fpm` and retain your `PHP_HOME` and `PHPX_HOME` settings.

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

### 3. Start PHP-FPM

Copy the executable and configuration into a separate deployment directory. Leave out `public/`, `lib/` and `src/`. Provide the system libraries listed by `ldd` and writable directories for the database, sessions and logs.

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

Run this as a regular user. The `-n` flag skips the system `php.ini` and `-p` sets a prefix for the log and PID files. The sample [FPM configuration](https://www.php.net/manual/en/install.fpm.configuration.php) starts two pools with two workers each.

| Pool | FastCGI address | Access log |
| --- | --- | --- |
| `shop_a` | `127.0.0.1:9910` | `shop-a.log` |
| `shop_b` | `127.0.0.1:9911` | `shop-b.log` |

Both pools use the same `SHOP_DB` and `session.save_path`, so the cart follows the user across backends. This example demonstrates round-robin routing on one machine. For a multi-host deployment, keep the embedded paths consistent and use shared session storage and a database accessible from all nodes.

## Load balancing with a web front end

Both Nginx and Caddy can send FastCGI requests directly to the pools. Choose one or run them in separate terminals to compare both routes. Run the following commands in `release/`.

**Preserve the build-time script path.** FPM matches embedded files by absolute path. Use the original absolute path of `public/` for `SCRIPT_FILENAME` even on a machine without PHP scripts. Log directories and listening ports can change between deployments. A disk check such as `try_files $uri =404` can reject an embedded entry point before it reaches FPM.

### Option 1. Nginx

The project’s `conf/nginx.conf` defines two equally weighted backends in an [upstream group](https://nginx.org/en/docs/http/ngx_http_upstream_module.html). Nginx uses round robin by default. This excerpt shows the routing settings. The full template supplies the [FastCGI parameters](https://nginx.org/en/docs/http/ngx_http_fastcgi_module.html) for request methods, query strings and form data.

```nginx
upstream php_fpm {
    server 127.0.0.1:9910;
    server 127.0.0.1:9911;
}
```

In the page location, `fastcgi_pass php_fpm;` forwards requests to the group. The directive `fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;` selects the entry script. Start Nginx with the complete configuration generated earlier.

```bash
nginx -p "$PWD/" -c "$PWD/nginx.conf" -t
nginx -p "$PWD/" -c "$PWD/nginx.conf"
```

### Option 2. Caddy

The project’s `conf/Caddyfile` uses [`reverse_proxy`](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) with the FastCGI transport. This block distributes requests across the two pools. The complete configuration also rewrites `/` to `/index.php` and allows only the demo pages.

```caddyfile
reverse_proxy 127.0.0.1:9910 127.0.0.1:9911 {
    lb_policy round_robin
    transport fastcgi {
        split .php
    }
}
```

On the build machine, the parent of `release/` is the shop project directory. For deployment elsewhere, set `SHOP_ROOT` explicitly to the build-time absolute path.

```bash
export SHOP_ROOT="$(dirname "$PWD")/public"
caddy validate --config Caddyfile
caddy run --config Caddyfile
```

### Verify both backends

In another terminal, enter `release/`. Select port `8081` for Nginx or `8082` for Caddy. Send four requests and check each pool’s access log. Ports `9910` and `9911` speak FastCGI and do not accept HTTP.

```bash
PORT=8081
for i in 1 2 3 4; do
    curl -fsS "http://127.0.0.1:$PORT/catalog.php"
done
tail -n 2 shop-a.log shop-b.log
```

With no other traffic, each pool should receive two requests. Every response should contain the same JSON.

```json
{"sku":"BK-1001","price":129}
```

### Verify the cart and orders

Open `http://127.0.0.1:8081/` or `http://127.0.0.1:8082/` and add one copy each of the TypePHP handbook, mechanical keyboard and video course. Select `gold` and `OFF10`. The subtotal is ¥627.00. The membership and coupon discounts are ¥62.70 each, the spending discount is ¥80.00 and shipping is free. The total is ¥421.60.

![Cart showing the membership, spending and coupon discounts and final total](../images/shop-fpm-cart.png)

Use the sample details on the page to place a simulated order. The cart clears, and SQLite retains the order after an FPM restart. This is a local demo. Use fictitious payment details only.

## Long-running HTTP services with Swoole coroutines

The [repository HTTP example](https://github.com/swoole/typephp/blob/master/examples/swoole/http.php) handles requests directly with `Swoole\Http\Server`. This version enables request coroutines, checks the route and uses `Coroutine::getCid()` to verify that the handler is running in a coroutine. Create `http.php` in a new directory.

Enable Swoole in the PHP environments used for compilation and execution. This example uses Swoole 6.2.6. Check the CLI with `php --ri swoole`. If the compiled service uses a different `php.ini`, enable Swoole there as well.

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

### Build and start the service

These commands use the compiler checkout. If your project uses [Composer](composer.md), you can replace `php "$TYPEPHP_ROOT/bin/tpc.php"` with `php vendor/bin/tpc.php`.

`main()` starts the service and the `request` callback handles each request. [`Coroutine::sleep()`](https://wiki.swoole.com/#/coroutine/system?id=sleep) simulates an I/O wait. The current coroutine yields, allowing the worker to handle other requests.

```bash
php "$TYPEPHP_ROOT/bin/tpc.php" http.php -o hello_http --job 1
./hello_http
```

### Check the responses

Run these commands in another terminal.

```bash
curl -i http://127.0.0.1:9501/hello
curl -i http://127.0.0.1:9501/missing
```

| Request | HTTP status | Response body |
| --- | --- | --- |
| `/hello` | `200` | `Hello from TypePHP` |
| `/missing` | `404` | `Not found` |

If `/hello` returns `500 No coroutine`, check `enable_coroutine` and the Swoole configuration. A long-running worker handles multiple requests. Keep user identity and request parameters in local variables scoped to the current request. Restart the service after recompiling to load the new code.

All services above run in the foreground. Press `Ctrl+C` in each service terminal when finished. For raw TCP streams, see [TCP Server Development](tcp-server.md).
