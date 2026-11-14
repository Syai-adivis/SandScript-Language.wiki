Welcome to the SandScript-Language wiki!

# SandScript 2.9.0 Release 语法文档  
# SandScript 2.9.0 Release Syntax Reference

## 1. 简介 | Overview

SandScript 是一种动态类型的解释型语言。程序由语句组成，语句以分号结束；代码块使用 `begin` 和 `end` 包围。

SandScript is a dynamically typed interpreted language. A program consists of statements, which end with a semicolon. Blocks are delimited by `begin` and `end`.

```sand
message = "Hello, SandScript!";
outputLine(message);
```

## 2. 词法规则 | Lexical Rules

### 注释 | Comments

`//` 开始单行注释，直到该行结束。

`//` starts a single-line comment that continues to the end of the line.

```sand
// 这是注释 / This is a comment
count = 3; // 行尾注释 / End-of-line comment
```

### 标识符 | Identifiers

标识符以字母或非 ASCII 字符开头，后续可包含字母、数字、下划线或非 ASCII 字符。SandScript 区分大小写。

An identifier starts with a letter or a non-ASCII character. Subsequent characters may include letters, digits, underscores, or non-ASCII characters. SandScript is case-sensitive.

```sand
total = 10;
用户名称 = "Lin";
```

### 数字、字符串与布尔值 | Numbers, Strings, and Booleans

数字使用十进制整数或小数形式；负数通过一元 `-` 表示。字符串使用双引号。字符串转义支持 `\n`、`\\` 和 `\"`。`true` 和 `false` 分别表示数值 `1` 和 `0`。

Numbers use decimal integer or fractional notation; unary `-` expresses negative values. Strings use double quotes. String escapes include `\n`, `\\`, and `\"`. `true` and `false` represent the numeric values `1` and `0`, respectively.

```sand
count = 12;
ratio = 0.75;
isReady = true;
text = "第一行\n第二行";
```

## 3. 变量与赋值 | Variables and Assignment

变量无需声明，也不需要指定类型。使用赋值语句创建或更新变量。复合赋值和后缀自增、自减也可用于变量。

Variables do not require a declaration or an explicit type. Assignment creates or updates a variable. Compound assignment and postfix increment/decrement are also supported.

```sand
score = 10;
score += 5;
score--;
```

支持的复合赋值运算符为 `+=`、`-=`、`*=` 和 `/=`。自增、自减运算符为 `++` 和 `--`。

The supported compound assignment operators are `+=`, `-=`, `*=`, and `/=`. The increment and decrement operators are `++` and `--`.

数组和字典使用索引访问；对象和控件属性使用点号访问。

Arrays and dictionaries use index notation. Object and widget properties use dot notation.

```sand
items = [10, 20, 30];
items[1] = 25;

settings = {"theme": "dark"};
settings["theme"] = "light";

user = new User();
user.name = "Kai";
```

## 4. 表达式与运算符 | Expressions and Operators

从低到高的运算符优先级如下。相同优先级的二元运算符按从左到右组合。

The following operators are listed from lowest to highest precedence. Binary operators at the same precedence level group from left to right.

| 优先级 Precedence | 运算符 Operators | 说明 Description |
|---|---|---|
| 1 | `or`, `||` | 逻辑或 / Logical OR |
| 2 | `and`, `&&` | 逻辑与 / Logical AND |
| 3 | `==`, `!=`, `<`, `>`, `<=`, `>=` | 比较 / Comparison |
| 4 | `+`, `-` | 加减 / Addition and subtraction |
| 5 | `*`, `/` | 乘除 / Multiplication and division |
| 6 | 一元 `-`、`!`、`not` | 取负、逻辑非 / Negation, logical NOT |

`and`、`or` 和 `not` 分别可以写成 `&&`、`||` 和 `!`。逻辑运算要求数值操作数，零为假，非零为真；逻辑表达式的结果为 `0` 或 `1`。字符串之间可以使用 `+` 拼接。

`and`, `or`, and `not` may also be written as `&&`, `||`, and `!`. Logical operators require numeric operands: zero is false and nonzero is true. Logical expressions evaluate to `0` or `1`. The `+` operator concatenates two strings.

```sand
result = (3 + 4 * 2 >= 10) and not false;
greeting = "Hello, " + "world!";
```

## 5. 数组、字典与范围 | Arrays, Dictionaries, and Ranges

数组使用方括号，字典使用花括号，字典项以 `键: 值` 表示。`range(start, end[, step])` 生成从 `start` 开始、严格小于 `end` 的数值数组；步长默认为 `1`。

Arrays use square brackets. Dictionaries use braces and `key: value` entries. `range(start, end[, step])` creates an array of numbers beginning at `start` and strictly less than `end`; the default step is `1`.

```sand
numbers = [2, 4, 6];
emptyArray = [];

profile = {"name": "Mina", "active": true};
emptyDict = {};

sequence = range(1, 5);       // [1, 2, 3, 4]
stepped = range(0, 10, 2);    // [0, 2, 4, 6, 8]
```

## 6. 语句与控制流 | Statements and Control Flow

### 条件语句 | Conditional Statements

条件必须是数值表达式。`else if` 可以通过嵌套 `else` 使用。

Conditions must evaluate to a number. `else if` is written as a nested `if` after `else`.

```sand
if (score >= 60) begin
    outputLine("通过 / Passed");
end else if (score >= 0) begin
    outputLine("未通过 / Not passed");
end else begin
    outputLine("无效分数 / Invalid score");
end
```

### 循环 | Loops

`while` 在条件为真时重复执行。`for ... in` 遍历数组。`break` 退出循环，`continue` 开始下一轮循环；这两个语句都以分号结束。

`while` repeats while its condition is true. `for ... in` iterates over an array. `break` exits a loop, and `continue` advances to the next iteration; both statements end with a semicolon.

```sand
i = 0;
while (i < 3) begin
    outputLine(i);
    i++;
end

for value in range(1, 4) begin
    outputLine(value);
end
```

### Switch 语句 | Switch Statements

`switch` 按顺序检查 `case`，执行第一个匹配且守卫条件为真的分支，然后结束该 `switch`。`case` 支持用 `or` / `||` 和 `and` / `&&` 组合匹配项，也支持可选的 `if` 守卫。`default` 分支可选。

`switch` checks cases in order, executes the first matching branch whose guard is true, and then exits the `switch`. A `case` pattern can combine matches with `or` / `||` and `and` / `&&`; an optional `if` guard is supported. The `default` branch is optional.

```sand
switch (code) begin
    case 1 or 2:
        outputLine("小 / Small");
    case 3 if isReady:
        outputLine("已就绪 / Ready");
    default:
        outputLine("其他 / Other");
end
```

## 7. 函数与 Lambda | Functions and Lambdas

使用 `func` 定义函数。参数可以设置默认值，最后一个参数也可以使用 `...name` 接收剩余参数。`return` 后必须提供表达式。

Define functions with `func`. Parameters may have default values. A final `...name` parameter collects remaining arguments. `return` must be followed by an expression.

```sand
func add(a, b = 0) begin
    return a + b;
end

func showAll(...values) begin
    outputLine(values);
    return 0;
end

outputLine(add(3, 4));
showAll("A", "B", "C");
```

Lambda 使用 `lambda(parameters) begin ... end` 定义，可作为表达式使用。

A lambda is written as `lambda(parameters) begin ... end` and can be used as an expression.

```sand
double = lambda(x) begin
    return x * 2;
end

outputLine(double(5));
```

## 8. 类与对象 | Classes and Objects

使用 `class` 定义类。可选的 `: Parent` 表示继承。实例方法会自动获得 `self` 参数；使用 `static func` 定义静态方法。`new ClassName(...)` 创建对象，并在类定义了 `init` 方法时调用它。

Define a class with `class`. The optional `: Parent` specifies a base class. Instance methods receive `self` automatically; define static methods with `static func`. `new ClassName(...)` creates an object and calls its `init` method if one is defined.

```sand
class Counter begin
    func init(start = 0) begin
        self.value = start;
    end

    func increment() begin
        self.value++;
        return self.value;
    end

    static func description() begin
        return "Counter";
    end
end

counter = new Counter(5);
outputLine(counter.increment());
outputLine(Counter.description());
```

实例方法可通过 `super.method(...)` 调用父类方法。

An instance method can call a base-class method using `super.method(...)`.

## 9. 命名空间与导入 | Namespaces and Imports

命名空间使用 `namespace` 和代码块定义，其成员通过点号访问。`from "文件名" import;` 导入 SandScript 文件。

Define a namespace with `namespace` and a block; access its members with dot notation. Use `from "filename" import;` to import a SandScript file.

```sand
namespace MathTools begin
    func twice(value) begin
        return value * 2;
    end
end

outputLine(MathTools.twice(6));
from "helpers.sand" import;
```

## 10. 信号连接 | Signal Connections

对象可以用 `>>` 连接到处理函数，用 `!>` 断开连接；`all` 表示断开该对象的全部连接。`emit` 发出信号。

Objects can be connected to handlers with `>>` and disconnected with `!>`. Use `all` to disconnect every handler from an object. `emit` emits a signal.

```sand
func onSignal() begin
    outputLine("Signal received");
end

(sig >> onSignal);
emit sig;
(sig !> onSignal);
(sig !> all);
```

## 11. Widgets（QSandi）| Widgets(QSandi)

使用 `widget Type begin ... end` 创建控件。通过 `property name = expression;` 设置属性，也可以嵌套声明子控件。控件标识符可通过 `property Ident = name;` 指定。

Create controls with `widget Type begin ... end`. Set properties with `property name = expression;`; widgets can be nested. Assign a widget identifier with `property Ident = name;`.

```sand
widget Window begin
    property Ident = window;
    property title = "SandScript";
    property width = 640;
    property height = 480;

    widget Button begin
        property text = "Click";
        property x = 20;
        property y = 20;

        slot clicked >> lambda() begin
            self.enabled = false;
        end
    end
end
```

支持的控件类型包括 `Window`、`Widget`、`Label`、`Button`、`TextBox`、`TextArea`、`CheckBox`、`RadioButton`、`ComboBox`、`Slider`、`ProgressBar`、`SpinBox` 和 `GroupBox`。常见属性包括 `x`、`y`、`width`、`height`、`visible`、`enabled`、`text` 和 `title`。

Supported widget types include `Window`, `Widget`, `Label`, `Button`, `TextBox`, `TextArea`, `CheckBox`, `RadioButton`, `ComboBox`, `Slider`, `ProgressBar`, `SpinBox`, and `GroupBox`. Common properties include `x`, `y`, `width`, `height`, `visible`, `enabled`, `text`, and `title`.

## 12. 内置函数 | Built-in Functions

常用内置函数包括：

Common built-in functions include:

| 函数 Function | 用途 Description |
|---|---|
| `outputLine(...)` | 输出参数并换行 / Print arguments and append a newline |
| `output(...)` | 输出表达式，不自动换行 / Print an expression without a newline |
| `input()` | 读取一行输入 / Read a line of input |
| `prminput(prompt)` | 显示提示并读取一行输入 / Display a prompt and read a line |
| `number(value)`、`string(value)` | 转换为数字或字符串 / Convert to a number or string |
| `len(value)` | 获取数组或字符串长度 / Get the length of an array or string |
| `range(start, end[, step])` | 创建数值数组 / Create a numeric array |
| `time()`、`time_ms()` | 获取当前 Unix 时间（秒或毫秒） / Get the current Unix time in seconds or milliseconds |
| `sleep(ms)` | 暂停指定毫秒数 / Pause for the specified number of milliseconds |
| `sqrt(x)`、`cbrt(x)`、`abs(x)`、`pow(x, y)`、`pi()` | 数学函数 / Math functions |
| `args()` | 获取命令行参数数组 / Get the command-line arguments as an array |
| `conc(array, value)` | 将值或另一个数组追加到数组末尾 / Append a value or another array |
| `system(command)` | 执行系统命令 / Run a system command |

## 13. 语句速查 | Statement Quick Reference

```text
assignment       ::= IDENT "=" expression ";"
compound_assign  ::= IDENT ("+=" | "-=" | "*=" | "/=") expression ";"
increment        ::= IDENT ("++" | "--") ";"

if_stmt          ::= "if" "(" expression ")" block
                     [ "else" (if_stmt | block) ]
while_stmt       ::= "while" "(" expression ")" block
for_stmt         ::= "for" IDENT "in" expression block
block            ::= "begin" { statement } "end"

function         ::= "func" IDENT "(" parameters ")" block
class            ::= "class" IDENT [ ":" IDENT ] "begin"
                       { [ "static" ] "func" IDENT "(" parameters ")" block }
                     "end"

parameters       ::= [ parameter { "," parameter } ]
parameter        ::= IDENT [ "=" expression ] | "..." IDENT
```

单独的变量赋值、函数调用、`return`、`break`、`continue` 和 `emit` 语句以分号结束。控制结构、函数、类、命名空间和控件块使用 `begin` / `end`，不需要在 `begin` `end` 后添加分号。

Standalone assignments, function calls, `return`, `break`, `continue`, and `emit` statements end with a semicolon. Control structures, functions, classes, namespaces, and widget blocks use `begin` / `end`; no semicolon is required after `begin` or `end`.