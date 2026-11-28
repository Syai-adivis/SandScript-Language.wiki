_**Welcome to the SandScript-Language wiki!**_

# SandScript 3.1.2 语法手册 / Syntax Guide

## 1. 快速开始 / Quick start

```sand
outputLine("Hello, SandScript!")
```

```text
QSandi --version
QSandi hello.sand
QSandi --help
```

`outputLine` 会在输出后换行；`output` 不会自动换行。简单语句末尾的分号通常可以省略，详见词法与语句规则。

`outputLine` appends a newline; `output` does not. A semicolon can usually be omitted at a statement-ending newline; see the lexical and statement rules below.

## 2. 词法规则 / Lexical rules

### 2.1 注释、标识符、大小写 / Comments, identifiers, and case

- 单行注释从 `//` 开始，直到行尾。/ A single-line comment starts with `//` and ends at the line break.
- 标识符区分大小写：`count` 与 `Count` 不同。/ Identifiers are case-sensitive: `count` and `Count` differ.
- 标识符首字符应为字母或非 ASCII 字符；后续字符可包含字母、数字、下划线或非 ASCII 字符。词法器目前不接受 ASCII `_` 作为标识符首字符。/ An identifier starts with a letter or a non-ASCII character; subsequent characters may also include digits and underscores. The lexer does not accept ASCII `_` as the first character now.
- 关键字不能用作普通变量名。/ Keywords cannot be used as ordinary identifiers.

```sand
// This is a comment
total_count = 12
```

### 2.2 数字、字符串、布尔值 / Numbers, strings, and booleans

- 数字字面量是整数或十进制小数，如 `12`、`0.75`；不支持指数形式字面量。负数由一元 `-` 表达，如 `-3`。/ Numeric literals are integers or decimal fractions such as `12` and `0.75`; exponent notation is not recognized. Negative values use unary `-`, as in `-3`.
- 字符串使用双引号。支持转义 `\n`、`\\`、`\"`；其他转义会去掉反斜杠并保留其后的字符。/ Strings use double quotes. Supported escapes are `\n`, `\\`, and `\"`; for another escape, the backslash is discarded and the following character is kept.
- `true` 与 `false` 被词法器转换为数值 `1` 与 `0`，不是独立的布尔类型。/ `true` and `false` are lexed as the numbers `1` and `0`; they are not a separate boolean type.
- 没有 `null`/`nil` 源码字面量。/ There is no source-level `null` or `nil` literal.

### 2.3 分号与代码块 / Semicolons and blocks

代码块可以用 `begin ... end` 或 `{ ... }` 表示；同一程序中可以使用任一种形式。

A block may use either `begin ... end` or `{ ... }`; either form may be used in a program.

```sand
if (ready) begin
    outputLine("go")
end

while (count < 3) {
    count++
}
```

一般语句可在同一行写分号；当语句结束于换行、文件末尾、`end` 或 `}` 时，解析器允许省略分号。为避免把相邻表达式写成一条语句，建议简单语句一行一条。`slot ... >> ...` 的末尾分号也可省略。

Ordinary statements may use semicolons on the same line. The parser permits omission when a statement ends at a newline, end of file, `end`, or `}`. To avoid ambiguity, put one simple statement per line. A trailing semicolon is also optional for `slot ... >> ...`.

## 3. 语句 / Statements

### 3.1 变量赋值与更新 / Assignment and updates

```sand
name = expression
name += expression
name -= expression
name *= expression
name /= expression
name++
name--

items[index] = value
items[index] += value
object.member = value
```

复合赋值和自增/自减支持变量；索引位置支持赋值、复合赋值及 `++`/`--`。成员赋值的左侧形式为对象成员，例如 `panel.title = "Hi"`。赋值是语句，不是可嵌套在任意表达式中的运算。

Compound assignment and increment/decrement work on variables; indexed items support assignment, compound assignment, and `++`/`--`. A member assignment has an object member on the left, for example `panel.title = "Hi"`. Assignment is a statement, not an operator that can be nested in any expression.

### 3.2 条件、循环与控制流 / Conditionals, loops, and control flow

```sand
if (condition) begin
    ...
end else if (other_condition) begin
    ...
end else begin
    ...
end

while (condition) begin
    ...
end

for item in collection begin
    ...
end

break
continue
return expression
```

- `if` 与 `while` 的条件必须放在圆括号中。`else if` 可继续形成条件链。/ `if` and `while` conditions are parenthesized. `else if` forms a conditional chain.
- 条件和逻辑运算要求数值；`0` 为假，非零为真。`and`/`or` 会短路，并返回 `0` 或 `1`。/ Conditions and logical operators require numbers; `0` is false and nonzero is true. `and`/`or` short-circuit and return `0` or `1`.
- `for name in expression block` 遍历数组或 range；变量名不需预先声明。/ `for name in expression block` iterates an array or range; the iteration variable needs no prior declaration.
- `break` 与 `continue` 用于循环控制。/ `break` and `continue` control loops.
- `return expression` 从函数返回一个值；没有无参 `return` 的专用语法。/ `return expression` returns a value from a function; there is no separate argument-free `return` form.

### 3.3 `switch` / `switch`

```sand
switch (value) begin
case 1:
    outputLine("one")
case "two" if enabled:
    outputLine("two and enabled")
default:
    outputLine("other")
end
```

`switch` 支持 `begin/end` 或 `{}` 块。每个 `case`/`default` 后接一个语句（需要多条语句时，把块作为该语句）。`case` 可加 `if expression` 守卫；`default` 也可加守卫。模式表达式以 primary 为基础，可用 `and`/`&&`、`or`/`||` 组合。每个分支按匹配结果执行；不要依赖 C 风格 fall-through。

`switch` accepts either block style. Each `case` or `default` is followed by one statement (use a nested block for multiple statements). A `case` may have an `if expression` guard; `default` may also have a guard. A pattern is based on primary expressions and can be combined with `and`/`&&` and `or`/`||`. Do not rely on C-style fall-through.

### 3.4 函数、默认参数与变长参数 / Functions, defaults, and variadic parameters

```sand
func greet(name, suffix = "!") begin
    outputLine("Hello, " + name + suffix)
end

greet("Sam")
greet("Sam", ".")

func collect(first, ...rest) begin
    outputLine(len(rest))
end
```

函数参数可以有默认表达式；变长参数写作 `...name`，调用时收集其余实参为数组。函数必须有代码块。/ Parameters may have default expressions. A variadic parameter is written `...name`; remaining arguments are collected into an array. A function requires a block.

Lambda 表达式可赋给变量或作为回调：

A lambda can be assigned to a variable or passed as a callback:

```sand
double = lambda (x) begin
    return x * 2
end

outputLine(double(4))
```

Lambda 也支持默认参数和变长参数。3.1.0 的解析器会拒绝在 lambda 代码块中嵌套函数定义或另一个 lambda。

Lambdas also support defaults and variadic parameters. The 3.1.0 parser rejects a function definition or another lambda nested inside a lambda body.

### 3.5 类、对象与继承 / Classes, objects, and inheritance

```sand
class Box begin
    func init(value = 0) begin
        self.value = value
    end

    func get() begin
        return self.value
    end

    static func description() begin
        return "Box"
    end
end

box = new Box(5)
outputLine(box.get())
outputLine(Box.description())
```

- 类可写为 `class Name [ : Base ] block`。/ A class is `class Name [ : Base ] block`.
- 类体包含实例方法 `func` 与静态方法 `static func`；实例方法会自动获得 `self` 参数。/ A class body contains instance methods (`func`) and static methods (`static func`); instance methods receive an implicit `self` parameter.
- `new Name(arguments)` 创建对象。名为 `init` 的实例方法用作初始化方法。/ `new Name(arguments)` creates an object. An instance method named `init` is used as the initializer.
- 派生类可写 `class Child: Parent ...`；`super` 可用于父类调用。/ A derived class uses `class Child: Parent ...`; `super` is available for superclass calls.
- `declare class Name;` 或 `forward class Name;` 可声明类名以供后续定义。/ `declare class Name;` or `forward class Name;` forward-declares a class name.

### 3.6 命名空间 / Namespaces

```sand
namespace MathTools begin
    func twice(x) begin
        return x * 2
    end
end

outputLine(MathTools.twice(6))
```

`namespace Name block` 将块中的顶层变量、函数和类作为成员访问，例如 `Name.member`。/ `namespace Name block` exposes top-level variables, functions, and classes in the block as members, for example `Name.member`.

### 3.7 前置声明 / Forward declarations

```sand
declare func calculate(n)
calculate = lambda (n) begin
    return n * 2
end

declare class BaseBox
```

`forward` 可替代 `declare`。函数前置声明可列出参数、默认值和变长参数；它本身没有函数体，必须由后续实现补上。/ `forward` is an alternative to `declare`. A function declaration may list parameters, defaults, and a variadic parameter, but has no body and needs a later implementation.

## 4. 表达式 / Expressions

### 4.1 运算符优先级 / Operator precedence

从低到高 / Lowest to highest:

| 优先级 / Precedence | 运算符 / Operators | 说明 / Meaning |
|---|---|---|
| 1 | `or`, `||` | 逻辑或 / logical OR |
| 2 | `and`, `&&` | 逻辑与 / logical AND |
| 3 | `...` | range 表达式 / range expression |
| 4 | `==`, `!=`, `<`, `>`, `<=`, `>=` | 比较 / comparison |
| 5 | `+`, `-` | 加减 / addition and subtraction |
| 6 | `*`, `/` | 乘除 / multiplication and division |
| 7 | 一元 `-`, `!`, `not` | 取负、逻辑非 / negation |
| 8 | 调用、索引、成员访问 | call, index, member access |

同一层级的二元算术和比较运算按从左到右解析；range 运算符每个表达式最多解析一个。推荐在复杂逻辑中使用括号。

Binary arithmetic and comparison operators at the same level parse left-to-right; at most one range operator is parsed in a range expression. Use parentheses for complex logic.

### 4.2 数组、字典与 range / Arrays, dictionaries, and ranges

```sand
numbers = [2, 4, 6]
person = {"name": "Ada", "age": 20}
first = numbers[0]
age = person["age"]

for i in 0...5 begin
    output(i)
end

sequence = range(1, 10)
stepped = range(0, 10, 2)
```

- 数组使用 `[...]`，字典使用 `{key: value, ...}`；访问用 `[expression]`。/ Arrays use `[...]`; dictionaries use `{key: value, ...}`. Indexing uses `[expression]`.
- `start...end` 与 `range(start, end[, step])` 创建惰性 range；结束值不包含在内。`range` 的步长不能为零。/ `start...end` and `range(start, end[, step])` create lazy ranges; the end is exclusive. A range step cannot be zero.
- 负向遍历请提供负步长，例如 `range(5, 0, -1)`。/ For descending iteration, provide a negative step, such as `range(5, 0, -1)`.

### 4.3 调用与成员访问 / Calls and member access

```sand
func_name(arg1, arg2)
array[index]
object.member
object.method(arg)
new ClassName(arg)
```

普通调用由标识符发起；`.` 后可访问成员或调用成员方法。表达式也可用圆括号分组。两个字符串可用 `+` 拼接。/ Ordinary calls start with an identifier; `.` accesses a member or calls a member method. Parentheses group expressions. Two strings can be concatenated with `+`.

### 4.4 信号槽与发射 / Signal-slot expressions and emit

自定义对象的连接/断开表达式需要括号，通常写成表达式语句：

Connections and disconnections for ordinary Sand objects are written in parentheses, usually as expression statements:

```sand
(signalObject >> callback)
(signalObject !> callback)
(signalObject !> all)
emit signalObject
```

`>>` 连接回调；`!>` 断开指定回调，`!> all` 移除全部连接。`emit object` 触发该对象上已连接的回调；接收对象必须是对象实例。

`>>` connects a callback; `!>` disconnects a specific callback, and `!> all` removes all connections. `emit object` invokes callbacks connected to that object; the operand must be an object instance.

## 5. GUI 与 Qt Widgets / GUI and Qt Widgets

### 5.1 GUI 构建前提 / Build requirement

GUI 由 `widget` 声明驱动，使用 Qt 6 Widgets。程序中的顶层 widget 会显示为窗口；在另一个 widget 块中嵌套声明的 widget 会成为子控件。3.1.0 没有在这里定义通用布局管理器语法；需要显式设置控件的尺寸和位置。

The GUI is declared with `widget` and implemented using Qt 6 Widgets. A top-level widget is shown as a window; a widget declared inside another widget block becomes its child. Version 3.1.0 does not define general layout-manager syntax here, so set control sizes and positions explicitly.

### 5.2 Widget 声明 / Widget declarations

```sand
//callback declarations/回调声明
declare func set()

//UI
widget Window begin
    property title = "Counter"
    property width = 360
    property height = 180

    widget Label begin
        property Ident = caption
        property text = "Ready"
        property x = 20
        property y = 20
        property width = 300
        property height = 30
    end

    widget Button begin
        property text = "Click"
        property x = 20
        property y = 70
        property width = 120
        property height = 36
        slot clicked >> set
    end
end

//Callback implementions/回调实现
func set() begin
    caption.text = "Clicked"
end
```

语法 / Syntax shape:

```text
widget WidgetType block
widget class WidgetClass [ : BaseWidgetType ] block
property propertyName = expression
slot signalName >> lambda (...) block
```

- 控件类型是大写名称；名称必须是运行时支持的类型之一。/ Widget type names are case-sensitive and must be supported by the runtime.
- `property` 只能在 widget 声明内部使用，后接 `name = expression`。/ `property` is used inside a widget declaration and takes `name = expression`.
- `property Ident = bareIdentifier` 为当前控件登记 SandScript 标识符，便于后续用 `identifier.property` 读写。右侧必须是裸标识符，不能是调用或其他表达式。/ `property Ident = bareIdentifier` registers the current widget under a SandScript identifier for later `identifier.property` access. The right side must be a bare identifier, not a call or other expression.
- `self` 表示当前 widget；在事件回调执行时也会指向发出信号的控件。/ `self` refers to the current widget; during an event callback it refers to the widget that emitted the signal.
- 嵌套 widget 块建立父子关系。Widget 之间没有通用的自动排版语法。/ Nested widget blocks establish parent-child relationships. There is no general automatic layout syntax between widgets.

### 5.3 内置控件类型 / Built-in widget types

3.1.0 运行时识别以下名称：

The 3.1.0 runtime recognizes these names:

`Window`, `Widget`, `Label`, `Button`, `TextBox`, `TextArea`, `CheckBox`, `RadioButton`, `ComboBox`, `Slider`, `ProgressBar`, `SpinBox`, `GroupBox`, `ListView`, `TableWidget`, `DateEdit`, `TabWidget`, `ScrollArea`, `Splitter`, `Frame`, `Dial`, `LCDNumber`, `Calendar`, `PlainText`, `TreeView`, `StackWidget`, `MenuBar`, `ToolBar`, `StatusBar`, `Image`, `Canvas`等。

`Window`, `Widget`, `Label`, `Button`, `TextBox`, `TextArea`, `CheckBox`, `RadioButton`, `ComboBox`, `Slider`, `ProgressBar`, `SpinBox`, `GroupBox`, `ListView`, `TableWidget`, `DateEdit`, `TabWidget`, `ScrollArea`, `Splitter`, `Frame`, `Dial`, `LCDNumber`, `Calendar`, `PlainText`, `TreeView`, `StackWidget`, `MenuBar`, `ToolBar`, `StatusBar`, `Image`, `Canvas` and so on.

其中 `Image` 使用标签控件承载图像；`Canvas` 是提供简单绘制属性的画布。/ `Image` is backed by a label widget; `Canvas` provides simple drawing properties.

### 5.4 常用属性 / Common properties

通过 `property name = value` 设置；已登记控件可通过 `id.name` 读取，通常也可通过 `id.name = value` 更新。属性名大小写敏感。

Set properties with `property name = value`. A registered widget can be read with `id.name` and is generally writable with `id.name = value`. Property names are case-sensitive.

| 属性 / Property | 类型与用途 / Type and use |
|---|---|
| `x`, `y`, `width`, `height` | 数值；位置和尺寸。/ Numbers; position and size.|
| `title` | 字符串；窗口标题，`GroupBox` 标题。/ String; window title or `GroupBox` title. |
| `text` | 字符串；标签、按钮、文本框等显示文字。/ String; text for labels, buttons, text inputs, and related controls. |
| `visible` 或 `isShow` | 数值 `0/1`；显示或隐藏。/ Number `0/1`; show or hide. |
| `enabled` | 数值 `0/1`；启用或禁用。/ Number `0/1`; enable or disable. |
| `value`, `minimum`, `maximum` | 数值；适用于 `Slider`、`ProgressBar`、`SpinBox`。/ Numbers; for `Slider`, `ProgressBar`, and `SpinBox`. |
| `checked` | 数值 `0/1`；适用于按钮、复选框、单选框。/ Number `0/1`; for buttons, check boxes, and radio buttons. |
| `currentIndex` | 数值；适用于 `ComboBox`、`TabWidget`。/ Number; for `ComboBox` and `TabWidget`. |
| `items` | 字符串数组，或逗号分隔字符串；适用于 `ComboBox`、`ListView`、`TableWidget`。/ Array of strings or comma-separated string; for `ComboBox`, `ListView`, and `TableWidget`. |
| `placeholderText`, `readOnly` | 字符串 / 数值 `0/1`；适用于 `TextBox`、`TextArea`。/ String / number `0/1`; for `TextBox` and `TextArea`. |
| `orientation` | `"horizontal"` 或 `"vertical"`；适用于 `Slider`。/ `"horizontal"` or `"vertical"`; for `Slider`. |
| `currentText`, `currentRow`, `currentColumn`, `rowCount`, `columnCount` | 选择状态或行列数；适用控件依名称而定。/ Selection state or row/column counts; applicable controls depend on the property. |
| `date` | `"YYYY-MM-DD"` 字符串；适用于 `DateEdit`。/ `"YYYY-MM-DD"` string; for `DateEdit`. |
| `pixmap` | 图像文件路径字符串；适用于 `Image`。/ Image file path string; for `Image`. |
| `anchorLeft`, `anchorRight`, `anchorTop`, `anchorBottom` | 数值 `0/1`；锚定父控件边缘。/ Number `0/1`; anchor to parent edges. |
| `anchorMargins` | 整数；锚定边距。/ Integer; anchor margin. |

表格中带“适用于”的属性在错误控件上设置会产生运行时错误。未列出的属性会尝试作为 Qt 动态属性写入；能否读取取决于 Qt 能否将该属性转换为 SandScript 数值或字符串。

Setting a control-specific property on the wrong widget type raises a runtime error. Other names are attempted as Qt dynamic properties; reading them depends on whether Qt can convert the value to a SandScript number or string.

### 5.5 自定义 Widget 类 / Custom widget classes

```sand
widget class Panel:Window begin
    export property title = "Tools"
    export property width = 480
    export property height = 300
    export signal closed

    export widget content begin
        property text = "Panel content"
    end
end

widget Panel {
    property title = "My panel"
}
```

`widget class Name[:BaseWidgetType] block` 定义可复用 widget 类；省略基类时默认继承 `Widget`。类体支持：

`widget class Name[:BaseWidgetType] block` defines a reusable widget class; omitting the base defaults to `Widget`. Its body supports:

- `export property name = expression`：实例化时设置导出属性。/ Sets an exported property when an instance is created.
- `export widget identifier block`：创建并命名一个导出子控件。/ Creates a named exported child widget.
- `export signal name`：语法会被解析，但 3.1.0 运行时尚未为它建立可连接的 Qt 信号。/ This syntax parses, but the 3.1.0 runtime does not yet create a connectable Qt signal for it.

基类名称必须是 Qt 运行时可创建的 widget 类型。不要把此语法误认为一般 SandScript `class` 的语法：`widget class` 是 GUI 声明。/ The base must be a widget type the Qt runtime can create. `widget class` is GUI declaration syntax, not the general SandScript `class`.

### 5.6 Qt 信号与槽 / Qt signals and slots

在当前 widget 块中，用 `slot` 连接当前控件的 Qt 信号。

Inside a widget block, `slot` connects a Qt signal from the current widget.

```sand
widget Button begin
    property text = "Submit"
    slot clicked >> lambda () begin
        outputLine("submitted")
    end
end
```

支持的信号如下 / Supported signals:

| 控件 / Widget | 信号 / Signals |
|---|---|
| `Button`, `CheckBox`, `RadioButton` | `clicked`, `pressed`, `released`, `toggled` |
| `Slider` | `valueChanged` |
| `SpinBox` | `valueChanged` |
| `TextBox` | `textChanged` |
| `ComboBox` | `currentIndexChanged`, `activated` |
| `ListView` | `currentRowChanged`, `currentItemChanged` |
| `TableWidget` | `currentCellChanged` |
| `DateEdit` | `dateChanged` |
| `TabWidget` | `currentChanged` |

Qt 信号回调不接收 Qt 的信号参数；无参最稳妥。回调内的 `self` 指向发信号的控件。/ Qt callback lambdas do not receive Qt signal arguments; a no-argument function is the safest form. Inside the callback, `self` is the signal-emitting widget.

SandScript 自定义对象则使用 `(object >> function)` 与 `emit object`，两种连接机制不要混淆。/ SandScript object signals instead use `(object >> function)` and `emit object`; do not confuse the two connection mechanisms.

### 5.7 GUI 对话框、计时器与画布 / GUI dialogs, timers, and canvas

Qt 构建提供以下函数 / Qt builds provide:

```sand
message_box(title, text)
confirmed = confirm_dialog(title, text)   // returns 0 or 1
path = open_file_dialog([title])
path = save_file_dialog([title])
text = input_dialog(title, prompt)

timerId = timer(intervalMs, callback)     // repeating; starts immediately
timer_start(timerId)
timer_stop(timerId)
timer_set_interval(timerId, intervalMs)
```

对话框参数必须是字符串；文件选择对话框的标题可省略。计时器回调可为函数或 lambda。Timer ID 是数字。以上功能需要 Qt Widgets 支持。

Dialog arguments must be strings; the file-dialog title is optional. A timer callback may be a function or lambda. Timer IDs are numbers. These features require Qt Widgets support.

`Canvas` 支持 `background`、`drawLine`、`drawRect`、`drawText`：

`Canvas` supports `background`, `drawLine`, `drawRect`, and `drawText`:

```sand
widget Canvas begin
    property width = 320
    property height = 200
    property background = "white"
    property drawLine = [10, 10, 200, 80]       // x1, y1, x2, y2
    property drawRect = [20, 40, 100, 60]       // x, y, width, height
    property drawText = [30, 130, "SandScript"] // x, y, text
end
```

这些绘制属性要求数组长度分别为 4、4、3；坐标必须可转换为整数，文字项必须是字符串。`background` 使用 Qt 可识别的颜色字符串。/ These drawing properties require arrays of lengths 4, 4, and 3 respectively; coordinates must convert to integers and the text item must be a string. `background` uses a Qt-recognized color string.

## 6. Worker 并发 / Worker concurrency

### 6.1 声明与调用 / Declaration and invocation

Worker 是以 `worker` 紧邻前缀声明的具名函数：

A worker is a named function declared with the `worker` prefix:

```sand
worker func calculate(extra = 3) begin
    sleep(200)
    return 40 + extra
end

task = calculate()
outputLine(worker_done(task))
result = wait(task)
outputLine(result)
```

`worker` 必须出现在 `func` 前；worker 声明必须有函数体。调用 worker 会立即返回一个 task，而不是同步返回函数结果。/ `worker` must immediately precede `func`; a worker declaration requires a body. Calling a worker immediately returns a task instead of synchronously returning the function result.

### 6.2 Task 与取消 / Tasks and cancellation

```sand
worker func countdown(n) begin
    for i in 0...n begin
        if (worker_cancelled()) begin
            return -1
        end
        sleep(20)
    end
    return n
end

task = countdown(100)
stop_worker(task)
result = wait(task)
```

| 函数 / Function | 作用 / Behavior |
|---|---|
| `worker_done(task)` | 返回数值 `1`（已结束）或 `0`。/ Returns numeric `1` when finished, otherwise `0`. |
| `wait(task)` | 等待并加入 worker 线程，返回其 `return` 值；worker 异常会在此处重新抛出。/ Joins the worker and returns its `return` value; a worker exception is rethrown here. |
| `stop_worker(task)` | 请求协作式取消；不是强制终止线程。/ Requests cooperative cancellation; it does not forcibly kill the thread. |
| `worker_cancelled()` | 在 worker 内检查当前 task 是否收到取消请求；返回 `1` 或 `0`。/ In a worker, checks whether its task was asked to cancel; returns `1` or `0`. |
| `worker_cancelled(task)` | 检查指定 task 是否收到取消请求。/ Checks whether a specified task has a cancellation request. |
| `sleep(ms)` | 以毫秒等待；等待期间会周期性检查当前 worker 的取消请求。/ Sleeps in milliseconds and periodically checks cancellation when called by a worker. |

取消是协作式的：任务必须执行到检查取消状态的运行时位置，或显式调用 `worker_cancelled()`，才能及时响应。`stop_worker` 返回后不代表任务已结束；用 `worker_done` 检查或 `wait` 回收。/ Cancellation is cooperative: a task must reach a runtime cancellation check or call `worker_cancelled()` to respond promptly. Returning from `stop_worker` does not mean the task has finished; check with `worker_done` or join it with `wait`.

worker 在独立线程中运行，并在启动时复制可见变量；worker 内赋值被隔离，不应依赖它修改调用线程的共享变量。通过 `return` 与 `wait(task)` 传回结果。不要让 worker 操作 GUI 控件。

A worker runs on a separate thread with a snapshot of visible variables taken at launch; its assignments are isolated, so do not rely on it mutating the caller's variables. Return data with `return` and `wait(task)`. Do not manipulate GUI widgets from a worker.

## 7. Import 与预处理器 include / Imports and preprocessor includes

SandScript 3.1.0 有两种容易混淆的文件复用机制：运行时 `from ... import` 与预处理器 `#include`。它们的路径基准和作用域不同。

SandScript 3.1.0 has two distinct file-reuse mechanisms: runtime `from ... import` and preprocessor `#include`. They differ in path resolution and scope.

### 7.1 运行时模块导入 / Runtime module imports

导入整个文件 / Import a whole file:

```sand
from "math_helpers.sand" import
```

只导入指定顶层名称 / Import selected top-level names:

```sand
from "math_helpers.sand" import {
    square, PI
}

// The equivalent begin/end form:
from "math_helpers.sand" import begin
    square, PI
end
```

规则与语义 / Rules and behavior:

- 文件名必须是字符串字面量。/ The filename must be a string literal.
- 全量形式是 `from "path" import`，末尾分号可写可不写。模块在全局作用域执行，其顶层定义进入全局环境。/ The whole-file form is `from "path" import`, with an optional trailing semicolon. The module executes in the global scope and its top-level definitions enter the global environment.
- 选择形式使用 `{name, ...}` 或 `begin name, ... end`。仅指定顶层名称被复制到当前导入作用域；名称不存在时会报错。/ The selective form uses `{name, ...}` or `begin name, ... end`. Only the named top-level values are copied into the current import scope; a missing name is an error.
- 选择导入时模块先在隔离的模块作用域中执行，该作用域可读取全局变量，但模块顶层赋值不会自动全部暴露。/ With selective import, the module first executes in an isolated module scope that can read globals; its top-level assignments are not all automatically exposed.
- 路径按进程当前工作目录解析，不是相对当前 `.sand` 文件或解释器可执行文件。确保从预期目录启动程序，或使用明确路径。/ Paths are resolved relative to the process working directory, not the current `.sand` file or interpreter executable. Launch from the intended directory or use an explicit path.
- 全量导入执行于全局作用域，即使导入语句写在其他块中；选择导入则写入当前作用域。/ Whole-file imports execute in the global scope even if written in another block; selective imports write into the current scope.
- 该导入语法不提供 `as` 别名或点号模块名。/ This import syntax does not provide `as` aliases or dotted module names.

### 7.2 预处理器文件包含 / Preprocessor file inclusion

```sand
#include helpers.sand
#from ; include common.sand
#from ..\shared include math.sand
```

这些是独占一行的预处理指令，不是运行时语句：

These are whole-line preprocessor directives, not runtime statements:

- `#include filename`：相对解释器可执行文件所在目录查找文件。/ Looks for the file relative to the interpreter executable directory.
- `#from directory include filename`：相对指定目录查找；`#from ; include filename` 使用解释器目录。/ Looks relative to the specified directory; `#from ; include filename` uses the interpreter directory.
- 同一路径在一次预处理过程中只包含一次。找不到文件会输出预处理错误。/ A path is included only once per preprocessing pass. A missing file reports a preprocessor error.

若需要从当前 `.sand` 文件的运行时目录定位模块，请优先确认启动工作目录；`#include` 并不使用 `from "..." import` 的路径规则。/ If a runtime module must be found relative to the `.sand` file, verify the launch working directory; `#include` does not use the runtime import path rules.

## 8. 预处理指令 / Preprocessor directives

预处理指令以行首（可有空格）的 `#` 开始。它们在 SandScript 解析前处理。

Preprocessor directives start with `#` at the beginning of a line (leading spaces are allowed). They are processed before SandScript parsing.

### 8.1 宏与符号 / Macros and symbols

```sand
#define GREETING
"Hello"
#enddef

outputLine(GREETING)

#inline FEATURE_X
#ifdef FEATURE_X
    outputLine("feature enabled")
#else
    outputLine("feature disabled")
#endif
```

- `#define NAME` 到 `#enddef` 之间的内容定义宏；宏按标识符边界在行中展开。/ Content between `#define NAME` and `#enddef` defines a macro; expansion is performed in lines at identifier boundaries.
- `#inline NAME` 声明一个预处理符号；`#inline NAME=text` 同时定义替换文本。/ `#inline NAME` declares a preprocessor symbol; `#inline NAME=text` also defines replacement text.
- 条件指令为 `#ifdef NAME`、`#ifndef NAME`、`#elif NAME`、`#else`、`#endif`；`#elif` 检查符号是否已定义。/ Conditional directives are `#ifdef NAME`, `#ifndef NAME`, `#elif NAME`, `#else`, and `#endif`; `#elif` checks whether a symbol is defined.

宏展开是简单文本替换，不是带参数宏；避免将宏名用作字符串片段或其他需要保持原文的文本。/ Macro expansion is simple text substitution, not a parameterized macro system; avoid using macro names in string fragments or other text that must remain unchanged.

### 8.2 类私有标识符辅助指令 / Class-private identifier helper

```sand
class Counter begin
    #private value

    func init(v) begin
        value = v
    end
end
```

`#private name[, name ...]` 是预处理器标识符重写辅助功能，要求在 `begin/end` 形式的类中使用；它会把列出的标识符改写为带类名的内部名称。它不是运行时访问控制机制，也不是 `public/private` 修饰符。

`#private name[, name ...]` is a preprocessor identifier-rewriting helper and is intended for classes written with `begin/end`. It rewrites listed identifiers to class-qualified internal names. It is not runtime access control and is not a `public`/`private` modifier.

## 9. 内置函数速查 / Built-in function reference

以下名称由 3.1.0 解释器实现；GUI 专属函数需要 Qt Widgets。参数类型错误或参数个数错误时可能产生运行时错误。

The following names are implemented by the 3.1.0 interpreter; GUI-only functions require Qt Widgets. Invalid argument counts or types may raise runtime errors.

### 9.1 输入、输出、转换与时间 / I/O, conversion, and time

| 函数 / Function | 形式与说明 / Signature and behavior |
|---|---|
| `output(expression)` | 输出一个表达式，不自动换行。/ Prints one expression without a newline. |
| `outputLine(...)` | 输出零个或多个表达式并换行。/ Prints zero or more expressions, then a newline. |
| `input()` | 读取一行输入，返回字符串。/ Reads a line and returns a string. |
| `prminput(prompt)` | 先输出提示，再读取一行字符串。/ Prints a prompt, then reads a string. |
| `number(string)` | 将数字字符串转换为数值；无效文本报错。/ Converts a numeric string; invalid text errors. |
| `string(value)` | 将值转换为字符串。/ Converts a value to a string. |
| `setOutputColor(name)` | 设置控制台颜色；支持 `Red`, `Yellow`, `Green`, `Cyan`, `Magenta`, `BrightGreen`, `BrightRed`, `Reset`, `White`。/ Sets console color; accepts the listed names. |
| `time()` | Unix 时间秒数。/ Unix time in seconds. |
| `time_ms()` | Unix 时间毫秒数。/ Unix time in milliseconds. |
| `args()` | 返回命令行参数字符串数组。/ Returns command-line arguments as a string array. |

注意：解释器运行时分派的转换函数名是 `number` 和 `string`；不要仅凭编辑器高亮或旧示例中的 `tonum`/`tostring` 拼写判断它们是 3.1.0 运行时别名。/ Note: the runtime dispatches conversion calls as `number` and `string`; do not assume `tonum`/`tostring` spellings seen in syntax highlighting or older examples are 3.1.0 runtime aliases.

### 9.2 数学、数组与字符串 / Math, arrays, and strings

| 函数 / Function | 形式与说明 / Signature and behavior |
|---|---|
| `len(value)` | 字符串、数组或 range 的长度。/ Length of a string, array, or range. |
| `conc(array, value)` | 返回新数组：追加一个值，或追加另一个数组的全部元素。/ Returns a new array with a value appended, or all elements of another array appended. |
| `pi()` | 圆周率数值。/ The value of pi. |
| `sqrt(number)` | 平方根；负数报错。/ Square root; negative input errors. |
| `cbrt(number)` | 立方根。/ Cube root. |
| `abs(number)` | 绝对值。/ Absolute value. |
| `pow(base, exponent)` | 幂运算。/ Exponentiation. |
| `sleep(milliseconds)` | 等待指定毫秒数；worker 中可响应取消。/ Sleeps for the given milliseconds; cancellation-aware in a worker. |

### 9.3 文件、插件与系统调用 / Files, plugins, and system

```sand
text = read_file("input.txt")
ok = write_file("output.txt", text)

stream = file_open("data.txt", "r") // modes: "r", "w", "a"
line = file_read(stream)
file_close(stream)

plugin = load_plugin("plugin.dll")
result = plugin_call(plugin, "functionName", "arguments")
unload_plugin(plugin)
```

- `read_file(path)` 返回全部文件内容；`write_file(path, text)` 截断并写入，返回数值成功标志。/ `read_file(path)` returns the full file; `write_file(path, text)` truncates and writes, returning a numeric success flag.
- `file_open(path, mode)` 返回数字 stream ID；模式为 `"r"`、`"w"`、`"a"`。配合 `file_read(id)`、`file_write(id, text)`、`file_close(id)`。/ `file_open(path, mode)` returns a numeric stream ID; modes are `"r"`, `"w"`, and `"a"`. Use with `file_read(id)`, `file_write(id, text)`, and `file_close(id)`.
- 插件调用依赖平台动态库并要求导出 `sand_plugin_call`；参数/结果按字符串传递。/ Plugin calls use a platform dynamic library exporting `sand_plugin_call`; arguments and results are strings.
- `system(command)` 将字符串交给操作系统执行；请只对可信输入使用。/ `system(command)` passes a string to the operating system; use only with trusted input.

## 10. HTTP请求/HTTP requests
函数`httpGet(url)` 与 `httpPost(url, body)`同步式发起HTTP请求并以字符串形式返回请求体，超时时长为30秒，不合法的URL将产生错误/The built-in `httpGet(url)` and `httpPost(url, body)` functions make synchronous HTTP/HTTPS requests and return the response body as a string. httpPost sends its body as UTF-8 text. Requests time out after 30 seconds; invalid URLs and network or HTTP errors are reported as runtime errors.

## 11. 紧凑语法总览 / Compact grammar overview

下列 EBNF 用于概览；具体细节以本手册各节和 3.1.0 解析器行为为准。`block` 可以使用 `begin/end` 或 `{}`。

The EBNF below is an overview; consult the sections above for details and implementation-specific behavior. A `block` may use `begin/end` or `{}`.

```text
program        ::= { statement }
block          ::= "begin" { statement } "end"
                 | "{" { statement } "}"

statement      ::= if | while | for | function | worker_function
                 | class | namespace | import | switch
                 | return | break | continue | assignment
                 | widget | emit_statement | output_statement
                 | expression_statement
output_statement ::= "output" "(" expression ")"
emit_statement ::= "emit" expression

if             ::= "if" "(" expression ")" block
                   [ "else" (if | block) ]
while          ::= "while" "(" expression ")" block
for            ::= "for" IDENT "in" expression block
function       ::= "func" IDENT "(" [parameters] ")" block
worker_function ::= "worker" "func" IDENT "(" [parameters] ")" block
parameters     ::= parameter { "," parameter }
parameter      ::= IDENT [ "=" expression ] | "..." IDENT

class          ::= "class" IDENT [ ":" IDENT ] block
class_method   ::= [ "static" ] "func" IDENT "(" [parameters] ")" block
namespace      ::= "namespace" IDENT block
forward_decl   ::= ("declare" | "forward")
                   ( "func" IDENT "(" [parameters] ")"
                   | "class" IDENT [ ":" IDENT ] )

import         ::= "from" STRING "import"
                   [ ";" | "{" [name_list] "}"
                   | "begin" [name_list] "end" ]
name_list      ::= IDENT { "," IDENT }

switch         ::= "switch" "(" expression ")" block
branch         ::= "case" pattern [ "if" expression ] ":" statement
                 | "default" [ "if" expression ] ":" statement
pattern        ::= primary { ("and" | "&&") primary }
                   { ("or" | "||") pattern }

widget         ::= "widget" IDENT block
widget_class   ::= "widget" "class" IDENT [ ":" IDENT ] block
widget_member  ::= "property" IDENT "=" expression
                 | "slot" IDENT ">>" expression
                 | widget
widget_class_member ::= "export" "property" IDENT "=" expression
                      | "export" "widget" IDENT block
                      | "export" "signal" IDENT

expression     ::= logic_or
logic_or       ::= logic_and { ("or" | "||") logic_and }
logic_and      ::= range { ("and" | "&&") range }
range          ::= comparison [ "..." comparison ]
comparison     ::= additive { ("==" | "!=" | "<" | ">" | "<=" | ">=") additive }
additive       ::= product { ("+" | "-") product }
product        ::= unary { ("*" | "/") unary }
unary          ::= ("-" | "!" | "not") unary | primary
primary        ::= NUMBER | STRING | IDENT | "(" expression ")"
                 | array | dictionary | range_call | lambda | "input" "(" ")"
                 | call | index | member_access | new_object | super
array          ::= "[" [ expression { "," expression } ] "]"
dictionary     ::= "{" [ expression ":" expression
                         { "," expression ":" expression } ] "}"
range_call     ::= "range" "(" expression "," expression
                          [ "," expression ] ")"
lambda         ::= "lambda" "(" [parameters] ")" block
new_object     ::= "new" IDENT "(" [arguments] ")"
```

## 12. 3.1.0 实现提示 / 3.1.0 implementation notes

- GUI、对话框和 timer 能否使用取决于程序是否以 Qt Widgets 支持构建。/ Availability of GUI, dialogs, and timers depends on a Qt Widgets-enabled build.
- 运行时 `from ... import` 与预处理器 `#include` 是不同机制；不要混用路径假设。/ Runtime `from ... import` and preprocessor `#include` are separate mechanisms; do not assume they resolve paths alike.
- Worker 的停止是协作式取消；task 应使用 `wait` 回收，程序退出时解释器也会等待 worker。/ Worker cancellation is cooperative; use `wait` to join a task, and the interpreter also joins workers during shutdown.
- `--help` 输出的语法摘要与解析器实现并非每个边角都完全等价；本手册特别标明了源码可验证的限制。/ The syntax summary printed by `--help` is not identical to every parser edge case; this guide calls out implementation details that can be verified in the source.
