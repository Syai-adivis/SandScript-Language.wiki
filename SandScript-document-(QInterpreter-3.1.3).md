# SandScript 语法规约 / SandScript Grammar Specification

## 1. 范围与约定 / Scope and conventions

SandScript 是一种解释执行的脚本语言。以下语法示例均为 `.sand` 文件内容；关键字区分大小写。普通标识符可包含字母、数字、下划线和非 ASCII 字符，但不能以数字开头。字符串使用双引号。

SandScript is an interpreted scripting language. Examples are `.sand` source; keywords are case-sensitive. Identifiers may contain letters, digits, underscores, and non-ASCII characters, but cannot start with a digit. Strings use double quotes.

### 1.1 注释、分号与代码块 / Comments, semicolons, and blocks

- `//` 开始单行注释，直到该行结束。字符串中的 `//` 不作为注释。
- 语句通常以 `;` 结束。对于支持自动结束的语句，解析器也接受换行、块结尾或文件结尾处省略分号。
- 代码块可以用 `begin ... end`，也可以用 `{ ... }`；同一块内必须使用匹配的一对定界符。
- 双引号字符串支持 `\n`、`\\`、`\"` 转义；其他转义形式会去掉反斜杠并保留后续字符。

- `//` starts a single-line comment through the end of the line. It is not a comment marker inside a string.
- Statements normally end with `;`. Where automatic termination is supported, the parser also accepts an omitted semicolon before a newline, block terminator, or end of file.
- A block may use `begin ... end` or `{ ... }`. Each block must use a matching pair.
- Double-quoted strings support `\n`, `\\`, and `\"`; for other escapes, the backslash is removed and the following character is retained.

```sand
// This is a comment
if (ready) begin
    outputLine("Ready\n")
end
```

### 1.2 本文使用的 EBNF 记号 / EBNF notation used here

`[ x ]` 表示可选；`{ x }` 表示重复零次或多次；`|` 表示任选其一。`IDENT`、`STR`、`expr` 和 `stmt` 分别表示标识符、字符串字面量、表达式和语句。下文的 EBNF 仅覆盖相关结构，非完整语言形式文法。

`[ x ]` means optional; `{ x }` means zero or more repetitions; `|` means alternatives. `IDENT`, `STR`, `expr`, and `stmt` mean identifier, string literal, expression, and statement. The EBNF below covers the relevant constructs, not the entire language.

## 2. 模块导入 / Module imports

SandScript 提供两种 `from ... import` 形式：执行整个模块，或只将指定的顶层名称导入当前作用域。路径必须是字符串字面量。

SandScript provides two `from ... import` forms: execute an entire module, or import selected top-level names into the current scope. The path must be a string literal.

```ebnf
import_stmt ::= "from" STR "import" ";"
              | "from" STR "import" import_names [ ";" ] ;

import_names ::= "{" [ IDENT { "," IDENT } ] "}"
               | "begin" [ IDENT { "," IDENT } ] "end" ;
```

### 2.1 导入整个模块 / Importing a whole module

```sand
from "math_helpers.sand" import;
```

此形式会在解释器的全局作用域中执行导入文件的顶层语句；模块产生的副作用也会执行。导入名称不会被限定在模块名之下。文件无法打开时，解释器会输出导入错误。文件名按进程当前工作目录解析；语言运行时没有在此语法中提供别名或包名限定功能。

This form evaluates the imported file's top-level statements in the interpreter's global scope, including their side effects. Imported names are not qualified by a module name. If the file cannot be opened, the interpreter reports an import error. The filename is resolved relative to the process working directory; this syntax does not provide aliases or package-qualified names.

### 2.2 选择性导入 / Selective imports

```sand
from "math_helpers.sand" import { clamp, average }
// The equivalent block-delimiter spelling:
from "text_helpers.sand" import begin trim, split end
```

选择性导入会先在临时模块作用域中执行模块，然后把列出的顶层绑定复制到当前作用域。每个名称必须在该模块执行后存在于其顶层；缺少名称会引发运行时错误。导入模块中的赋值不会像整模块导入那样直接写入全局作用域。当前语法没有 `as` 别名、通配符导入或点分模块路径语法，需用命名空间。

A selective import first evaluates the module in a temporary module scope, then copies the listed top-level bindings into the current scope. Every name must exist at the module's top level after evaluation; a missing name raises a runtime error. Assignments from the imported module are not written directly into the global scope as they are with a whole-module import. The current syntax has no `as` aliases, wildcard import, or dotted module-path notation,please use namespace.

### 2.3 命名空间/namepace
```sand
namespace XXX block
//Call
XXX.xxx
```

## 3. GUI 控件 / GUI widgets

### 3.1 启用条件与结构 / Build requirement and structure

GUI 由 Qt 6 Widgets 运行时提供。构建 SandScript 时须启用 `SAND_ENABLE_QT_WIDGETS`（Releases默认开启）并能找到 Qt6 Widgets；若未编译 GUI 支持，`widget` 声明不能提供 GUI 功能。`OpenGLWidget` 和 `QuickWidget`/`QmlWidget` 还分别依赖可选的 Qt6 OpenGLWidgets 和 QuickWidgets 组件。

The GUI is provided by the Qt 6 Widgets runtime. SandScript must be built with `SAND_ENABLE_QT_WIDGETS` enabled (on by default in Releases) and Qt6 Widgets available; without GUI support in the build, `widget` declarations cannot provide GUI functionality. `OpenGLWidget` and `QuickWidget`/`QmlWidget` additionally require the optional Qt6 OpenGLWidgets and QuickWidgets components, respectively.

控件声明是语句：`widget` 后跟内建控件类型或已声明的 widget class，再跟一个块。块内可以写 `property`、`slot` 连接或嵌套控件。子控件自动以当前控件为父控件；顶层控件在脚本求值后显示，并进入 Qt 事件循环。

A widget declaration is a statement: `widget`, followed by a built-in widget type or a declared widget class, followed by a block. Its body may contain `property`, `slot` connections, or nested widgets. Child widgets are parented to the current widget automatically. Top-level widgets are shown after script evaluation, then the Qt event loop runs.

```ebnf
widget_stmt ::= "widget" IDENT block ;
widget_member ::= widget_property | widget_slot | widget_stmt ;
widget_property ::= "property" IDENT "=" expr ";" ;
widget_slot ::= "slot" IDENT ">>" expr [ ";" ] ;
block ::= "begin" { stmt } "end" | "{" { stmt } "}" ;
```

`widget_property` 的分号可以在支持自动结束的位置省略；实际代码建议保留。GUI 属性必须放在控件块内。`property Ident = someName;` 是特殊写法：右侧必须是裸标识符，用于给当前控件登记名称，供运行时控件引用/绑定机制使用。

The semicolon on `widget_property` may be omitted where automatic termination applies; keeping it is recommended. GUI properties must appear inside a widget body. `property Ident = someName;` is special: the right-hand side must be a bare identifier, and registers a name for the current widget for runtime widget references/bindings.

```sand
func onSubmit() {
    outputLine("Submitted")
}

widget Window {
    property title = "Example"
    property width = 420
    property height = 220

    widget VerticalLayout {
        widget Label {
            property text = "Enter a value"
        }
        widget TextBox {
            property Ident = inputBox
            property placeholderText = "Value"
        }
        widget Button {
            property text = "Submit"
            slot clicked >> onSubmit
        }
    }
}
```

### 3.2 当前实现的控件类型 / Widget types implemented

以下名称由当前 Qt 运行时识别：

The following names are recognized by the current Qt runtime:

- **基础与按钮 / Basic and buttons:** `Window`, `Widget`, `Label`, `Button`, `ToolButton`, `CommandLinkButton`, `DialogButtonBox`, `CheckBox`, `RadioButton`, `GroupBox`.
- **文本与选择 / Text and selection:** `TextBox`, `TextArea`, `TextBrowser`, `PlainText`, `ComboBox`, `FontComboBox`, `KeySequenceEdit`.
- **数值与时间 / Numeric and date/time:** `Slider`, `HorizontalSlider`, `VerticalSlider`, `ProgressBar`, `SpinBox`, `DoubleSpinBox`, `HorizontalScrollBar`, `VerticalScrollBar`, `DateEdit`, `TimeEdit`, `DateTimeEdit`, `Calendar`, `Dial`.
- **项目视图与容器 / Item views and containers:** `ListView`, `ModelListView`, `ListWidget`, `TreeView`, `ModelTreeView`, `TreeWidget`, `TableView`, `TableWidget`, `ColumnView`, `UndoView`, `TabWidget`, `ToolBox`, `MdiArea`, `DockWidget`, `ScrollArea`, `Splitter`, `StackWidget`, `Frame`, `MenuBar`, `ToolBar`, `StatusBar`, `GraphicsView`.
- **其他 / Other:** `Image`, `Canvas`, `HorizontalLine`, `VerticalLine`, `HorizontalSpacer`, `VerticalSpacer`.
- **可选构建组件 / Optional build components:** `OpenGLWidget`; `QmlWidget`.
- **布局容器 / Layout containers:** `VerticalLayout`, `HorizontalLayout`, `GridLayout`, `FormLayout`.

未知控件名称会产生运行时错误。布局容器会在其父控件上创建布局；同一个控件不能重复设置多个布局。实际布局策略由 Qt 运行时负责。

An unknown widget name raises a runtime error. A layout container creates a layout on its parent widget; a widget cannot receive multiple layouts. The Qt runtime determines the actual layout behavior.

### 3.3 属性写法与常用属性 / Property syntax and common properties

属性通过 `property name = expression;` 设定，值类型与控件类型必须匹配；不支持的属性或错误类型会报运行时错误。下表是当前运行时常用的属性，不表示每个属性都适用于每种控件。

Set properties with `property name = expression;`. The value type must match the widget type; unsupported properties or incompatible values raise runtime errors. The following are commonly used properties, not a claim that every property applies to every widget.

| 属性 / Property | 用途与适用类型 / Purpose and applicable types |
|---|---|
| `title`, `text` | 字符串；窗口标题、标签/按钮/文本控件内容等。`title` 对 `GroupBox` 设置组标题。 / String; window title or label/button/text content, etc. `title` sets a `GroupBox` title. |
| `x`, `y`, `width`, `height` | 整数几何位置和尺寸。根窗口若未指定尺寸，运行时默认初始化为 640×480。 / Integer geometry and size. An unsized root window is initially 640×480. |
| `visible`, `isShow`, `enabled` | 可见性或启用状态；布尔值以数值 0/1 表示。 / Visibility or enabled state; booleans are represented by numeric 0/1 values. |
| `value`, `minimum`, `maximum` | 滑块、进度条、数值框的数值及范围；`DoubleSpinBox` 接受小数。 / Value and range for sliders, progress bars, and spin boxes; `DoubleSpinBox` accepts decimals. |
| `checked` | `Button`、`CheckBox`、`RadioButton` 的选中状态；设置 `Button` 时会令其可勾选。 / Checked state for `Button`, `CheckBox`, and `RadioButton`; setting it makes a `Button` checkable. |
| `placeholderText`, `readOnly` | `TextBox`/`TextArea` 的占位文本和只读状态。 / Placeholder text and read-only state for `TextBox`/`TextArea`. |
| `items` | `ComboBox`、`ListWidget`、部分项目视图的项目；接受字符串数组，或逗号分隔字符串。 / Items for `ComboBox`, `ListWidget`, and some item views; accepts a string array or comma-separated string. |
| `currentIndex`, `currentText`, `currentRow`, `currentColumn` | 组合框、标签页或相应项目视图的当前选择。 / Current selection in a combo box, tab widget, or applicable item view. |
| `rowCount`, `columnCount` | 表格或支持的项目视图行列数量。 / Row and column counts for tables or supported item views. |
| `orientation` | 滑块/滚动条方向，字符串 `"horizontal"` 或 `"vertical"`。 / Slider/scroll-bar direction: `"horizontal"` or `"vertical"`. |
| `date`, `time`, `dateTime` | 日期/时间控件的值，使用运行时要求的 ISO 格式。 / Date/time edit values, in the ISO formats required by the runtime. |
| `pixmap` | `Image` 控件的图片文件路径。 / Image file path for `Image`. |
| `buttons` | `DialogButtonBox` 的标准按钮名称或字符串数组。 / Standard button name or string array for `DialogButtonBox`. |
| `anchorLeft`, `anchorRight`, `anchorTop`, `anchorBottom`, `anchorMargins` | 布局锚点相关属性。 / Layout-anchor properties. |
| `background`, `drawLine`, `drawRect`, `drawText` | `Canvas` 绘制相关属性/操作。 / Canvas drawing-related properties/operations. |

属性读取也可用于已命名控件和 `self`；可读属性及适用控件由运行时限定。表达式中的控件属性依赖可以触发动态更新，但引用的控件标识符必须已注册。

Properties can also be read from named widgets and `self`; readable properties and applicable widget types are runtime-defined. Widget-property dependencies in expressions can trigger updates, but referenced widget identifiers must already be registered.

### 3.4 widget class / Widget classes

`widget class` 定义可复用控件类型，可指定一个 Qt 控件基类。类体支持导出默认属性、命名子控件和信号声明；实例通过 `widget ClassName { ... }` 创建。

`widget class` defines a reusable widget type and may specify a Qt widget base type. Its body supports exported default properties, named child widgets, and signal declarations. Create an instance with `widget ClassName { ... }`.

```ebnf
widget_class ::= "widget" "class" IDENT [ ":" IDENT ] block ;
widget_class_member ::= "export" "property" IDENT "=" expr ";"
                      | "export" "widget" IDENT block
                      ;
```

```sand
widget class Panel : Window {
    export property title = "Tools";
    export property width = 520;
    export property height = 340;
    export signal closed;
    export widget body {
        property Ident = body;
    }
}

widget Panel {
    widget Label {
        property text = "Panel instance";
    }
}
```

未指定基类时使用普通 `Widget`。基类名称必须是运行时支持的 Qt 控件类型。类定义中的 `export property` 在实例创建时设到根控件上；`export widget` 创建并登记一个子控件。

Without a base type, the class uses a plain `Widget`. The base name must be a Qt widget type supported by the runtime. An `export property` is applied to the root widget on instantiation; `export widget` creates and registers a child widget. 

### 3.5 GUI slot 连接 / GUI slot connections

在控件块内使用 `slot signalName >> callback;` 将当前控件的已支持 Qt 信号连接到 SandScript 函数或有实现的 lambda。回调按无参数函数调用；信号参数不会传入 SandScript 回调。目标函数须已定义，且应在控件声明前定义，以确保在运行时可解析。

Inside a widget body, `slot signalName >> callback;` connects a supported Qt signal from the current widget to a SandScript function or implemented lambda. The callback is invoked without arguments; Qt signal arguments are not passed to it. Define the callback before the widget declaration so it is available at runtime.

当前明确支持的常见信号包括：

Common signals explicitly supported by the current runtime include:

- `Button`、`CheckBox`、`RadioButton` 等按钮：`clicked`、`pressed`、`released`、`toggled`
- 滑块/滚动条：`valueChanged`
- `SpinBox`、`DoubleSpinBox`：`valueChanged`
- `TextBox`、`PlainText`：`textChanged`
- `KeySequenceEdit`：`keySequenceChanged`
- `FontComboBox`：`currentFontChanged`
- `ComboBox`：`currentIndexChanged`、`activated`
- `ListWidget`：`currentRowChanged`、`currentItemChanged`
- `TableWidget`：`currentCellChanged`
- 项目视图：`currentChanged`、`currentIndexChanged`、`currentRowChanged`、`currentCellChanged`（视图须有模型）
- 日期时间控件：`dateChanged`、`timeChanged`、`dateTimeChanged`
- `TabWidget`：`currentChanged`

信号名称按类型检查；不在受支持集合中的名称会报错。SandScript 对象自身的 `>>`/`!>` 连接语法是另一套机制，不等同于此处的 Qt 控件 `slot` 声明。

Signal names are checked against the widget type; unsupported names raise an error. The `>>`/`!>` connection syntax for SandScript objects is a separate mechanism from Qt widget `slot` declarations.

## 4. Worker 函数 / Worker functions

Worker 是以独立线程执行的函数。关键字顺序固定为 `worker func`；不能写成 `func worker`。参数支持常规参数、默认值和 `...rest` 形式。

A worker is a function executed on a separate thread. The keyword order is fixed as `worker func`; `func worker` is not valid. Parameters support ordinary parameters, defaults, and the `...rest` form.

```ebnf
worker_func ::= "worker" "func" IDENT "(" [ parameter_list ] ")" block ;
parameter_list ::= parameter { "," parameter } ;
parameter ::= IDENT [ "=" expr ] | "..." IDENT ;
```

调用 worker 函数会立即启动后台执行，并返回一个 worker task；调用者可以保存该 task，稍后查询状态、请求取消或等待结果。

Calling a worker function starts background execution immediately and returns a worker task. The caller can save the task and later query it, request cancellation, or wait for its result.

### 4.1 返回值与 task 函数 / Results and task functions

| 调用 / Call | 行为 / Behavior |
|---|---|
| `worker_done(task)` | 若 task 已结束，返回数值 `1`；否则返回 `0`。 / Returns numeric `1` when finished, otherwise `0`. |
| `wait(task)` | 等待 task 结束并返回 worker 的 `return` 值；若 worker 抛出运行时异常，等待处会重新抛出该异常。 / Waits for completion and returns the worker's `return` value; a worker runtime exception is rethrown at the wait. |
| `stop_worker(task)` | 发出协作式取消请求，不会强制终止线程。返回数值 `1`。 / Requests cooperative cancellation; it does not forcibly kill the thread. Returns numeric `1`. |
| `worker_cancelled()` | 在 worker 内检查当前 worker 是否收到取消请求；无参数形式应在 worker 代码中使用。 / In a worker, checks whether that worker has received a cancellation request; use the no-argument form inside worker code. |
| `worker_cancelled(task)` | 查询指定 task 是否收到取消请求，返回数值 `1` 或 `0`。 / Checks whether the specified task has a cancellation request; returns numeric `1` or `0`. |

```sand
worker func calculate(extra = 3) begin
    sleep(200);
    if (worker_cancelled()) begin
        return -1;
    end
    return extra * 10;
end

task = calculate();
if (worker_done(task) == 0) begin
    outputLine("Still running");
end
result = wait(task);
outputLine(result);
```

### 4.2 并发与取消语义 / Concurrency and cancellation semantics

- Worker 启动时会取得当时可见作用域变量的克隆快照；worker 中的赋值与调用方隔离。若要把结果交回调用方，应使用 `return` 并在调用方调用 `wait(task)`。
- 取消是协作式的。worker 代码应定期调用 `worker_cancelled()`，并在为真时尽快退出；解释器也会在执行语句时检查取消状态。`sleep()` 会分段休眠并检查取消请求。
- `worker_done` 只查询完成状态，不等待；`wait` 会阻塞到 task 完成。解释器结束时会等待已启动的 worker 线程。
- Worker 不应调用 GUI 控件或操作 Qt GUI 对象；GUI 代码运行在 Qt 事件线程中，worker 的作用域快照也不是线程安全的共享状态通道。

- A worker receives a cloned snapshot of variables visible when it starts; assignments inside the worker are isolated from the caller. To return data, use `return` and call `wait(task)` in the caller.
- Cancellation is cooperative. Worker code should periodically call `worker_cancelled()` and exit promptly when it returns true; the interpreter also checks cancellation while evaluating statements. `sleep()` sleeps in short intervals and checks for cancellation.
- `worker_done` only polls completion; it does not wait. `wait` blocks until completion. The interpreter joins started worker threads when it shuts down.
- Do not call GUI controls or manipulate Qt GUI objects from a worker. GUI code runs on the Qt event thread, and the worker's scope snapshot is not a thread-safe shared-state channel.

## 5. 最小综合示例 / Minimal combined example

下面的示例将选择性导入、后台计算、GUI 控件和 slot 回调组合在一起。将导入文件路径替换为实际存在的模块路径。

The example combines selective import, background computation, GUI widgets, and a slot callback. Replace the imported filename with an existing module path.

```sand
from "my_math_helpers.sand" import { square };

worker func calculate(value) {
    return square(value);
}

func onCalculate() {
    task = calculate(12);
    outputLine(wait(task));
}

widget Window {
    property title = "SandScript demo";
    property width = 360;
    property height = 180;

    widget VerticalLayout {
        widget Label {
            property text = "Press the button to calculate";
        }
        widget Button {
            property text = "Calculate";
            slot clicked >> onCalculate;
        }
    }
}
```

## 6. 内置库函数 / Built-in library functions

下表按当前解释器的内置调用分支整理。除注明外，参数个数和类型均按表格执行；无返回值的函数返回 SandScript 空值。函数名大小写敏感。worker task 函数 `worker_done`、`wait`、`stop_worker` 与 `worker_cancelled` 已在第 4 节详述。

The tables below reflect the built-in call handlers in the current interpreter. Unless noted otherwise, argument counts and types follow the table; functions without a listed value return SandScript nil. Names are case-sensitive. Worker task functions (`worker_done`, `wait`, `stop_worker`, and `worker_cancelled`) are documented in Section 4.

### 6.1 核心、控制台与数学 / Core, console, and math

| 函数 / Function | 参数 / Arguments | 行为与结果 / Behavior and result |
|---|---|---|
| `output(value, ...)` | 任意数量；每个值均可转成文本。 / Any number; each value is converted to text. | 连续输出所有参数，不自动换行。 / Prints arguments consecutively without a newline. |
| `outputLine(value, ...)` | 任意数量；每个值均可转成文本。 / Any number; each value is converted to text. | 连续输出所有参数并追加换行。 / Prints arguments consecutively, then a newline. |
| `setOutputColor(name)` | 一个字符串。 / One string. | 设置后续控制台输出颜色；支持 `Red`, `Yellow`, `Green`, `Cyan`, `Magenta`, `BrightGreen`, `BrightRed`, `Reset`, `White`。 / Sets subsequent console output color; supported names are listed at left. |
| `input()` | 无。 / None. | 从标准输入读取一行并返回字符串；读取失败时报告输入错误并返回空字符串。 / Reads one line from standard input and returns a string; on input failure, reports an error and returns an empty string. |
| `prminput(prompt)` | 一个值；作为提示输出。 / One value, printed as a prompt. | 输出提示后读取一行，返回字符串。 / Prints the prompt, reads one line, and returns a string. |
| `number(text)` | 一个数字文本字符串。 / One numeric string. | 将字符串解析为 SandScript 数值；类型错误或无效文本会报错。 / Parses a string as a SandScript number; wrong types or invalid text raise an error. |
| `string(value)` | 一个值。 / One value. | 返回该值的 SandScript 文本表示。 / Returns the SandScript string representation of the value. |
| `args()` | 无。 / None. | 返回字符串数组，包含启动脚本时传入的额外命令行参数（不含解释器和脚本路径）。 / Returns a string array of extra command-line arguments passed after the interpreter and script path. |
| `len(value)` | 一个字符串、数组或 range。 / One string, array, or range. | 返回数组元素数、range 元素数或字符串字节数。 / Returns the array element count, range element count, or string byte length. |
| `conc(array, value)` | 第一个参数必须为数组；第二个为任意值或数组。 / First argument must be an array; second may be any value or an array. | 返回新数组：复制第一个数组，再追加第二个值；若第二个参数为数组，则追加其所有元素。 / Returns a new array containing the first array followed by the second value, or all elements of the second array. |
| `time()` | 无。 / None. | 返回 Unix epoch 起的秒数。 / Returns seconds since the Unix epoch. |
| `time_ms()` | 无。 / None. | 返回 Unix epoch 起的毫秒数。 / Returns milliseconds since the Unix epoch. |
| `sleep(milliseconds)` | 一个非负数。 / One non-negative number. | 暂停当前执行线程指定毫秒数；在 worker 中会周期性检查取消请求。 / Pauses the current execution thread for the given milliseconds; checks cancellation periodically in a worker. |
| `pi()` | 无。 / None. | 返回 π 的数值近似。 / Returns a numeric approximation of π. |
| `sqrt(value)` | 一个非负数。 / One non-negative number. | 返回平方根；负值会报错。 / Returns the square root; a negative value raises an error. |
| `abs(value)` | 一个数值。 / One number. | 返回绝对值。 / Returns the absolute value. |
| `pow(base, exponent)` | 两个数值。 / Two numbers. | 返回 `base` 的 `exponent` 次幂。 / Returns `base` raised to `exponent`. |
| `cbrt(value)` | 一个数值。 / One number. | 返回立方根。 / Returns the cube root. |
| `system(command)` | 一个字符串。 / One string. | 交由宿主操作系统命令解释器执行；不返回命令退出码。 / Executes a command through the host OS command interpreter; does not return the command's exit code. |

`sqrt`、`pow` 和 `cbrt` 通过运行时浮点数学实现计算；不要将它们当作任意精度数学库。`abs` 保留 SandScript 数值表示并去除负号。`number` 只接受字符串，若要显示非字符串，使用 `string` 或直接交给 `output`/`outputLine`。

`sqrt`, `pow`, and `cbrt` use the runtime's floating-point math implementation; they are not an arbitrary-precision math library. `abs` preserves the SandScript numeric representation and removes its negative sign. `number` accepts only strings. To display non-string values, use `string` or pass them directly to `output`/`outputLine`.

### 6.2 Range 表达式 / Range expressions

`range` 是语言内建表达式，不是普通函数调用；它产生惰性数值序列，可用于 `for ... in`、索引和 `len`。表达式 `start...end` 及 `range(start, end[, step])` 均可用；结束值不包含在序列中，省略步长时步长为 `1`。需要倒序时显式提供负步长。

`range` is a language expression, not an ordinary function call. It creates a lazy numeric sequence usable with `for ... in`, indexing, and `len`. Both `start...end` and `range(start, end[, step])` are supported. The end value is exclusive, and the default step is `1`; provide a negative step explicitly for a descending sequence.

```sand
for i in range(1, 6, 2) begin
    outputLine(i);
end
for j in range(5, 0, -1) begin
    outputLine(j);
end
```

### 6.3 文件函数 / File functions

文件路径相对于进程当前工作目录解析。便捷读写函数适用于整段文本；流式接口通过数值 stream ID 操作。

File paths are resolved relative to the process working directory. Convenience functions read or write whole text files; the streaming interface uses a numeric stream ID.

| 函数 / Function | 参数 / Arguments | 行为与结果 / Behavior and result |
|---|---|---|
| `read_file(path)` | 一个字符串路径。 / One string path. | 读取并返回整个文件内容字符串；无法打开时抛出运行时错误。 / Reads and returns the entire file as a string; throws a runtime error if it cannot be opened. |
| `write_file(path, text)` | 路径和文本都必须为字符串。 / Path and text must be strings. | 以覆盖方式写入文本；返回数值 `1`（写入流状态良好）或 `0`。 / Writes text, truncating any existing file; returns numeric `1` if the stream is good, otherwise `0`. |
| `file_open(path, mode)` | 两个字符串；`mode` 为 `"r"`、`"w"` 或 `"a"`。 / Two strings; `mode` is `"r"`, `"w"`, or `"a"`. | 以二进制方式打开文件并返回 stream ID。 / Opens a binary stream and returns its stream ID. |
| `file_read(id)` | 一个 stream ID。 / One stream ID. | 从流中读取一行并返回字符串。 / Reads one line from the stream and returns it as a string. |
| `file_write(id, text)` | stream ID 和字符串。 / Stream ID and string. | 写入文本，不自动追加换行；返回数值 `1` 或 `0` 表示流状态。 / Writes text without adding a newline; returns numeric `1` or `0` for stream status. |
| `file_close(id)` | 一个 stream ID。 / One stream ID. | 关闭并释放该流。 / Closes and releases the stream. |

```sand
text = read_file("input.txt");
ok = write_file("copy.txt", text);

stream = file_open("output.log", "a");
file_write(stream, "started\n");
file_close(stream);
```

### 6.4 插件函数 / Plugin functions

| 函数 / Function | 参数 / Arguments | 行为与结果 / Behavior and result |
|---|---|---|
| `load_plugin(path)` | 一个共享库路径字符串。 / One shared-library path string. | 加载插件，返回数值 plugin ID；失败时抛出错误。 / Loads a plugin and returns a numeric plugin ID; throws on failure. |
| `plugin_call(id, name, args)` | 数值 ID、函数名字符串、参数字符串。 / Numeric ID, function-name string, argument string. | 调用插件导出的 `sand_plugin_call(const char*, const char*)`，并将其返回文本作为字符串返回。 / Calls the plugin's exported `sand_plugin_call(const char*, const char*)` and returns its text result as a string. |
| `unload_plugin(id)` | 一个数值 plugin ID。 / One numeric plugin ID. | 卸载插件；无返回值。 / Unloads the plugin; returns nil. |

这些接口只定义插件加载和调用边界，不定义传给插件的 `args` 字符串如何编码；编码协议由具体插件约定。只加载可信插件，因为它们以本机代码运行。

These functions define only the plugin loading and call boundary; they do not prescribe how the `args` string is encoded. The specific plugin defines that protocol. Load only trusted plugins because they execute native code.

### 6.5 Qt 对话框和定时器 / Qt dialogs and timers

以下函数需要构建时启用 Qt Widgets。`timer` 在创建后立即启动，并重复触发回调；回调不接收参数。它们应在 Qt GUI 事件线程中使用。

The following functions require Qt Widgets at build time. `timer` starts immediately after creation and repeatedly invokes its callback; the callback receives no arguments. Use these functions on the Qt GUI event thread.

| 函数 / Function | 参数 / Arguments | 行为与结果 / Behavior and result |
|---|---|---|
| `message_box(title, text)` | 两个字符串。 / Two strings. | 显示信息对话框；返回 nil。 / Shows an information dialog; returns nil. |
| `confirm_dialog(title, text)` | 两个字符串。 / Two strings. | 显示 Yes/No 确认框；Yes 返回数值 `1`，No 返回 `0`。 / Shows a Yes/No dialog; returns numeric `1` for Yes and `0` for No. |
| `open_file_dialog([title])` | 可选标题字符串。 / Optional title string. | 显示打开文件对话框，返回所选路径；取消时返回空字符串。 / Shows an open-file dialog and returns the selected path; cancellation returns an empty string. |
| `save_file_dialog([title])` | 可选标题字符串。 / Optional title string. | 显示保存文件对话框，返回路径；取消时返回空字符串。 / Shows a save-file dialog and returns a path; cancellation returns an empty string. |
| `input_dialog(title, prompt)` | 两个字符串。 / Two strings. | 显示文本输入框；取消时返回空字符串。 / Shows a text-entry dialog; cancellation returns an empty string. |
| `timer(interval_ms, callback)` | 非负数毫秒间隔和函数/lambda。 / Non-negative interval in milliseconds and a function/lambda. | 创建并启动重复定时器，返回数值 timer ID。 / Creates and starts a repeating timer; returns a numeric timer ID. |
| `timer_start(id)` | 一个 timer ID。 / One timer ID. | 启动或重新启动定时器。 / Starts or restarts the timer. |
| `timer_stop(id)` | 一个 timer ID。 / One timer ID. | 停止定时器。 / Stops the timer. |
| `timer_set_interval(id, interval_ms)` | 两个非负数。 / Two non-negative numbers. | 更改定时器间隔。 / Changes the timer interval. |

```sand
func onTick() begin
    outputLine("tick");
end

timerId = timer(1000, onTick);
// Later, when appropriate:
timer_stop(timerId);
```

### 6.6 HTTP 网络函数 / HTTP functions

`httpGet` 和 `httpPost` 需要构建时启用 Qt Network（项目默认开启）。URL 必须是有效的 `http://` 或 `https://` 地址；调用同步等待响应，超时为 30 秒，成功时返回 UTF-8 响应正文字符串，网络错误会抛出运行时错误。POST 正文为字符串，Content-Type 为 `text/plain; charset=utf-8`。重定向采用 Qt 的 `NoLessSafeRedirectPolicy`。

`httpGet` and `httpPost` require Qt Network at build time (enabled by default in the project). The URL must be a valid `http://` or `https://` URL. Calls wait synchronously for the response, time out after 30 seconds, and return the UTF-8 response body as a string on success; network errors raise runtime errors. The POST body must be a string and is sent as `text/plain; charset=utf-8`. Redirects use Qt's `NoLessSafeRedirectPolicy`.

| 函数 / Function | 参数 / Arguments | 行为 / Behavior |
|---|---|---|
| `httpGet(url)` | 一个 URL 字符串。 / One URL string. | 发送 GET 并返回响应正文字符串。 / Sends GET and returns the response body string. |
| `httpPost(url, body)` | URL 和正文字符串。 / URL and body strings. | 发送 POST 并返回响应正文字符串。 / Sends POST and returns the response body string. |

### 6.7 示例 / Example

```sand
outputLine("Total: ", string(4 + 5));
outputLine("Array size: ", len([10, 20, 30]));

start = time_ms();
sleep(50);
outputLine("Elapsed ms: ", time_ms() - start);

if (confirm_dialog("Continue?", "Open the website?") == 1) begin
    page = httpGet("https://example.com");
    outputLine("Response bytes as text: ", len(page));
end
```

以上 GUI 和网络示例需要相应 Qt 模块；网络请求是同步的，不应在 GUI 回调中执行可能长时间等待的请求，否则界面会暂时无响应。`system`、文件写入及插件调用会影响宿主系统或文件；只对可信输入使用这些接口，尤其不要把未经验证的文本拼接进 `system` 命令。

The GUI and network examples require their respective Qt modules. HTTP requests are synchronous; avoid long-running requests in GUI callbacks because the interface may temporarily stop responding. `system`, file writes, and plugin calls can affect the host system or files. Use these interfaces only with trusted input, and never concatenate unvalidated text into a `system` command.

## 7. 面向对象/OOP
语法/Syntax：
```sand
class Name[:BaseClassName] block
objname = Classname(params)
objname.methodname(params)
objname.fieldname
```
`block`内可以写字段、方法；构造方法名为`init`/You can write fields and methods in `block`;constructor's identifier is `init`.
用`self`/`super`访问本对象与父类成员/Use `self`/`super` to access this object and base.

## 8. 预处理器/preprocessor
```sand
//fieldname->__Classname__fieldname
#private fieldname[,fieldname]*;
//C-style text macro
#define NAME
//***
//***
//...
#enddef
//include
#from path include file.sand
//C-style constnant macro
#inline varname = value

#ifdef NAME
[#elif
][#else
]#endif

#ifndef NAME
[#elif
][#else
]#endif
```

## 9. 诊断与常见错误 / Diagnostics and common errors

- **导入文件找不到 / Import file not found:** 检查字符串路径相对于进程工作目录是否正确。
- **选择性导入名称不存在 / Missing selective import:** 确认该名称是被导入文件产生的顶层绑定，而不是局部变量。
- **未知控件或属性 / Unknown widget or property:** 检查名称拼写、Qt 构建选项和属性适用的控件类型。
- **GUI slot 目标无实现 / GUI slot target has no implementation:** 传入已定义的函数或 lambda；仅前向声明的函数不可作为回调实现。
- **worker task 类型错误 / Invalid worker task:** `wait`、`worker_done` 和 `stop_worker` 必须接收 worker 调用返回的 task。
- **取消后线程仍运行 / Worker continues after cancellation:** `stop_worker` 只是发请求；在 worker 中轮询 `worker_cancelled()` 并及时返回。

---