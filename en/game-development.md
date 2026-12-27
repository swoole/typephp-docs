# Game Development

Start with the main loop. If you write the loop yourself, call SDL2 from TypePHP. In an existing Godot project, let the engine drive each frame and call a TypePHP shared library when needed.

| Example | TypePHP responsibilities | Library or engine responsibilities |
| --- | --- | --- |
| [SDL2 example](https://github.com/swoole/typephp/tree/master/examples/tetris-sdl) | Handle input, update the board, track the score and control the drop interval | SDL2 reads window events, tracks time and draws the board |
| [Godot ocean scene](https://github.com/swoole/typephp/tree/master/examples/ocean-godot) | Compute island data, navigation markers and weather transitions | Godot manages input, the camera, meshes and rendering |

Run the build commands below from the TypePHP compiler repository root. Install the repository’s Composer dependencies and configure PHP and PHPX for the target platform first.

## Drive SDL2 from TypePHP

On Linux, install the SDL2 development package. Check the include path and the `-lSDL2` linker flag in `examples/tetris-sdl/project.yml`. Run the example in a graphical session.

```bash
php bin/tpc.php examples/tetris-sdl/project.yml --job 1
./tetris
```

`php-src/tetris.stub.php` declares the following interfaces. The corresponding `php_*` functions in `cpp-src/tetris.cc` convert SDL2 data into values TypePHP can read.

```php
<?php
function tetris_poll_event(mixed $game): array {}
function tetris_render(mixed $game, int $hWnd): void {}
function SDL_GetTicks(): int {}
```

The loop in `main.php` reads one event per iteration of `run()`. An empty array indicates that the queue is empty. A keyboard event contains the event type, key code and scan code in that order. The following alternative input block drains the current queue each frame. It uses the example’s `SDL_QUIT` and `SDL_KEYDOWN` constants.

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

`break 2` exits both the event loop and the surrounding game loop. Poll events on the thread that initialized the video subsystem, as required by [SDL_PollEvent](https://wiki.libsdl.org/SDL2/SDL_PollEvent).

After handling input, the example reads `SDL_GetTicks()` and checks the elapsed milliseconds to decide whether to move the piece down. It then calls `updateBoard()` and `tetris_render()`. Change the drop interval to test the logic. Basing movement on elapsed time helps keep the pace consistent across different rendering frame rates.

## Call TypePHP from Godot

The ocean scene uses two shared libraries. Follow a request for island data through the project.

1. `scripts/ocean_world.gd` requests islands within a given radius.
2. `gdextension-src/typephp_ocean_bridge.cpp` registers `get_islands` as a Godot method, loads the TypePHP library, filters the results by radius and returns an array of dictionaries.
3. `cpp-src/typephp_ocean_api.cc` exports [C ABI](c-abi.md) functions such as `typephp_ocean_island_count()`. The functions in `php-src/ocean.php` compute the count and coordinates.

### Build and load the libraries

The repository’s `typephp_ocean_bridge.gdextension` targets Windows x64 and sets Godot 4.4 as its minimum compatible version. Use matching builds of Godot and `godot-cpp`. In a PowerShell session configured for MSVC, build the [TypePHP shared library](library.md) and place it in the scene directory.

```powershell
php bin/tpc.php examples/ocean-godot/typephp.yml --job 1
if ($LASTEXITCODE -ne 0) { throw "TypePHP build failed" }
New-Item -ItemType Directory -Force -Path examples/ocean-godot/bin | Out-Null
Copy-Item -LiteralPath typephp_ocean.dll -Destination examples/ocean-godot/bin/
```

Next, build `gdextension-src` with CMake. Its `CMakeLists.txt` requires `unofficial-godot-cpp`. Follow the [project instructions](https://github.com/swoole/typephp/tree/master/examples/ocean-godot#build-godot-gdextension) to configure the vcpkg toolchain. Check that `bin/` contains both `typephp_ocean_godot_bridge.dll` and `typephp_ocean.dll`. Godot loads the former, which loads the latter from the same directory.

### Verify the data source

Open `examples/ocean-godot/project.godot` in Godot. The scene can display fallback islands even when the bridge is missing. Locate this call in `scripts/ocean_world.gd` and insert the log statement before the fallback check.

```gdscript
var islands: Array = _bridge_array("get_islands", [1180.0])
print("TypePHP islands: ", islands.size())
```

The example defines 18 islands, all within this radius. Expect `TypePHP islands: 18`. If the count is `0`, first check that Godot registered `TypePhpOceanBridge`, then check the paths and architectures of both DLLs and their dependencies.

In your own game, fetch static map data once when loading a scene. Request updates when the weather or level changes to avoid rebuilding arrays every frame.
