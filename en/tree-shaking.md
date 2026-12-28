# File-level tree shaking

If an application uses only part of a framework, pass `--tree-shaking` to skip unused PHP files. The compiler still scans candidate sources, but generates C++ only for retained files. This can reduce build time and executable size.

**Off by default.** This option supports regular `bin` executables with the `embed` SAPI alone. It is unavailable for extensions, shared libraries, CLI/FPM or multiple SAPIs, Nano, and WebAssembly targets.

## Preview the result

The [GUI counter example](https://github.com/swoole/typephp/tree/master/benchmark/gui-tree-shaking) uses a window, buttons, and a label. The framework also provides charts, a web view, and a media player. Its `project.yml` includes both source directories in full and requests a report.

```yaml
name: gui_demo
build-mode: bin
sources:
  - ./app
  - ./framework
tree-shaking:
  report: true
```

Run the following command from `benchmark/gui-tree-shaking`. Replace `./tpc` with the path to your compiler. If you have set up the TypePHP development environment in the source repository, you can use `php ../../bin/tpc.php` in place of `./tpc`. The `--dry` option generates C++ and the report, skipping native compilation and linking.

```bash
./tpc project.yml --tree-shaking --dry --build-dir ./build --job 1
```

Starting at the global `main()` function, the compiler retained 8 of the 22 PHP files in this example. This summary comes from one run. Analysis time varies by environment.

```text
Tree shaking: 22 PHP files, 1 roots, 8 retained, 14 pruned (27.33 ms)
```

Open `build/.typephp-tree-shaking/gui_demo/reports/reachability.json` and check `fallback` first. An empty string means the analysis completed without a fallback. The `pruned` list names the skipped files. To find out why a file was retained, look it up in `retained` and follow each `from` entry back to a root. The `symbol` and `line` fields identify the reference. The `roots` map lists the starting points.

For example, `main.php` creates a `Button`, which extends `Widget`. The compiler therefore keeps `Widget.php`. Although `WebView` also extends `Widget`, nothing references it, so the compiler can skip both `WebView.php` and its private dependency, `BrowserEngine.php`.

Remove `--dry` to build the executable. Omit `--tree-shaking` to return to a full build. These commands save separate executables so you can compare their behavior with the same inputs.

```bash
./tpc project.yml --tree-shaking --job 1 -o gui_pruned
./tpc project.yml --job 1 -o gui_full
```

The example includes `verify.php`. On Linux or macOS, run it with both executables to compare their output against PHP for seven sets of inputs.

```bash
php verify.php ./gui_full ./gui_pruned
```

## Limit pruning to the framework

Replace the `tree-shaking` section in the example [project.yml](project-yml.md) with the following rules to keep every file in `app` and prune only files in `framework`. If a plugin needs the chart component, the `keep` entry retains both `Chart.php` and its dependency `ChartAxis.php`.

```yaml
tree-shaking:
  scope: [./framework]
  keep: [./framework/Chart.php]
  report: true
```

| Setting | Default | Behavior |
|---|---|---|
| `scope` | All ordinary PHP sources | Lists files or directories eligible for pruning. Files outside this scope and their dependencies are retained. Use `scope: []` to keep everything. |
| `keep` | `[]` | Lists files or directories to retain along with their transitive dependencies. |
| `report` | `false` | Writes the analysis to `<build-dir>/.typephp-tree-shaking/<target>/reports/reachability.json`. |

The compiler applies these rules only when you pass `--tree-shaking` on the command line. Omit `enabled` and `level`, which are unsupported. Relative paths start at the project file's directory. Use existing paths without wildcards. The compiler applies `sources` and `ignore` first. Each `keep` entry must match at least one remaining PHP source or the build fails.

## Why a file was retained

- **A reference remains in the file.** Analysis covers the whole file, including unused methods, type declarations, and default values. If any method in `Window.php` references `WebView`, keeping `Window.php` also retains `WebView.php`. Move optional features into separate files and avoid referencing every component from a shared entry point.
- **The compiler kept a possible dependency.** Strings matching class or function names may refer to callbacks. The compiler also treats `.stub.php` files and certain native declarations as roots.
- **The compiler fell back to a full build.** Check the summary or the `fallback` field in the report. Common causes include dynamic class names, unresolved callbacks, runtime script loading, async operations, and threads in reachable files. The current implementation also falls back for native source files, `objects`, `link-libs`, and PHP scripts included only through [embedded-files](embedded-files.md). Adding `keep` entries cannot override a fallback.

When adopting tree shaking, test plugins, reflection, and event handlers against the full build. If the compiler reports `Tree shaking missed`, rebuild without the flag and check the symbol and files named in the diagnostic.
