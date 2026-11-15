Welcome to the SandScript-Language wiki!

# QSandScript 语法指南 / QSandScript Language Guide

---

## 1. 基本约定 / Basic Conventions

### 代码块 / Blocks

代码块可使用 `begin ... end` 或 `{ ... }`。函数、条件语句、循环、类、命名空间和 widget 声明都使用代码块。

Blocks can use either `begin ... end` or `{ ... }`. Functions, conditionals, loops, classes, namespaces, and widget declarations all use blocks.

```sand
if (x > 0) begin
    outputLine("positive")
end

while (x > 0) {
    x -= 1
}
```

语句通常以分号结束。解析器在语句结束符、块结束符或换行处也允许省略分号。

Statements normally end with a semicolon. The parser also permits omission before a statement boundary, block terminator, or newline.

### 注释、标识符和字面量 / Comments, Identifiers, and Literals

单行注释以 `//` 开始。标识符可包含字母、数字和下划线，不能以数字开头；实现也接受非 ASCII 标识符字符。

Single-line comments begin with `//`. Identifiers may contain letters, digits, and underscores and cannot begin with a digit; non-ASCII identifier characters are also accepted.

```sand
// 这是注释 / This is a comment
user_name = "Sam"
count = 12
```

数字和字符串是常用字面量。字符串支持 `\n`、`\\` 和 `\"` 等转义。`true` 和 `false` 在当前实现中分别表示数值 `1` 和 `0`，不是独立的布尔类型。

Numbers and strings are common literals. Strings support escapes such as `\n`, `\\`, and `\"`. In the current implementation, `true` and `false` evaluate to the numbers `1` and `0`; they are not a separate Boolean type.

```sand
message = "Hello\nSand"
enabled = true   // 等同于 1 / equivalent to 1
```

---

## 2. Qt GUI 控件 / Qt GUI Widgets

### 控件声明与嵌套 / Declaring and Nesting Widgets

基本形式是 `widget 控件类型 { ... }`。嵌套的 widget 会成为父控件的子控件。常见属性通过 `property 名称 = 表达式;` 设置。

The basic form is `widget Type begin ... end`. Nested widgets become children of their parent. Common properties are set with `property name = expression;`.

```sand
widget Window {
    property Ident = window;
    property title = "Hello World!";
    property width = 640;
    property height = 400;

    widget Label {
        property Ident = greeting;
        property x = window.width / 2;
        property y = window.height / 2;
        property text = "Hello World!";
    }
}
```

当前支持的控件类型：

Currently supported widget types:

`Window`, `Widget`, `Label`, `Button`, `TextBox`, `TextArea`, `CheckBox`, `RadioButton`, `ComboBox`, `Slider`, `ProgressBar`, `SpinBox`, `GroupBox`, `ListView`, `TableWidget`, `DateEdit`, `TabWidget`.

`TabWidget` 中嵌套的控件会被作为标签页添加。其他嵌套控件会成为父控件的子控件；控件位置通常通过 `x`、`y` 等属性指定。

Widgets nested inside a `TabWidget` are added as tab pages. Other nested widgets become children of their parent; their positions are generally set with properties such as `x` and `y`.

### `Ident`、`self` 与依赖跟踪 / `Ident`, `self`, and Dependency Tracking

`property Ident = 名称;` 为控件注册标识符，右侧写不带引号的标识符。后续可以通过 `名称.属性` 访问控件属性。标识符应保持唯一，并在引用前声明。

`property Ident = name;` registers a widget identifier; write the identifier without quotes. Its properties can then be accessed as `name.property`. Identifiers should be unique and declared before they are referenced.

当属性表达式引用已注册控件的属性时，运行时会追踪依赖关系，并在相关控件属性变化后重新计算依赖属性。例如，窗口尺寸变化时，引用 `window.width` 或 `window.height` 的位置表达式可以随之更新。

When a property expression references a registered widget property, the runtime tracks that dependency and recalculates dependent properties when the referenced property changes. For example, position expressions using `window.width` or `window.height` can update when the window is resized.

`self` 表示当前控件：在控件属性表达式中指正在构建的控件，在 Qt 槽回调中指触发该回调的控件。

`self` refers to the current widget: in a widget property expression it is the widget being created; in a Qt slot callback it is the widget that triggered the callback.

```sand
widget Button {
    property Ident = action;
    property y = window.height / 2 - self.height;
    property text = "Show label";

    slot clicked >> lambda () {
        greeting.isShow = true;
        self.enabled = false;
    }
}
```

### 常见控件属性 / Common Widget Properties

具体可用属性取决于控件类型。常见属性包括：

Available properties depend on the widget type. Common properties include:

| 属性 / Property | 用途 / Purpose |
|---|---|
| `x`, `y` | 控件位置 / Widget position |
| `width`, `height` | 控件尺寸 / Widget size |
| `isShow`, `visible` | 显示或隐藏控件 / Show or hide the widget |
| `enabled` | 启用或禁用控件 / Enable or disable the widget |
| `title` | 窗口标题；也用于 `TabWidget` 页面的标签文字 / Window title; also used as a tab page label |
| `text` | 文本或标签内容，适用于支持文本的控件 / Text or label content, for widgets that support text |
| `value`, `minimum`, `maximum` | 数值控件的值和范围 / Value and range for numeric widgets |
| `checked` | 复选框或单选按钮状态 / Check or radio button state |
| `items` | 列表或选项内容；可用字符串数组或逗号分隔字符串 / List or choice items; accepts a string array or comma-separated string |

部分控件还有专用属性，例如：

Some widgets also have type-specific properties, for example:

- `TextBox`、`TextArea`：`placeholderText`、`readOnly`。
- `ComboBox`：`currentIndex`、`currentText`。
- `ListView`：`currentRow`、`currentText`。
- `TableWidget`：`rowCount`、`columnCount`、`currentRow`、`currentColumn`。
- `DateEdit`：`date`，使用 ISO 日期字符串。
- `Slider`：`orientation`，可设为 `horizontal` 或 `vertical`。
- `TabWidget`：`currentIndex`。

`weith` 是 `width` 的兼容拼写；新代码应使用 `width`。

`weith` is accepted as a compatibility alias for `width`; new code should use `width`.

### Qt 槽 / Qt Slots

在控件声明内部用 `slot 信号名 >> funcname` 连接 Qt 信号。回调中的 `self` 指向发送该信号的控件。当前 Qt 回调不向 lambda 传递 Qt 信号参数。

Use `slot signalName >> funcname` inside a widget declaration to connect a Qt signal. In the callback, `self` refers to the widget that emitted the signal. Qt signal arguments are not passed to the lambda by the current callback implementation.

常见支持信号包括：

Commonly supported signals include:

- 按钮类 / Buttons: `clicked`, `pressed`, `released`, `toggled`
- `Slider`: `valueChanged`
- `SpinBox`: `valueChanged`
- `TextBox`: `textChanged`
- `ComboBox`: `currentIndexChanged`, `activated`
- `ListView`: `currentRowChanged`, `currentItemChanged`
- `TableWidget`: `currentCellChanged`
- `DateEdit`: `dateChanged`
- `TabWidget`: `currentChanged`

支持的信号随控件类型而异。不要在 worker 线程中直接操作 Qt 控件；Qt GUI 操作应留在 GUI 线程。

Supported signals vary by widget type. Do not manipulate Qt widgets directly from a worker thread; Qt GUI operations should remain on the GUI thread.

---

## 3. `import` 导入模块 / Importing Modules

### 完整导入 / Importing a Module

```sand
from "utils.sand" import
```

不带名称列表的导入会在全局作用域执行模块代码。模块路径由进程当前工作目录解析；也可以使用绝对路径。

An import without a name list executes the module code in the global scope. The path is resolved from the process’s current working directory; an absolute path can also be used.

### 选择性导入 / Selective Import

```sand
from "math_utils.sand" import {add, PI }
```

也可以用 `begin ... end` 写名称列表：

A name list can also use `begin ... end`:

```sand
from "math_utils.sand" import begin
    add, PI
end
```

选择性导入会执行模块，然后把指定的顶层名称绑定到当前作用域；未找到文件或导出名称会产生运行时错误。模块顶层代码仍会执行，因此选择性导入不代表只运行被选中的定义。

A selective import executes the module and then binds the requested top-level names into the current scope. A missing file or exported name causes a runtime error. Top-level module code still runs, so selective import does not mean that only the selected definitions are executed.

`import` 与预处理阶段的文件包含不是同一机制。模块相对路径不会自动按导入文件所在目录解析；需要时请使用明确的相对工作目录路径或绝对路径。

`import` is distinct from preprocessing-time file inclusion. Module paths are not automatically resolved relative to the importing file; use a path relative to the process working directory or an absolute path as needed.

---

## 4. `worker` 并发任务 / Worker Tasks

### 声明与调用 / Declaration and Invocation

```sand
worker func calculate(n) begin
    sleep(100);
    return n * n;
end

task = calculate(12);
```

调用 `worker` 函数会启动异步任务并返回任务句柄。`worker` 函数支持普通函数使用的参数形式，包括默认参数和 `...rest`。

Calling a `worker` function starts an asynchronous task and returns a task handle. Worker functions support the same parameter forms as regular functions, including default parameters and `...rest`.

### 检查完成与等待结果 / Checking Completion and Waiting for Results

```sand
if (worker_done(task)) begin
    outputLine(wait(task));
end

result = wait(task);
```

- `worker_done(task)`：任务完成时返回数值 `1`，否则返回 `0`。
- `wait(task)`：等待任务结束并返回 worker 的 `return` 值；worker 执行失败时，等待操作会重新抛出异常。

- `worker_done(task)`: returns `1` when the task has completed and `0` otherwise.
- `wait(task)`: waits for completion and returns the worker’s `return` value; if the worker fails, the wait rethrows its exception.

worker 启动时会获得当时可见变量的作用域快照。对普通变量的赋值不会自动写回调用方作用域；不要假定 worker 与主线程共享可安全修改的状态。解释器退出时会等待其启动的 worker 线程结束；当前没有取消任务的语法。

A worker receives a snapshot of the variables visible when it starts. Assignments to ordinary variables are not automatically written back to the caller’s scope; do not assume that workers share safely mutable state with the main thread. The interpreter waits for its worker threads when it exits; there is no task-cancellation syntax.

---

## 5. 表达式与集合 / Expressions and Collections

### 运算符 / Operators

常用算术运算符为 `+`、`-`、`*`、`/`；比较运算符为 `==`、`!=`、`<`、`<=`、`>`、`>=`。逻辑运算支持 `and`、`or`、`not`，也支持 `&&`、`||`、`!`。

Common arithmetic operators are `+`, `-`, `*`, and `/`; comparison operators are `==`, `!=`, `<`, `<=`, `>`, and `>=`. Logical operations support `and`, `or`, `not`, as well as `&&`, `||`, and `!`.

赋值支持 `=`、`+=`、`-=`、`*=`、`/=`；简单变量也支持 `++` 和 `--`。点号用于成员访问，方括号用于索引。

Assignments support `=`, `+=`, `-=`, `*=`, and `/=`; simple variables also support `++` and `--`. Use dot notation for member access and square brackets for indexing.

### 数组、字典和范围 / Arrays, Dictionaries, and Ranges

```sand
values = [10, 20, 30];
person = {name: "Ada", age: 30};
first = values[0];

for (n in 1 ... 5) begin
    outputLine(n);
end
```

`...` 创建惰性范围，结束值不包含在范围内。也可以使用 `range(start, end)` 或 `range(start, end, step)`。范围可以与数组一样用于 `for` 遍历。

`...` creates a lazy range whose end value is exclusive. You can also use `range(start, end)` or `range(start, end, step)`. Ranges can be iterated with `for`, like arrays.

---

## 6. 条件、循环与控制流 / Conditionals, Loops, and Control Flow

### 条件与循环 / Conditionals and Loops

```sand
if (score >= 60) begin
    outputLine("pass");
end else begin
    outputLine("retry");
end

while (count < 3) begin
    count++;
end

for (item in values) begin
    outputLine(item);
end
```

`if` 和 `while` 条件写在圆括号中。`for` 使用 `for (名称 in 可迭代值)` 的形式。循环体内可使用 `break` 和 `continue`。

Write `if` and `while` conditions in parentheses. A `for` loop uses `for (name in iterable)`. Use `break` and `continue` inside loops.

### `switch` / Switch Statements

```sand
switch (code) begin
    case 1:
        outputLine("one");
    case 2 if (ready):
        outputLine("two and ready");
    default:
        outputLine("other");
end
```

`switch` 支持 `case`、`default` 和可选的 `if` guard。每个分支后写一条语句；若需要多条语句，可用块包起来。

`switch` supports `case`, `default`, and an optional `if` guard. Each branch takes a statement; wrap multiple statements in a block.

### 函数与返回值 / Functions and Return Values

```sand
func greet(name, prefix = "Hello", ...extras) begin
    outputLine(prefix + " " + name);
    return name;
end

value = greet("Ada");
```

参数可有默认值；`...名称` 收集剩余参数。`return` 返回表达式的值。函数调用使用 `name(arguments)`。

Parameters may have default values; `...name` collects remaining arguments. `return` returns the value of its expression. Call functions with `name(arguments)`.

Lambda 使用 `lambda (参数) begin ... end`：

A lambda uses `lambda (parameters) begin ... end`:

```sand
callback = lambda (value) begin
    outputLine(value);
end
```

---

## 7. 类、命名空间与普通信号 / Classes, Namespaces, and Sand Signals

### 类与对象 / Classes and Objects

```sand
class Counter begin
    func init(start = 0) begin
        self.value = start;
    end

    func increment() begin
        self.value += 1;
    end

    static func zero() begin
        return 0;
    end
end

counter = new Counter(5);
counter.increment();
```

使用 `class 名称` 定义类，`new 类名(参数)` 创建对象。实例方法会隐式接收 `self`；构造初始化方法名为 `init`。类可继承其他类，例如 `class Child: Parent begin ... end`。静态方法用 `static func` 声明。

Define a class with `class Name`; create an object with `new ClassName(arguments)`. Instance methods receive `self` implicitly; the initializer is named `init`. A class can inherit from another class, for example `class Child: Parent begin ... end`. Declare static methods with `static func`.

### 命名空间 / Namespaces

`namespace 名称 begin ... end` 将其内容组织在一个命名空间中。命名空间适合分组名称；与选择性 `import` 相比，它不会把所选名称逐一导入当前作用域。

`namespace Name begin ... end` groups its contents in a namespace. Namespaces help organize names; unlike selective `import`, they do not import selected names individually into the current scope.

### Sand 信号连接 / Sand Signal Connections

表达式支持 `>>` 连接和 `!>` 断开连接；`!> all` 用于断开全部连接。`emit 名称;` 用于发出信号。

Expressions support `>>` to connect and `!>` to disconnect; `!> all` disconnects all connections. Use `emit name;` to emit a signal.

---

## 8. 常用内建函数 / Common Built-in Functions

| 函数 / Function | 说明 / Description |
|---|---|
| `output(...)` | 输出内容，不自动换行 / Output without a trailing newline |
| `outputLine(...)` | 输出内容并换行 / Output followed by a newline |
| `input()` | 读取输入 / Read input |
| `len(value)` | 获取字符串、数组或范围长度 / Get the length of a string, array, or range |
| `conc(array, value)` | 将值或数组拼接到数组后 / Append a value or array to an array |
| `tonum(text)` | 将字符串转换为数字 / Convert a string to a number |
| `tostring(value)` | 将值转换为字符串 / Convert a value to a string |
| `abs(x)`, `sqrt(x)`, `cbrt(x)` | 数值函数 / Numeric functions |
| `pow(base, exp)` | 幂运算 / Exponentiation |
| `pi()` | 返回圆周率近似值 / Return an approximation of pi |
| `time()`, `time_ms()` | 当前 Unix 时间（秒或毫秒）/ Current Unix time in seconds or milliseconds |
| `sleep(ms)` | 暂停当前线程指定毫秒 / Pause the current thread for the given milliseconds |
| `worker_done(task)`, `wait(task)` | 检查 worker 或等待其结果 / Check a worker or wait for its result |

`system(command)` 会调用系统命令，应谨慎处理外部输入，避免将不可信字符串拼接进命令。

`system(command)` invokes a system command. Use it carefully; avoid constructing commands by concatenating untrusted input.` or `end`.