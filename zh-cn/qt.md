# Qt 桌面软件开发

[任务看板](https://github.com/swoole/typephp/tree/master/examples/qt-taskboard)用 Qt 6 Widgets 显示任务列表和编辑对话框。在搜索框中输入关键词，Qt 负责收集输入，TypePHP 负责筛选任务并更新统计。保存任务时，TypePHP 通过 PDO 将数据写入 SQLite。

## 运行任务看板

在 TypePHP 编译器仓库根目录安装 Composer 依赖，准备好相互匹配的 PHP 和 PHPX，按本机配置设置 `PHP_HOME` 和 `PHPX_HOME`。应用使用的 PHP 运行时需要启用 `pdo_sqlite`。

| 平台 | 项目文件 | 需要检查的配置 |
| --- | --- | --- |
| Linux | `project.yml` | 安装 Qt 6 Widgets 开发包，检查头文件路径和 `Qt6Widgets`、`Qt6Gui`、`Qt6Core` 链接参数 |
| macOS | `project.macos.yml` | 调整 Qt 框架路径，打包时参考 `package-macos-app.sh` |
| Windows | `project.windows.yml` | 使用与编译器和架构匹配的 Qt MSVC 套件，替换 Qt 路径，部署所需的 DLL 和平台插件 |

在 Linux 桌面上从仓库根目录运行以下命令。`TYPEPHP_TASKBOARD_DATA` 指定示例数据库的位置。

```bash
php bin/tpc.php examples/qt-taskboard/project.yml --job 1
export TYPEPHP_TASKBOARD_DATA="$PWD/taskboard-demo.sqlite"
./typephp_taskboard
```

添加一条任务，搜索它，修改状态，然后关闭窗口再启动。任务和状态应当保留。如果保存失败，检查 SQLite 驱动和数据库目录的写权限。

## 从 Qt 信号到 TypePHP

`php-src/taskboard.stub.php` 声明 TypePHP 可以调用的函数。下面是处理事件所需的部分接口。

```php
<?php
function qt_board_process_events(mixed $window): void {}
function qt_board_poll_event(mixed $window): array {}
function qt_board_set_view(mixed $window, array $rows, array $metrics, string $selectedId): void {}
```

`cpp-src/taskboard.cc` 将搜索框的 `textChanged` 信号连接到一个 C++ lambda。每次文本变化时，它把搜索事件放入队列。

```cpp
QObject::connect(search_, &QLineEdit::textChanged, window_, [this](const QString &text) {
    enqueue("search", {}, text);
});
```

`app/TaskBoardApplication.php` 在 `run()` 中处理 Qt 事件，再逐个取出业务事件。下面省略了错误提示和截图逻辑。

```php
while (qt_board_is_open($this->window)) {
    qt_board_process_events($this->window);
    while (true) {
        $event = qt_board_poll_event($this->window);
        if ($event === []) {
            break;
        }
        $this->handle($event);
    }
}
qt_board_destroy($this->window);
```

收到 `search` 事件后，`handle()` 从 `$event['value']` 读取关键词并清空选中项。`refresh()` 筛选任务，将可见行、统计数据和选中项 ID 一起交给 `qt_board_set_view()`。要增加按优先级筛选的功能，可以在 Qt 端发送筛选条件，在 TypePHP 端决定哪些任务可见。

## 接入自己的项目

- 使用 [Composer](composer.md) 安装 TypePHP 时，运行 `php vendor/bin/tpc.php project.yml --job 1`。在 [project.yml](project-yml.md) 的 `sources` 中加入入口、业务代码、声明和 C++ 实现。
- 每个 Widgets 应用创建一个 [QApplication](https://doc.qt.io/qt-6/qapplication.html)。示例通过 `qt_board_create()` 创建窗口，由 TypePHP 驱动事件处理。已有 Qt 主循环的程序可以保留原入口，通过 [C ABI](c-abi.md) 调用 TypePHP 动态库。
- 在 [GUI 主线程](https://doc.qt.io/qt-6/threads-qobject.html)上操作控件。耗时计算完成后，把结果送回主线程更新界面。窗口销毁后停止投递事件，避免回调访问失效的句柄。
