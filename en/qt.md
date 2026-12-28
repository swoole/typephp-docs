# Qt Desktop Application Development

The [task board](https://github.com/swoole/typephp/tree/master/examples/qt-taskboard) uses Qt 6 Widgets to display a task list and an editor. When you type in the search box, Qt collects the input and TypePHP filters tasks and updates the counts. When you save a task, TypePHP writes it to SQLite through PDO.

## Run the task board

Install the Composer dependencies in the TypePHP compiler repository, prepare matching PHP and PHPX builds and set `PHP_HOME` and `PHPX_HOME` for your installation. Enable `pdo_sqlite` in the application’s PHP runtime.

| Platform | Project file | What to check |
| --- | --- | --- |
| Linux | `project.yml` | Install the Qt 6 Widgets development package. Check the include paths and linker flags for `Qt6Widgets`, `Qt6Gui` and `Qt6Core` |
| macOS | `project.macos.yml` | Adjust the Qt framework paths. See `package-macos-app.sh` for packaging |
| Windows | `project.windows.yml` | Match the Qt MSVC kit to the compiler and architecture, replace the Qt paths and deploy the required DLLs and platform plugins |

On a Linux desktop, run these commands from the repository root. `TYPEPHP_TASKBOARD_DATA` selects the database file for the demo.

```bash
php bin/tpc.php examples/qt-taskboard/project.yml --job 1
export TYPEPHP_TASKBOARD_DATA="$PWD/taskboard-demo.sqlite"
./typephp_taskboard
```

Add a task, search for it and change its status. Close the window and launch the application again. The task and status should persist. If saving fails, check the SQLite driver and write access to the database directory.

## From a Qt signal to TypePHP

`php-src/taskboard.stub.php` declares the functions available to TypePHP. These are some of the declarations involved in event handling.

```php
<?php
function qt_board_process_events(mixed $window): void {}
function qt_board_poll_event(mixed $window): array {}
function qt_board_set_view(mixed $window, array $rows, array $metrics, string $selectedId): void {}
```

In `cpp-src/taskboard.cc`, a C++ lambda handles the search field’s `textChanged` signal. Each change adds a search event to the queue.

```cpp
QObject::connect(search_, &QLineEdit::textChanged, window_, [this](const QString &text) {
    enqueue("search", {}, text);
});
```

In `app/TaskBoardApplication.php`, `run()` processes Qt events and then reads application events one at a time. This excerpt omits error dialogs and screenshot handling.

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

For a `search` event, `handle()` reads the query from `$event['value']` and clears the selection. `refresh()` filters tasks and passes the visible rows, counts and selected ID to `qt_board_set_view()` together. A priority filter can follow the same pattern. Send the selected priority from Qt and decide which tasks to display in TypePHP.

## Integrate Qt into your project

- If you installed TypePHP with [Composer](composer.md), run `php vendor/bin/tpc.php project.yml --job 1`. Add the entry point, application code, declarations and C++ sources to `sources` in [project.yml](project-yml.md).
- Create one [QApplication](https://doc.qt.io/qt-6/qapplication.html) per Widgets application. The example creates the window with `qt_board_create()` and drives event processing from TypePHP. An existing Qt application can keep its main loop and call a TypePHP shared library through the [C ABI](c-abi.md).
- Access widgets on the [GUI thread](https://doc.qt.io/qt-6/threads-qobject.html). Send the results of lengthy computations back to that thread for display. Stop delivering events when the window is destroyed so callbacks cannot access a stale handle.
