# 游戏开发

选择接入方式时，先看谁控制主循环。自己编写游戏循环时，可以从 TypePHP 调用 SDL2。已有 Godot 项目可以让引擎继续处理每一帧，按需调用 TypePHP 动态库。

| 示例 | TypePHP 负责 | 原生库或引擎负责 |
| --- | --- | --- |
| [SDL2 示例](https://github.com/swoole/typephp/tree/master/examples/tetris-sdl) | 处理输入、更新棋盘、计分和控制下落速度 | SDL2 读取窗口事件、计时和绘制 |
| [Godot 海洋场景](https://github.com/swoole/typephp/tree/master/examples/ocean-godot) | 计算岛屿、航标数据和天气变化 | Godot 管理输入、相机、网格和渲染 |

下面的构建命令均在 TypePHP 编译器仓库根目录执行。请先安装仓库的 Composer 依赖，并配置好目标平台的 PHP 和 PHPX。

## 在 TypePHP 中驱动 SDL2

在 Linux 上安装 SDL2 开发包。检查 `examples/tetris-sdl/project.yml` 中的头文件路径和 `-lSDL2` 链接参数，在有图形界面的环境运行。

```bash
php bin/tpc.php examples/tetris-sdl/project.yml --job 1
./tetris
```

`php-src/tetris.stub.php` 声明以下接口。`cpp-src/tetris.cc` 实现对应的 `php_*` 函数，负责将 SDL2 的数据转换为 TypePHP 可以读取的值。

```php
<?php
function tetris_poll_event(mixed $game): array {}
function tetris_render(mixed $game, int $hWnd): void {}
function SDL_GetTicks(): int {}
```

`main.php` 中的 `run()` 每轮读取一次事件。没有事件时返回空数组。键盘事件的前三项分别是事件类型、键码和扫描码。下面的片段可以替换循环中的输入处理部分，一次取完当前排队的事件。它沿用示例的 `SDL_QUIT` 和 `SDL_KEYDOWN` 常量。

```php
while (($event = tetris_poll_event($this->game)) !== []) {
    $type = $event[0] ?? 0;
    if ($type == SDL_QUIT) {
        break 2;
    }
    if ($type == SDL_KEYDOWN) {
        $this->handleKeyPress((int) ($event[1] ?? 0));
    }
}
```

`break 2` 同时退出事件循环和外层游戏循环。按 [SDL_PollEvent](https://wiki.libsdl.org/SDL2/SDL_PollEvent) 的要求，在初始化视频子系统的线程上轮询事件。

处理输入后，示例读取 `SDL_GetTicks()`，根据经过的毫秒数决定是否下落，再调用 `updateBoard()` 和 `tetris_render()`。可以修改下落间隔来验证逻辑。让移动速度取决于经过的时间，可以减少不同渲染帧率对游戏节奏的影响。

## 从 Godot 调用 TypePHP

海洋场景使用两个动态库。先看一次获取岛屿数据的调用经过哪些文件。

1. `scripts/ocean_world.gd` 请求指定半径内的岛屿。
2. `gdextension-src/typephp_ocean_bridge.cpp` 将 `get_islands` 注册为 Godot 方法，加载 TypePHP 动态库，按半径筛选结果并返回字典数组。
3. `cpp-src/typephp_ocean_api.cc` 导出 [C ABI](c-abi.md) 函数，如 `typephp_ocean_island_count()`。实际的数量和坐标由 `php-src/ocean.php` 计算。

### 构建与加载

仓库中的 `typephp_ocean_bridge.gdextension` 配置面向 Windows x64，最低兼容版本为 Godot 4.4。使用相匹配的 Godot 和 `godot-cpp`。在已配置 MSVC 的 PowerShell 中构建 [TypePHP 动态库](library.md)，将产物放入场景目录。

```powershell
php bin/tpc.php examples/ocean-godot/typephp.yml --job 1
if ($LASTEXITCODE -ne 0) { throw "TypePHP build failed" }
New-Item -ItemType Directory -Force -Path examples/ocean-godot/bin | Out-Null
Copy-Item -LiteralPath typephp_ocean.dll -Destination examples/ocean-godot/bin/
```

再用 CMake 构建 `gdextension-src`。示例的 `CMakeLists.txt` 需要 `unofficial-godot-cpp`，可按[项目说明](https://github.com/swoole/typephp/tree/master/examples/ocean-godot#build-godot-gdextension)配置 vcpkg 工具链。检查 `bin/` 中是否同时存在 `typephp_ocean_godot_bridge.dll` 和 `typephp_ocean.dll`。Godot 加载前者，前者从同一目录加载后者。

### 确认数据来源

用 Godot 打开 `examples/ocean-godot/project.godot`。如果没有加载桥接库，场景仍会使用备用岛屿数据。在 `scripts/ocean_world.gd` 中找到以下调用，在回退判断之前加一行日志。

```gdscript
var islands: Array = _bridge_array("get_islands", [1180.0])
print("TypePHP islands: ", islands.size())
```

当前示例定义了 18 个岛屿，全部位于该半径内。预期输出为 `TypePHP islands: 18`。如果返回 `0`，先检查 `TypePhpOceanBridge` 类是否已注册，再检查两个 DLL 和依赖库的路径及架构。

把相同思路用于自己的游戏时，可在加载场景时一次读取静态地图数据，只在天气或关卡变化时重新请求相应数据，避免每帧重复构造数组。
