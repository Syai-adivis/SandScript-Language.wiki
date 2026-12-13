# SandScript 语法说明 / SandScript Syntax Guide

> 本文提供简体中文和英文版本。 / This document is available in Simplified Chinese and English.

> 本文依据 `G:\Programming Files\Sand` 中的词法分析器、语法解析器和测试示例编写。SandScript 仍在演进；遇到本文未列出的语法时，请以当前解释器实现为准。

## 1. 最小程序

```sand
// hello.sand
name: string = "SandScript"
outputLine("你好，" + name)
```

## 2. 词法基础

### 标识符、数字与字符串

- 标识符以字母、下划线或非 ASCII 字符开头，之后可包含数字；大小写不同的名称视为不同标识符。
- 数字字面量支持整数和带小数点的十进制数，如 `42`、`3.14`。负号是一元运算符，例如 `-2`。
- 字符串使用双引号。支持转义 `\n`、`\r`、`\t`、`\a`、`\\`、`\"` 和 Unicode 码点 `\u<十六进制>`，例如 `"\u<4E2D>"`。
- 正则字面量使用 `@` 作界定符，例如 `@\d+@`；若模式内需要字面量 `@`，可用反斜线转义。
- `true`、`false` 分别作为数值 `1`、`0` 处理；`null` 表示空值。

### 注释和语句结束

```sand
// 这是单行注释
answer = 42;  // 同一行也可写注释
```

支持 `//` 单行注释。多数语句可用分号结束，也可在语句结束后换行省略分号；同一行连续写多条语句时应使用 `;`。建议团队选用一种一致风格。

## 3. 代码块、变量与赋值

代码块可使用花括号，也可使用 `begin` / `end`，两种形式不可混用配对：

```sand
if (ready) {
    outputLine("开始")
}

while (count > 0) begin
    count--
end
```

变量无需预先声明；也可在首次赋值时注明类型。变量必须有初始值：

```sand
count: number = 3
message: string = "完成"
items: array = [1, 2, 3]
options: dict = {"theme": "dark"}
count = count + 1
count += 1
items[0] = 10
options.set("theme", "light")
```

支持 `=`, `+=`, `-=`, `*=`, `/=`, `++`, `--`。索引赋值也支持复合赋值；成员可使用 `=` 赋值。变量类型注解会参与静态检查；未注明类型的变量按动态类型处理。

当前静态类型名称：

| 类型 | 别名 / 说明 |
|---|---|
| `number` | `num`；数值类型，`bool` / `boolean` 也映射为数值类型 |
| `string` | `str` |
| `array` | 数组 |
| `dict` | 字典 |
| `range` | 范围 |
| `function` | 函数或 lambda |
| `object` | 类实例 |
| `task` | worker 任务 |
| `regex` | 正则表达式 |
| `unit` | 无值 / 空值类型 |
| `dyna` | `dynamic`；动态类型 |

## 4. 条件、循环与分支

### 条件与循环

```sand
if (score >= 60) begin
    outputLine("通过")
end else if (score >= 0) {
    outputLine("未通过")
} else {
    outputLine("无效分数")
}

while (index < 3) {
    index++
}

for item in items begin
    outputLine(item)
end
```

- `if`、`while` 的条件必须放在括号中。
- `for` 采用 `for 名称 in 可迭代值` 形式；当前可迭代值须为数组或数值范围，不是 C 风格的三段式 `for`。
- 循环中可使用 `break` 和 `continue`。

### 数值范围

```sand
for i in 0...5 {
    outputLine(i)
}

for i in range(2, 10, 2) {
    outputLine(i)
}
```

`起点...终点` 创建步长为 1 的范围；`range(起点, 终点[, 步长])` 可指定步长。终点不包含在范围内；步长不能为 0。

### `switch`

```sand
switch (status) begin
case 0: outputLine("等待")
case 1 if ready: outputLine("运行")
default: outputLine("其他")
end
```

每个 `case` 或 `default` 后使用冒号，并提供一条语句。`case` 可带 `if` 守卫条件；一个 `switch` 最多有一个 `default`。

## 5. 表达式与运算符

从高到低的解析优先级如下（同一组通常从左向右组合，幂运算 `^` 从右向左组合）：

| 优先级 | 运算符 | 用途 |
|---|---|---|
| 最高 | 函数调用 `f(x)`、索引 `a[i]`、成员访问 `obj.name` / `obj.method()`、括号 | 调用、访问和分组 |
|  | 一元 `-`、`!`、`not` | 负数、逻辑非 |
|  | `^` | 幂运算 |
|  | `*`、`/` | 乘、除 |
|  | `+`、`-` | 加、减；`+` 也可用于字符串拼接 |
|  | `==`、`!=`、`<`、`<=`、`>`、`>=`、`->` | 比较；`->` 用于字符串与正则的匹配 |
|  | `...` | 范围表达式 |
|  | `&&`、`and` | 逻辑与 |
| 最低 | `||`、`or` | 逻辑或 |

示例：

```sand
result = 2 + 3 * 4
isMatch = "item-42" -> @item-\d+@
ok = (count > 0) and (count < 10)
```

赋值是语句，不是可嵌套的表达式。当前没有三元 `?:` 运算符，也没有 `%` 取余运算符。

## 6. 数组、字典和调用

```sand
emptyList = []
numbers = [1, 2, 3]
emptyMap = {}
user = {"name": "Lin", "active": true}

first = numbers[0]
name = user["name"]
user["name"] = "Kai"
length = numbers.length()
```

- 数组使用 `[...]`，字典使用 `{键: 值, ...}`；均可为空。
- 使用 `名称(参数, ...)` 调用函数，使用 `对象.名称` 读取成员，使用 `对象.方法(参数, ...)` 调用成员方法。
- 支持读取和赋值数组/字典索引及对象成员，例如 `numbers[0] = 5`、`user["name"] = "Kai"`、`calculator.value = 6`。
- 函数参数以逗号分隔；不要在参数、数组元素或字典条目末尾使用额外逗号。

## 7. 函数、lambda 与类

### 函数

```sand
func add(a: number, b: number = 1): number {
    return a + b
}

worker func calculate(extra = 3) begin
    return add(40, extra)
end
```

函数参数的类型标注、默认值和返回类型标注均可选。可在参数列表末尾使用 `...名称` 接收可变参数。`worker func` 声明 worker 函数，其调用用于创建后台任务。

`return` 可带表达式，也可不带表达式：

```sand
func logMessage(text: string): unit {
    outputLine(text)
    return
}
```

### Lambda

```sand
double = lambda (value: number): number {
    return value * 2
}

apply = lambda(value) begin
    return value + 1
end
```

Lambda 使用 `lambda(参数列表) { ... }` 或 `lambda(参数列表) begin ... end`。当前解析器不允许在 lambda 函数体中再定义嵌套函数或 lambda。

### 类与对象

```sand
class Calculator {
    func init(start = 0) {
        self.value = start
    }

    func add(a, b = 5) {
        return a + b
    }

    static func say(text = "SandScript") {
        outputLine(text)
    }
}

calculator = new Calculator(5)
outputLine(calculator.value)
outputLine(calculator.add(1))
Calculator.say()
```

类可带一个基类，例如 `class Child: Parent { ... }`。类体由实例方法和 `static func` 静态方法组成；若定义 `init`，`new ClassName(参数...)` 会调用它。构造方法可通过 `self.member = value` 初始化实例成员。

## 8. 导入、声明、命名空间和信号

### 导入与前置声明

```sand
from "math.sand" import {add, multiply}
from "helpers.sand" import

declare func calculate(value: number)
declare class BaseBox
```

`from "文件" import {名称, ...}` 选择性导入；`from "文件" import` 导入整个文件。选择性导入也可使用 `begin ... end` 作为名称列表的括号。`declare` 和 `forward` 可用于函数或类的前置声明。

### 命名空间

```sand
namespace MathTools {
    func square(value: number): number {
        return value * value
    }
}
```

### 信号连接与发送

```sand
(source.changed >> lambda(value: number) {
    outputLine(value)
})

emit source.changed(7)
```

`>>` 连接信号与处理函数，`!>` 断开连接；`source !> all` 可断开该对象上的全部连接。界面控件也支持在控件块中写 `slot clicked >> handler`。

## 9. 界面声明语法

界面采用嵌套的 `widget` 块。控件属性使用 `property`，槽使用 `slot`：

```sand
widget Window {
    property title = "示例"

    widget Button {
        property text = "提交"
        slot clicked >> lambda() {
            outputLine("已提交")
        }
    }
}
```

可通过 `widget class` 定义带默认导出属性的控件类：

```sand
widget class Panel:Window {
    export property title = "默认标题"
    export signal closed
}
```

控件类型和属性的详细清单请参阅桌面上的《SandScript 控件与属性说明》。

## 10. 预处理指令

预处理指令以 `#` 开头，单独占一行；它们不是普通 SandScript 语句。源码实现包含文件包含和条件编译指令，例如：

```text
#include common.sand

#ifdef FEATURE_X
outputLine("已启用")
#else
outputLine("未启用")
#endif
```

还支持 `#ifndef`、`#elif` 等条件分支指令。`#include` / `#from ... include ...` 的文件查找路径由解释器和预处理上下文决定。

## 11. 关键字速查

当前词法器识别的主要关键字：

`if`、`else`、`while`、`for`、`in`、`and`、`or`、`not`、`func`、`return`、`break`、`continue`、`output`、`input`、`range`、`begin`、`end`、`from`、`import`、`class`、`static`、`new`、`super`、`lambda`、`switch`、`case`、`default`、`namespace`、`emit`、`widget`、`property`、`slot`、`worker`、`export`、`declare`、`forward`、`true`、`false`、`null`。

---

# English Version

> This guide is based on the lexer, parser, and test examples in `G:\Programming Files\Sand`. SandScript is evolving; for syntax not covered here, consult the current interpreter implementation.

## 1. Minimal Program

```sand
// hello.sand
name: string = "SandScript"
outputLine("Hello, " + name)
```

## 2. Lexical Basics

### Identifiers, numbers, and strings

- An identifier starts with a letter, underscore, or non-ASCII character; following characters may also include digits. Names are case-sensitive.
- Numeric literals support integers and decimal fractions, such as `42` and `3.14`. A leading minus is a unary operator, as in `-2`.
- Strings use double quotes. Supported escapes are `\n`, `\r`, `\t`, `\a`, `\\`, `\"`, and Unicode code points written as `\u<hex>`, for example `"\u<4E2D>"`.
- Regular-expression literals are delimited by `@`, for example `@\d+@`. Escape a literal `@` with a backslash.
- `true` and `false` are represented as numeric values `1` and `0`; `null` represents an empty value.

### Comments and statement termination

```sand
// A single-line comment
answer = 42;  // A comment may follow code on the same line
```

SandScript supports `//` single-line comments. Most statements may end with `;`, or omit it when the next token is on a later line. Use a semicolon between statements on the same line. A consistent style is recommended.

## 3. Blocks, Variables, and Assignment

Blocks may use braces or `begin` / `end`; each opening form must use its matching closing form:

```sand
if (ready) {
    outputLine("Starting")
}

while (count > 0) begin
    count--
end
```

Variables do not need a prior declaration. A type may be specified on the initial assignment; a variable must have an initializer:

```sand
count: number = 3
message: string = "Done"
items: array = [1, 2, 3]
options: dict = {"theme": "dark"}
count = count + 1
count += 1
items[0] = 10
options.set("theme", "light")
```

Supported assignment operators are `=`, `+=`, `-=`, `*=`, `/=`, `++`, and `--`. Indexed values also support compound assignment; object members can be assigned with `=`. Type annotations participate in static checking. Variables without annotations are treated as dynamic.

Supported static type names:

| Type | Alias / meaning |
|---|---|
| `number` | `num`; numeric type. `bool` and `boolean` also map to this type. |
| `string` | `str` |
| `array` | Array |
| `dict` | Dictionary |
| `range` | Range |
| `function` | Function or lambda |
| `object` | Class instance |
| `task` | Worker task |
| `regex` | Regular expression |
| `unit` | No-value / empty-value type |
| `dyna` | `dynamic`; dynamic type |

## 4. Conditions, Loops, and Branching

### Conditions and loops

```sand
if (score >= 60) begin
    outputLine("Pass")
end else if (score >= 0) {
    outputLine("Not passed")
} else {
    outputLine("Invalid score")
}

while (index < 3) {
    index++
}

for item in items begin
    outputLine(item)
end
```

- `if` and `while` conditions must be enclosed in parentheses.
- The loop form is `for name in iterable`. The iterable must currently be an array or numeric range; C-style three-part `for` loops are not supported.
- Use `break` and `continue` inside loops.

### Numeric ranges

```sand
for i in 0...5 {
    outputLine(i)
}

for i in range(2, 10, 2) {
    outputLine(i)
}
```

`start...end` creates a range with a step of 1. `range(start, end[, step])` accepts an optional step. The end value is exclusive, and the step cannot be zero.

### `switch`

```sand
switch (status) begin
case 0: outputLine("Waiting")
case 1 if ready: outputLine("Running")
default: outputLine("Other")
end
```

Put a colon and one statement after each `case` or `default`. A `case` may include an `if` guard. A `switch` may contain at most one `default`.

## 5. Expressions and Operators

Operators are parsed in the following precedence order, from highest to lowest. Operators in a group are generally left-associative; exponentiation `^` is right-associative.

| Precedence | Operators | Use |
|---|---|---|
| Highest | Function call `f(x)`, indexing `a[i]`, member access `obj.name` / `obj.method()`, parentheses | Calls, access, and grouping |
|  | Unary `-`, `!`, `not` | Negation |
|  | `^` | Exponentiation |
|  | `*`, `/` | Multiplication and division |
|  | `+`, `-` | Addition and subtraction; `+` also concatenates strings |
|  | `==`, `!=`, `<`, `<=`, `>`, `>=`, `->` | Comparisons; `->` matches a string against a regex |
|  | `...` | Range expression |
|  | `&&`, `and` | Logical AND |
| Lowest | `||`, `or` | Logical OR |

Examples:

```sand
result = 2 + 3 * 4
isMatch = "item-42" -> @item-\d+@
ok = (count > 0) and (count < 10)
```

Assignment is a statement, not a nestable expression. There is no ternary `?:` operator or `%` remainder operator.

## 6. Arrays, Dictionaries, and Calls

```sand
emptyList = []
numbers = [1, 2, 3]
emptyMap = {}
user = {"name": "Lin", "active": true}

first = numbers[0]
name = user["name"]
user["name"] = "Kai"
length = numbers.length()
```

- Arrays use `[...]`; dictionaries use `{key: value, ...}`. Both may be empty.
- Call a function with `name(arguments...)`; access a member with `object.name`; call a method with `object.method(arguments...)`.
- Array and dictionary indexes and object members can be read and assigned, for example `numbers[0] = 5`, `user["name"] = "Kai"`, and `calculator.value = 6`.
- Separate arguments with commas. Do not put an extra trailing comma after the final argument, array item, or dictionary entry.

## 7. Functions, Lambdas, and Classes

### Functions

```sand
func add(a: number, b: number = 1): number {
    return a + b
}

worker func calculate(extra = 3) begin
    return add(40, extra)
end
```

Parameter types, default values, and return-type annotations are optional. A final `...name` parameter collects variadic arguments. Calling a `worker func` creates a background task.

`return` may include an expression or stand alone:

```sand
func logMessage(text: string): unit {
    outputLine(text)
    return
}
```

### Lambdas

```sand
double = lambda (value: number): number {
    return value * 2
}

apply = lambda(value) begin
    return value + 1
end
```

Use `lambda(parameter-list) { ... }` or `lambda(parameter-list) begin ... end`. The current parser does not allow a nested function or lambda inside a lambda body.

### Classes and objects

```sand
class Calculator {
    func init(start = 0) {
        self.value = start
    }

    func add(a, b = 5) {
        return a + b
    }

    static func say(text = "SandScript") {
        outputLine(text)
    }
}

calculator = new Calculator(5)
outputLine(calculator.value)
outputLine(calculator.add(1))
Calculator.say()
```

A class may specify one base class, for example `class Child: Parent { ... }`. A class body contains instance methods and `static func` methods. If an `init` method is defined, `new ClassName(arguments...)` invokes it. The constructor can initialize an instance member with `self.member = value`.

## 8. Imports, Declarations, Namespaces, and Signals

### Imports and forward declarations

```sand
from "math.sand" import {add, multiply}
from "helpers.sand" import

declare func calculate(value: number)
declare class BaseBox
```

`from "file" import {names...}` selectively imports names; `from "file" import` imports the whole file. A selective name list may also use `begin ... end` delimiters. `declare` and `forward` can introduce function or class forward declarations.

### Namespaces

```sand
namespace MathTools {
    func square(value: number): number {
        return value * value
    }
}
```

### Connecting and emitting signals

```sand
(source.changed >> lambda(value: number) {
    outputLine(value)
})

emit source.changed(7)
```

`>>` connects a signal to a handler; `!>` disconnects it. `source !> all` disconnects all connections on that object. Widget signals can also be connected inside a widget block with `slot clicked >> handler`.

## 9. Widget Declaration Syntax

Declare a UI as nested `widget` blocks. Use `property` for control properties and `slot` for signal handlers:

```sand
widget Window {
    property title = "Example"

    widget Button {
        property text = "Submit"
        slot clicked >> lambda() {
            outputLine("Submitted")
        }
    }
}
```

Use `widget class` to define a widget class with exported default properties:

```sand
widget class Panel:Window {
    export property title = "Default title"
    export signal closed
}
```

For the full widget and property reference, see **SandScript 控件与属性说明 / SandScript Widgets and Properties Reference**.

## 10. Preprocessor Directives

Preprocessor directives start with `#` and occupy their own line; they are not regular SandScript statements. The implementation includes file inclusion and conditional compilation:

```text
#include common.sand

#ifdef FEATURE_X
outputLine("Enabled")
#else
outputLine("Disabled")
#endif
```

`#ifndef` and `#elif` are also supported. The file lookup paths for `#include` and `#from ... include ...` depend on the interpreter and preprocessing context.

## 11. Keyword Reference

The lexer recognizes these main keywords:

`if`, `else`, `while`, `for`, `in`, `and`, `or`, `not`, `func`, `return`, `break`, `continue`, `output`, `input`, `range`, `begin`, `end`, `from`, `import`, `class`, `static`, `new`, `super`, `lambda`, `switch`, `case`, `default`, `namespace`, `emit`, `widget`, `property`, `slot`, `worker`, `export`, `declare`, `forward`, `true`, `false`, `null`.