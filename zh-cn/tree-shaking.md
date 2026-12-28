# 文件级可达性裁剪

如果应用只用到框架的一部分，可以用 `--tree-shaking` 跳过用不到的 PHP 文件。编译器仍会扫描候选源码，但只为保留的文件生成 C++，从而减少编译工作量，也可能缩小可执行文件。

**默认关闭。** 仅支持普通的 `bin` 可执行程序，且只使用 `embed` SAPI。扩展、动态库、CLI/FPM、多 SAPI、Nano 和 WebAssembly 构建不支持这个选项。

## 先查看裁剪结果

以[模拟 GUI 计数器](https://github.com/swoole/typephp/tree/master/benchmark/gui-tree-shaking)为例。应用使用窗口、按钮和标签，框架还提供图表、浏览器和媒体播放器。项目的 `project.yml` 保留完整的源码目录，并开启报告。

```yaml
name: gui_demo
build-mode: bin
sources:
  - ./app
  - ./framework
tree-shaking:
  report: true
```

在 `benchmark/gui-tree-shaking` 目录运行以下命令。请将 `./tpc` 换成你的编译器路径。如果已配置好 TypePHP 源码仓库的开发环境，也可以用 `php ../../bin/tpc.php` 代替 `./tpc`。`--dry` 会生成 C++ 和报告，跳过原生编译和链接。

```bash
./tpc project.yml --tree-shaking --dry --build-dir ./build --job 1
```

在这个示例中，编译器从全局 `main()` 出发，保留了 22 个 PHP 文件中的 8 个。一次实测的摘要如下，耗时会因环境而异。

```text
Tree shaking: 22 PHP files, 1 roots, 8 retained, 14 pruned (27.33 ms)
```

打开 `build/.typephp-tree-shaking/gui_demo/reports/reachability.json`，先看 `fallback`。空字符串表示本次分析没有回退。`pruned` 列出跳过的文件。要追查某个文件为什么被保留，在 `retained` 中找到它，沿 `from` 逐级查看引用来源，`symbol` 和 `line` 标明触发引用的符号和行号。`roots` 列出分析起点。

例如，`main.php` 创建了 `Button`，而 `Button` 继承了 `Widget`，因此 `Widget.php` 会被保留。`WebView` 也继承了 `Widget`，但没有文件引用它，编译器就能跳过 `WebView.php` 及其独有依赖 `BrowserEngine.php`。

确认结果后，去掉 `--dry` 生成可执行文件。要恢复全量构建，只需去掉 `--tree-shaking`。下面两条命令分别保存两份产物，便于用相同输入验证运行结果。

```bash
./tpc project.yml --tree-shaking --job 1 -o gui_pruned
./tpc project.yml --job 1 -o gui_full
```

示例项目附带 `verify.php`。在 Linux 或 macOS 上执行以下命令，可用七组输入分别比对两个可执行文件与原生 PHP 的输出。

```bash
php verify.php ./gui_full ./gui_pruned
```

## 只裁剪框架目录

在上例的 [project.yml](project-yml.md) 中，用以下内容替换原有的 `tree-shaking` 段。这样会保留 `app` 下的全部源码，只对 `framework` 做裁剪。假设还要为某个插件保留图表组件，`keep` 会同时保留 `Chart.php` 和它引用的 `ChartAxis.php`。

```yaml
tree-shaking:
  scope: [./framework]
  keep: [./framework/Chart.php]
  report: true
```

| 配置项 | 默认值 | 用法 |
|---|---|---|
| `scope` | 全部普通 PHP 源文件 | 列出允许裁剪的文件或目录。范围外的文件及其依赖都会保留。`scope: []` 表示不裁剪任何文件。 |
| `keep` | `[]` | 列出必须保留的文件或目录。编译器会继续追踪这些文件的依赖。 |
| `report` | `false` | 将分析结果写入 `<build-dir>/.typephp-tree-shaking/<target>/reports/reachability.json`。 |

只有命令行传入 `--tree-shaking` 才应用这些规则。不要添加 `enabled` 或 `level` 字段。相对路径以项目文件所在目录为准，请使用实际存在的路径，不支持通配符。编译器先应用 `sources` 和 `ignore`。每个 `keep` 条目都必须匹配至少一个剩余的 PHP 源文件，否则会报错。

## 为什么没有裁掉预期的文件

- **文件中仍有引用。** 编译器分析整个文件，包括未调用的方法、类型声明和默认值。如果 `Window.php` 的某个方法引用了 `WebView`，只要保留 `Window.php` 就会带入 `WebView.php`。把可选功能拆到单独的文件，并避免在公共入口直接引用所有组件，有助于减少依赖。
- **编译器保守地保留了文件。** 与类名或函数名匹配的字符串可能被当成回调。`.stub.php` 和某些原生声明也会作为分析起点。
- **分析回退到了全量构建。** 查看摘要或报告的 `fallback` 字段。常见原因包括可达文件中的动态类名、无法解析的回调、运行时加载脚本、异步或线程操作。当前版本遇到原生源文件、`objects`、`link-libs` 或只由 [embedded-files](embedded-files.md) 嵌入的 PHP 脚本也会回退。`keep` 只能增加保留项，不能取消安全回退。

首次在实际项目中使用时，请对照全量构建测试插件、反射和事件回调。如果编译器报告 `Tree shaking missed`，请先移除该开关重新构建，并根据诊断中的符号和文件检查依赖。
