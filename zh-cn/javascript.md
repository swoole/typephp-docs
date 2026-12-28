# JavaScript 与 TypeScript

选择接入方式时，先看代码要在哪个环境中运行。

| 场景 | 接入方式 |
| --- | --- |
| 现有 Node.js 或 TypeScript 项目调用 TypePHP | 用 Node-API 编写 `.node` 扩展，连接 TypePHP 动态库 |
| TypePHP 应用执行一段 JavaScript | 在 C++ 中嵌入脚本引擎，例如 Duktape |
| 在浏览器中运行 TypePHP | 使用 [WebAssembly](wasm.md) 浏览器构建 |

## 从 Node.js 调用 TypePHP

先按 [C ABI 互操作指南](c-abi.md) 构建 `libtpdemo.so`。下面在 64 位 Linux 上使用 Node.js 20 或更高版本、匹配的 Node.js 开发头文件和 C++ 编译器。在 `tpdemo.h` 和 `libtpdemo.so` 所在目录创建 `addon.cpp`。

扩展导出一个同步函数 `add`。在转换参数前先检查两个值都是有符号 32 位整数。两数之和始终可以用 JavaScript 的 `Number` 精确表示。

```cpp
#include <node_api.h>
#include <cmath>
#include "tpdemo.h"

static bool read_int(napi_env env, napi_value input, int32_t &out)
{
    double x;
    if (napi_get_value_double(env, input, &x) != napi_ok ||
        !std::isfinite(x) || std::trunc(x) != x ||
        x < INT32_MIN || x > INT32_MAX) {
        return false;
    }
    out = static_cast<int32_t>(x);
    return true;
}

static napi_value add(napi_env env, napi_callback_info info)
{
    napi_value args[3], result;
    size_t count = 3;
    int32_t a, b;
    if (napi_get_cb_info(env, info, &count, args, nullptr, nullptr) != napi_ok ||
        count != 2 || !read_int(env, args[0], a) || !read_int(env, args[1], b)) {
        napi_throw_type_error(env, nullptr, "Expected two signed 32-bit integers");
        return nullptr;
    }
    if (napi_create_int64(env, demo_add(a, b), &result) != napi_ok) {
        napi_throw_error(env, nullptr, "Cannot create result");
        return nullptr;
    }
    return result;
}

static void cleanup(void *) { demo_shutdown(); }

NAPI_MODULE_INIT()
{
    napi_value fn;
    if (napi_create_function(env, "add", NAPI_AUTO_LENGTH, add, nullptr, &fn) != napi_ok ||
        demo_init() != 0) {
        napi_throw_error(env, nullptr, "Cannot initialize addon");
        return nullptr;
    }
    if (napi_add_env_cleanup_hook(env, cleanup, nullptr) != napi_ok) {
        demo_shutdown();
        napi_throw_error(env, nullptr, "Cannot register cleanup hook");
        return nullptr;
    }
    return fn;
}
```

把 `NODE_INCLUDE` 设为包含 `node_api.h` 的目录。编译后，Node.js 可以直接加载 `tpdemo.node`。

```bash
NODE_INCLUDE=/usr/include/node
c++ -std=c++17 -fPIC -shared addon.cpp -I"$NODE_INCLUDE" -L. -ltpdemo -o tpdemo.node
export LD_LIBRARY_PATH="$PWD${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

创建 `index.cjs`，然后运行 `node index.cjs`。

```javascript
const add = require('./tpdemo.node');
console.log(add(10, 20)); // 30
```

扩展加载时初始化一次 TypePHP，在 Node.js 环境退出时通过清理钩子关闭。本例只在主线程加载一次，不能直接在多个 Worker 之间共享同一份运行时。耗时调用会阻塞事件循环。更大范围的 64 位整数需要用 `napi_create_bigint_int64` 返回 `BigInt`。详见 [Node-API](https://nodejs.org/api/n-api.html)。

### 在 TypeScript 中使用

在已安装 Node.js 类型声明的 CommonJS 项目中，为 `require()` 的返回值指定函数类型。输入范围仍由扩展在运行时检查。

```typescript
const add: (a: number, b: number) => number = require('./tpdemo.node');
const result: number = add(10, 20);
```

## 在 TypePHP 中执行 JavaScript

如果只需要执行一段计算逻辑，可以嵌入 [Duktape](https://duktape.org/guide.html)。它提供独立的 JavaScript 运行环境，不能直接使用 Node.js 的 `require()` 或浏览器 DOM。请在另一个已安装 TypePHP 的项目中准备 Duktape 2.x 的 `duktape.h` 和 `libduktape`。

在 `api.stub.php` 中声明仅接受脚本文本、返回数值的函数。

```php
<?php
function js_eval_number(string $source): float {}
```

在 `bridge.cpp` 中使用 [Duktape 的受保护求值接口](https://duktape.org/api.html#duk_peval_lstring)。脚本失败或返回其他类型时，释放引擎后向 PHP 报错。

```cpp
#include <phpx.h>
#include <duktape.h>

php::Float php_js_eval_number(php::Str source)
{
    duk_context *ctx = duk_create_heap_default();
    if (!ctx) {
        php::throwError("Cannot create JavaScript heap");
        return 0;
    }
    if (duk_peval_lstring(ctx, source.data(), source.length()) != 0 ||
        !duk_is_number(ctx, -1)) {
        duk_destroy_heap(ctx);
        php::throwError("Expected a successful numeric JavaScript expression");
        return 0;
    }
    double result = duk_get_number(ctx, -1);
    duk_destroy_heap(ctx);
    return result;
}
```

在 `main.php` 中传入可信脚本。本例每次调用都会创建和销毁引擎，适合演示独立表达式。不要直接执行用户提交的脚本。

```php
<?php
function main(): void
{
    echo js_eval_number('Math.max(10, 20) + 10'), "\n"; // 30
}
```

在 `project.yml` 中链接 Duktape。若库位于非标准目录，用 `include-paths` 和 `link-paths` 补充搜索路径。

```yaml
name: call_js
mode: bin
output: call_js
sources: [main.php, api.stub.php, bridge.cpp]
link-libs: [duktape]
```

```bash
php vendor/bin/tpc.php project.yml --job 1
./call_js
```

## 在浏览器中运行 TypePHP

浏览器不能加载 `.node` 或 `.so` 文件。使用 `--wasm=browser` 构建 WASI 组件，由 Jco 转为 ES 模块，再在支持 JSPI 的浏览器中通过 Worker 运行。环境准备与启动方式见 [WebAssembly](wasm.md)。
