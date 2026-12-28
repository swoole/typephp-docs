# JavaScript and TypeScript

Choose the integration based on where the code will run.

| Scenario | Integration |
| --- | --- |
| Call TypePHP from a Node.js or TypeScript project | Write a Node-API addon that links a TypePHP shared library |
| Evaluate JavaScript inside a TypePHP application | Embed a script engine such as Duktape in C++ |
| Run TypePHP in the browser | Use the [WebAssembly](wasm.md) browser build |

## Calling TypePHP from Node.js

Build `libtpdemo.so` using the [C ABI guide](c-abi.md). This example uses 64-bit Linux, Node.js 20 or later, matching Node.js headers and a C++ compiler. Create `addon.cpp` in the directory containing `tpdemo.h` and `libtpdemo.so`.

The addon exports a synchronous `add` function. It validates both arguments as signed 32-bit integers before conversion. Their sum is always exactly representable as a JavaScript `Number`.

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

Set `NODE_INCLUDE` to the directory containing `node_api.h`. Once built, Node.js can load `tpdemo.node` directly.

```bash
NODE_INCLUDE=/usr/include/node
c++ -std=c++17 -fPIC -shared addon.cpp -I"$NODE_INCLUDE" -L. -ltpdemo -o tpdemo.node
export LD_LIBRARY_PATH="$PWD${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

Create `index.cjs`, then run `node index.cjs`.

```javascript
const add = require('./tpdemo.node');
console.log(add(10, 20)); // 30
```

The addon initializes TypePHP once when loaded and shuts it down with an environment cleanup hook. Load this example once on the main thread. It does not support sharing one runtime across multiple Workers. Long calls block the event loop. For the full signed 64-bit range, use `napi_create_bigint_int64` to return a `BigInt`. See [Node-API](https://nodejs.org/api/n-api.html).

### Using the addon from TypeScript

In a CommonJS project with Node.js type declarations, type the function returned by `require()`. The addon still checks the input range at runtime.

```typescript
const add: (a: number, b: number) => number = require('./tpdemo.node');
const result: number = add(10, 20);
```

## Running JavaScript inside TypePHP

For a small calculation, embed [Duktape](https://duktape.org/guide.html). Its standalone JavaScript environment does not supply Node.js `require()` or a browser DOM. In a separate TypePHP project, install the Duktape 2.x development header `duktape.h` and `libduktape`.

Declare a function in `api.stub.php` that receives script text and returns a number.

```php
<?php
function js_eval_number(string $source): float {}
```

Use [Duktape's protected evaluation API](https://duktape.org/api.html#duk_peval_lstring) in `bridge.cpp`. If evaluation fails or the result has the wrong type, release the engine before reporting an error to PHP.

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

Pass trusted code in `main.php`. The example creates and destroys the engine on each call to illustrate isolated expressions. Do not evaluate scripts supplied by users.

```php
<?php
function main(): void
{
    echo js_eval_number('Math.max(10, 20) + 10'), "\n"; // 30
}
```

Link Duktape in `project.yml`. If it is installed outside the default search paths, set `include-paths` and `link-paths`.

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

## Running TypePHP in a browser

Browsers cannot load `.node` or `.so` files. Use `--wasm=browser` to build a WASI component. Jco converts it to ES modules that run through a Worker in a browser with JSPI support. See [WebAssembly](wasm.md) for setup and launch instructions.
