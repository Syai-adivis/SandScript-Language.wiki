# SandScript 语法规约 / SandScript Language Specification

>Qt widget 用法见《SandScript Widget Properties & Slots 手册》。
>
> See *SandScript Widget Properties & Slots Manual* for widget usage.

## 中文

### 1. 源文件与语句

- 源文件由零个或多个语句组成；没有必需的 `main` 函数。
- 代码块可用 `{ ... }` 或 `begin ... end`。一个块内的语句按顺序执行。
- 多数语句可在行末、省略号以外的正常换行处省略 `;`；同一行的语句应以分号分隔。为避免歧义，建议始终写分号。
- 单行注释从 `//` 开始，延伸到本行末尾。没有实现 `/* ... */` 注释。
- 标识符可包含字母、数字、下划线和非 ASCII 字符，首字符不能是数字。关键字大小写敏感。
- 变量赋值即创建/更新变量，不需要 `var`、`let` 等声明关键字。变量按作用域查找；普通赋值会更新最近的已有绑定，若找不到则在当前作用域创建。

```sand
count = 0;
message = "ready";

if (count == 0) {
    outputLine(message);
}
```

### 2. 词法元素与值

| 类别 | 语法 / 说明 |
|---|---|
| 数字 | 十进制整数或小数，如 `12`、`3.14`；不接受指数记法。 |
| 字符串 | 双引号包围；支持 `\n`、`\r`、`\t`、`\a`、`\\`、`\"`、`\u<十六进制码点>`。其他反斜线转义会保留转义字符本身。 |
| 正则字面量 | `@pattern@`；内部 `@` 需用反斜线转义。用于 `string -> regex` 匹配。 |
| 布尔值 | `true` 与 `false` 在词法阶段分别成为数字 `1` 与 `0`；条件必须是数字，非零为真。 |
| 空值 | `null`，运行时无值；静态类型名对应 `unit`。 |
| 数组 | `[expr, ...]`，可为空；索引从 `0` 开始。 |
| 字典 | `{key: value, ...}`，可为空。字典字面量与代码块都使用花括号；在语句需要块的位置按块解析。 |

```sand
title = "SandScript";
line = "first\nsecond";
matched = "sample-42" -> @sample-[0-9]+@;
values = [10, 20, 30];
lookup = {"name": "Ada", "active": true};
```

### 3. 运算符、优先级与表达式

从低到高的优先级如下；同一层通常从左向右组合，幂运算 `^` 右侧按一元表达式解析。

| 优先级（低 → 高） | 运算符 | 含义 |
|---|---|---|
| 1 | `||`, `or` | 数字逻辑或，短路；返回 `0` 或 `1`。 |
| 2 | `&&`, `and` | 数字逻辑与，短路；返回 `0` 或 `1`。 |
| 3 | `...` | 构造惰性数值范围 `start ... end`。 |
| 4 | `==`, `!=`, `<`, `>`, `<=`, `>=`, `->` | 比较；`->` 是字符串对正则的匹配，结果为 `0/1`。 |
| 5 | `+`, `-` | 数值加减；两个字符串之间的 `+` 为拼接。 |
| 6 | `*`, `/` | 数值乘除。 |
| 7 | 一元 `-`, `!`, `not` | 数值取负、逻辑非；逻辑非返回 `0/1`。 |
| 8 | `^` | 数值幂。 |
| 9 | 调用、索引、成员访问 | `f(...)`、`a[i]`、`obj.name`、`obj.method(...)`。 |

`and` / `or` / `not` 是 `&&` / `||` / `!` 的单词形式。逻辑运算与条件要求数字；比较结果为数字。除字符串拼接外，`+` 不会自动转换类型。`->` 的左侧必须是字符串，右侧必须是正则字面量。

```sand
power = 2 ^ 3;
joined = "item-" + string(power);
isMatch = joined -> @item-[0-9]+@;
```

### 4. 赋值、索引与成员

```ebnf
assignment       ::= IDENT [ ":" type_name ] "=" expr ";"
compound_assign  ::= lvalue ( "+=" | "-=" | "*=" | "/=" ) expr ";"
increment        ::= lvalue ( "++" | "--" ) ";"
index_assign     ::= IDENT "[" expr "]" "=" expr ";"
member_assign    ::= primary "." IDENT "=" expr ";"
```

- 可选类型标注只适用于带初始值的赋值，例如 `score: number = 0;`。类型名见第 10 节。
- `+=`、`-=`、`*=`、`/=` 和 `++`、`--` 是数值操作；复合赋值也支持数组中数值元素，例如 `numbers[0] += 1;`。
- 一般索引表达式可读数组/字典/范围等值，但具体可用索引类型由运行时值种类决定。
- 普通对象成员可用点语法读取或赋值。若成员左值的根是 widget 标识符，赋值会被解释为 widget property 设置。
- 没有后缀 `++` / `--` 前缀形式。

### 5. 控制流

```ebnf
if_stmt     ::= "if" "(" expr ")" block [ "else" ( if_stmt | block ) ]
while_stmt  ::= "while" "(" expr ")" block
for_stmt    ::= "for" IDENT "in" expr block
block       ::= "{" { stmt } "}" | "begin" { stmt } "end"
```

- `if` 与 `while` 条件是数字；零为假，任何非零数为真。
- `for name in sequence` 仅接受数组或数值范围。循环变量在每次循环的块作用域内绑定。
- `break;` 退出当前循环；`continue;` 进入下一轮。循环体之外使用这两者无效。
- `switch (expr) { ... }` 或 `switch (expr) begin ... end` 包含 `case pattern [if guard]: statement` 与可选 `default: statement`。每个分支主体是一个语句；匹配模式支持 `and` / `&&` 及 `or` / `||` 组合。可用 `zhumipingan` 作为 `default` 的同义词。

```sand
total = 0;
for item in [1, 2, 3, 4] {
    if (item == 3) {
        continue;
    }
    total += item;
}

switch (total) {
    case 7: outputLine("seven");
    default: outputLine("other");
}
```

### 6. 函数、lambda 与 worker

```ebnf
func_def   ::= [ "worker" ] "func" IDENT "(" [ params ] ")" [ ":" type_name ] block
params     ::= param ( "," param )*
param      ::= IDENT [ ":" type_name ] [ "=" expr ] | "..." IDENT
lambda     ::= "lambda" "(" [ params ] ")" [ ":" type_name ] block
return     ::= "return" [ expr ] ";"
```

- 函数参数、默认值与返回类型标注可选；省略的类型为动态类型。可变参数 `...rest` 在函数体中绑定为数组。
- `return;` 返回空值；`return expr;` 返回表达式值。函数调用形如 `name(args...)`；函数值可被变量持有或调用。
- lambda 是具有代码块主体的函数表达式，可用于回调。
- `worker func` 定义可异步运行的函数；worker 相关内建函数见第 11 节。
- 当前 lambda 解析器拒绝嵌套的函数/lambda 定义。为便于移植与避免版本差异，lambda 主体中不要再定义函数或 lambda。

```sand
func add(a: number, b: number = 1): number {
    return a + b;
}

onDone = lambda() {
    outputLine("done");
};
result = add(4);
```

### 7. 类、对象、继承与命名空间

```ebnf
class_def ::= "class" IDENT [ ":" IDENT ] "{"
                { [ "static" ] func_def }
              "}"
object    ::= "new" IDENT "(" [ expr ( "," expr )* ] ")"
namespace ::= "namespace" IDENT block
```

- 类主体由实例方法与 `static func` 静态方法组成；实例方法会自动获得首个 `self` 参数。
- `init` 是可选构造方法；`new Class(args...)` 创建对象并调用 `init`（如存在）。类可用 `: BaseClass` 指定父类；`super` 用于父类方法访问。
- 对象实例字段可用 `self.field = value` 赋值、用 `obj.field` 读取。类语法没有字段声明语句。
- `namespace Name { ... }` 建立命名空间对象；通过成员访问其公开成员，例如 `Name.value`。
- `declare func ...` / `forward func ...` 与 `declare class ...` / `forward class ...` 用于前置声明。

```sand
class Counter {
    func init(start: number = 0) {
        self.value = start;
    }

    func increment() {
        self.value += 1;
    }
}

counter = new Counter(5);
counter.increment();
outputLine(counter.value);
```

### 8. 导入与预处理指令

运行时导入采用以下形式；文件名是字符串：

```sand
from "helpers.sand" import;
from "helpers.sand" import {add, format};
```

选择性导入也支持 `begin ... end` 名称列表。导入路径由解释器/启动目录上下文解析。

预处理指令以行首（可有空白）`#` 开始：

```sand
#include "common.sand"
#define GREETING
"hello"
#enddef
#ifdef FEATURE
outputLine(GREETING);
#else
outputLine("fallback");
#endif
```

- `#include file` 从可执行文件所在目录包含文件；`#from directory include file` 指定包含目录。重复包含的规范化路径只处理一次。
- `#define NAME ...` 至 `#enddef` 定义按标识符边界替换的文本宏；它不是带参数的宏系统。
- `#ifdef NAME`、`#ifndef NAME`、`#elif NAME`、`#else`、`#endif` 控制是否输出条件块。`#inline name` / `#inline name=text` 注册内联符号/宏。
- `#private a, b` 与 `#inline` 是预处理器语法；它们不属于普通表达式语法。`#private` 仅可置于类体中。

### 9. 内置信号槽表达式

用户定义对象可以连接回调：`(signalObject >> callback)`；`emit signalObject;` 调用连接的回调；`(signalObject !> callback)` 移除匹配回调；`(signalObject !> all)` 清空连接。回调由普通函数或 lambda 值提供。

```sand
class Notifier {
    func init() {}
}

notifier = new Notifier();
handler = lambda() {
    outputLine("notified");
};
(notifier >> handler);
emit notifier;
(notifier !> handler);
```

### 10. 静态类型

可用类型名为 `number`、`string`、`array`、`dict`、`range`、`function`、`object`、`task`、`regex`、`unit`、`dyna`；别名有 `num`、`str`、`bool`、`boolean`、`dynamic`。`bool` / `boolean` 映射为数字类型，因为布尔值实际是 `0/1`。

类型标注用于变量初始化、函数参数、返回值。解释器会在执行前做有限静态检查：已知类型间的算术、逻辑、比较、调用实参、返回值与条件不匹配时报告错误；动态类型 `dyna` 不做严格约束。类型标注不是运行时自动转换。

### 11. 内建函数速查

下表依据当前静态签名表与解释器实现；Qt 相关函数还要求启用 Qt Widgets，HTTP 函数要求启用 Qt Network。

| 函数 | 用途 |
|---|---|
| `output(...)`, `outputLine(...)` | 输出一个或多个值；后者追加换行。 |
| `input()`, `prminput(prompt)` | 读取一行；后者先输出提示。 |
| `number(string)`, `string(value)`, `len(value)`, `args()` | 转换、求长度、取得命令行参数。 |
| `conc(array, valueOrArray)` | 返回拼接后的新数组。 |
| `sqrt`, `csqrt`, `abs`, `pow`, `cpow`, `cbrt`, `ccbrt`, `pi` | 数值函数；带 `c` 名称为兼容别名。 |
| `time()`, `time_ms()` | Unix epoch 秒 / 毫秒。 |
| `read_file(path)`, `write_file(path, text)` | 读写文本文件。 |
| `file_open(path, mode)`, `file_read(id)`, `file_write(id, text)`, `file_close(id)` | 句柄式文件 I/O。 |
| `httpGet(url)`, `httpPost(url, body)` | HTTP 请求；需要构建启用 Qt Network。 |
| `message_box(title, text)`, `confirm_dialog(title, text)`, `open_file_dialog(title)`, `save_file_dialog(title)`, `input_dialog(title, prompt)` | Qt 对话框；有 camelCase 别名 `confirmDialog`、`openFileDialog`、`saveFileDialog`、`inputDialog`。 |
| `timer(ms, callback)`, `timer_start(id)`, `timer_stop(id)`, `timer_set_interval(id, ms)`, `sleep(ms)` | 定时器与等待。 |
| `worker_done(task)`, `wait(task)`, `stop_worker(task)`, `worker_cancelled()` | worker 状态、等待与取消。 |
| `load_plugin(path)`, `plugin_call(id, name, args)`, `unload_plugin(id)` | 动态插件接口。 |
| `setOutputColor(name)`, `system(command)`, `exit(code)` | 控制台颜色、执行系统命令、退出。 |

范围表达式是惰性的。`range(start, end[, step])` 或 `start ... end` 可用于 `for` 和 `len`；省略步长时为 `1`。数组、字符串也支持 `len`。

### 12. BNF摘要

```ebnf
program       ::= { stmt } ;
stmt          ::= if_stmt | while_stmt | for_stmt | func_def | class_def
                | namespace | import_stmt | switch_stmt | widget_stmt
                | return_stmt | "break" ";" | "continue" ";"
                | assignment | compound_assign | increment | expr_stmt ;
expr_stmt     ::= expr ";" ;
expr          ::= logic_or ;
logic_or      ::= logic_and { ("||" | "or") logic_and } ;
logic_and     ::= range_expr { ("&&" | "and") range_expr } ;
range_expr    ::= compare [ "..." compare ] ;
compare       ::= add { ("==" | "!=" | "<" | ">" | "<=" | ">=" | "->") add } ;
add           ::= multiply { ("+" | "-") multiply } ;
multiply      ::= unary { ("*" | "/") unary } ;
unary         ::= ("-" | "!" | "not") unary | power ;
power         ::= primary [ "^" unary ] ;
primary       ::= NUM | STR | REGEX | "null" | "true" | "false"
                | "(" expr ")" | array | dictionary | range_call
                | lambda | call_or_index ;
array         ::= "[" [ expr { "," expr } ] "]" ;
dictionary    ::= "{" [ expr ":" expr { "," expr ":" expr } ] "}" ;
range_call    ::= "range" "(" expr "," expr [ "," expr ] ")" ;
call_or_index ::= IDENT { call | "[" expr "]" | "." IDENT [ call ] } ;
call          ::= "(" [ expr { "," expr } ] ")" ;
```

### 13. 运行方式与实现注意事项

- 命令行入口显示用法为 `qsandi script.sand`；`--version` 输出 `3.2.0`。
- Qt Widgets 与 Qt Network 在当前 CMake 项目中分别由 `SAND_ENABLE_QT_WIDGETS`、`SAND_ENABLE_QT_NETWORK` 控制（默认开启）；可选 OpenGL/Quick widget 还依赖相应 Qt6 组件。
- 参数个数/类型的静态校验针对可识别的函数和 built-in；动态调用无法全部在静态阶段判定。
- 需要可预测行为时，使用 `{}` 块、明确分号、显式类型与受支持的内建 API。

## English

### 1. Source files and statements

- A source file consists of zero or more statements; no `main` function is required.
- Blocks use either `{ ... }` or `begin ... end`.
- A statement semicolon may be omitted at a line break or end of file where the parser expects one. Separate same-line statements with `;`. Explicit semicolons are recommended.
- `//` starts a single-line comment. `/* ... */` comments are not implemented.
- Identifiers may contain letters, digits, underscores, and non-ASCII characters, but cannot start with a digit. Keywords are case-sensitive.
- Assignment creates or updates a variable; there is no `var`/`let` declaration keyword. Normal assignment updates the nearest existing binding, or creates one in the current scope if none exists.

```sand
count = 0;
message = "ready";

if (count == 0) {
    outputLine(message);
}
```

### 2. Lexical forms and values

| Form | Syntax / behavior |
|---|---|
| Number | Decimal integer or fraction such as `12` or `3.14`; exponent notation is not accepted. |
| String | Double-quoted. Escapes: `\n`, `\r`, `\t`, `\a`, `\\`, `\"`, and `\u<hex-codepoint>`. Other escapes yield the escaped character. |
| Regex | `@pattern@`; escape an internal `@` with a backslash. Used with `string -> regex`. |
| Boolean | `true` and `false` are lexed as numeric `1` and `0`; conditions require numbers and any nonzero value is true. |
| Null | `null`, represented by the static type `unit`. |
| Array | `[expr, ...]`; may be empty; indexes start at `0`. |
| Dictionary | `{key: value, ...}`; may be empty. Braces also delimit blocks; in a statement position that expects a block, braces are parsed as a block. |

```sand
title = "SandScript";
line = "first\nsecond";
matched = "sample-42" -> @sample-[0-9]+@;
values = [10, 20, 30];
lookup = {"name": "Ada", "active": true};
```

### 3. Operators, precedence, and expressions

Precedence from low to high:

| Level | Operators | Meaning |
|---|---|---|
| 1 | `||`, `or` | Short-circuit numeric OR; returns `0` or `1`. |
| 2 | `&&`, `and` | Short-circuit numeric AND; returns `0` or `1`. |
| 3 | `...` | Lazy numeric range `start ... end`. |
| 4 | `==`, `!=`, `<`, `>`, `<=`, `>=`, `->` | Comparisons; `->` matches a string against a regex and returns `0/1`. |
| 5 | `+`, `-` | Numeric addition/subtraction; `+` concatenates two strings. |
| 6 | `*`, `/` | Numeric multiplication/division. |
| 7 | Unary `-`, `!`, `not` | Negation and logical NOT; NOT returns `0/1`. |
| 8 | `^` | Numeric exponentiation. |
| 9 | Calls, indexing, member access | `f(...)`, `a[i]`, `obj.name`, `obj.method(...)`. |

`and`, `or`, and `not` are word forms of `&&`, `||`, and `!`. Logical operators and conditions require numeric operands; comparisons return numbers. `+` does not coerce types except when both operands are strings. For `->`, the left operand must be a string and the right operand a regex literal.

```sand
power = 2 ^ 3;
joined = "item-" + string(power);
isMatch = joined -> @item-[0-9]+@;
```

### 4. Assignment, indexing, and members

```ebnf
assignment       ::= IDENT [ ":" type_name ] "=" expr ";"
compound_assign  ::= lvalue ( "+=" | "-=" | "*=" | "/=" ) expr ";"
increment        ::= lvalue ( "++" | "--" ) ";"
index_assign     ::= IDENT "[" expr "]" "=" expr ";"
member_assign    ::= primary "." IDENT "=" expr ";"
```

- Optional variable type annotations require an initializer, e.g. `score: number = 0;`. See section 10 for types.
- Compound assignments and `++`/`--` are numeric. Compound assignment also supports numeric array elements, e.g. `numbers[0] += 1;`.
- Index expressions read arrays, dictionaries, ranges, and other supported runtime values; valid index types depend on the value.
- Object members use dot access. If the root of a member assignment is a widget identifier, the assignment sets a widget property instead.
- Prefix `++`/`--` is not supported.

### 5. Control flow

```ebnf
if_stmt     ::= "if" "(" expr ")" block [ "else" ( if_stmt | block ) ]
while_stmt  ::= "while" "(" expr ")" block
for_stmt    ::= "for" IDENT "in" expr block
block       ::= "{" { stmt } "}" | "begin" { stmt } "end"
```

- `if` and `while` conditions must be numbers; zero is false and nonzero is true.
- `for name in sequence` accepts arrays or numeric ranges only. The loop variable is bound in the loop block's scope.
- `break;` exits the current loop; `continue;` advances to the next iteration.
- `switch (expr) { ... }` or `switch (expr) begin ... end` supports `case pattern [if guard]: statement` and an optional `default: statement`. Each branch body is one statement. Patterns can combine with `and`/`&&` and `or`/`||`. `zhumipingan` is also lexed as `default`.

```sand
total = 0;
for item in [1, 2, 3, 4] {
    if (item == 3) {
        continue;
    }
    total += item;
}

switch (total) {
    case 7: outputLine("seven");
    default: outputLine("other");
}
```

### 6. Functions, lambdas, and workers

```ebnf
func_def   ::= [ "worker" ] "func" IDENT "(" [ params ] ")" [ ":" type_name ] block
params     ::= param ( "," param )*
param      ::= IDENT [ ":" type_name ] [ "=" expr ] | "..." IDENT
lambda     ::= "lambda" "(" [ params ] ")" [ ":" type_name ] block
return     ::= "return" [ expr ] ";"
```

- Parameter, default-value, and return-type annotations are optional; omitted types are dynamic. A variadic parameter `...rest` is bound to an array.
- `return;` returns no value; `return expr;` returns its value. Calls use `name(args...)`; function values can be stored in variables and called.
- Lambdas are function expressions with block bodies and can be used as callbacks.
- `worker func` defines an asynchronous worker function; see section 11 for worker built-ins.
- The current lambda parser rejects nested function/lambda definitions. Avoid defining another function or lambda inside a lambda body for predictable compatibility.

```sand
func add(a: number, b: number = 1): number {
    return a + b;
}

onDone = lambda() {
    outputLine("done");
};
result = add(4);
```

### 7. Classes, objects, inheritance, and namespaces

```ebnf
class_def ::= "class" IDENT [ ":" IDENT ] "{"
                { [ "static" ] func_def }
              "}"
object    ::= "new" IDENT "(" [ expr ( "," expr )* ] ")"
namespace ::= "namespace" IDENT block
```

- A class contains instance methods and `static func` methods. Instance methods receive an implicit first parameter named `self`.
- `init` is an optional constructor. `new Class(args...)` creates an object and calls `init` if present. A class may name a base class with `: BaseClass`; `super` is used for base-method access.
- Instance fields are assigned with `self.field = value` and read with `obj.field`. There is no separate field-declaration statement.
- `namespace Name { ... }` creates a namespace object whose members are accessed with dot notation.
- `declare func ...` / `forward func ...` and `declare class ...` / `forward class ...` provide forward declarations.

```sand
class Counter {
    func init(start: number = 0) {
        self.value = start;
    }

    func increment() {
        self.value += 1;
    }
}

counter = new Counter(5);
counter.increment();
outputLine(counter.value);
```

### 8. Imports and preprocessor directives

Runtime imports use a string filename:

```sand
from "helpers.sand" import;
from "helpers.sand" import {add, format};
```

Selective imports also accept a `begin ... end` name list. Import paths are resolved in the interpreter/startup-directory context.

Preprocessor directives begin with `#` after optional leading whitespace:

```sand
#include "common.sand"
#define GREETING
"hello"
#enddef
#ifdef FEATURE
outputLine(GREETING);
#else
outputLine("fallback");
#endif
```

- `#include file` includes from the executable directory; `#from directory include file` selects a directory. A normalized path is processed only once.
- `#define NAME ...` through `#enddef` defines a text macro replaced at identifier boundaries; this is not a parameterized macro system.
- `#ifdef NAME`, `#ifndef NAME`, `#elif NAME`, `#else`, and `#endif` control emitted source. `#inline name` / `#inline name=text` register inline symbols/macros.
- `#private a, b` and `#inline` belong to the preprocessor, not ordinary expression syntax. `#private` is only valid inside a class body.

### 9. Built-in signal-slot expressions

User-defined objects can connect callbacks with `(signalObject >> callback)`. `emit signalObject;` invokes connected callbacks; `(signalObject !> callback)` removes matching callbacks; `(signalObject !> all)` clears them. A callback is an ordinary function or lambda value.

```sand
class Notifier {
    func init() {}
}

notifier = new Notifier();
handler = lambda() {
    outputLine("notified");
};
(notifier >> handler);
emit notifier;
(notifier !> handler);
```


### 10. Static types

Available type names: `number`, `string`, `array`, `dict`, `range`, `function`, `object`, `task`, `regex`, `unit`, and `dyna`. Aliases include `num`, `str`, `bool`, `boolean`, and `dynamic`. `bool`/`boolean` map to numeric because booleans are represented as `0/1`.

Annotations apply to initialized variables, function parameters, and return values. Before execution, a limited checker validates known arithmetic, logical, comparison, call-argument, return-value, and condition types. `dyna` remains unconstrained. An annotation is not an implicit runtime conversion.

### 11. Built-in function reference

The table follows the current static signature registry and interpreter implementation. Qt functions require Qt Widgets; HTTP functions require Qt Network.

| Function | Purpose |
|---|---|
| `output(...)`, `outputLine(...)` | Print values; the latter appends a newline. |
| `input()`, `prminput(prompt)` | Read a line; the latter prints a prompt first. |
| `number(string)`, `string(value)`, `len(value)`, `args()` | Convert, get length, and retrieve command-line arguments. |
| `conc(array, valueOrArray)` | Return a concatenated array. |
| `sqrt`, `csqrt`, `abs`, `pow`, `cpow`, `cbrt`, `ccbrt`, `pi` | Numeric helpers; `c`-prefixed names are compatibility aliases. |
| `time()`, `time_ms()` | Unix epoch seconds / milliseconds. |
| `read_file(path)`, `write_file(path, text)` | Read/write text files. |
| `file_open(path, mode)`, `file_read(id)`, `file_write(id, text)`, `file_close(id)` | Handle-based file I/O. |
| `httpGet(url)`, `httpPost(url, body)` | HTTP requests; requires a build with Qt Network. |
| `message_box(title, text)`, `confirm_dialog(title, text)`, `open_file_dialog(title)`, `save_file_dialog(title)`, `input_dialog(title, prompt)` | Qt dialogs; camelCase aliases: `confirmDialog`, `openFileDialog`, `saveFileDialog`, `inputDialog`. |
| `timer(ms, callback)`, `timer_start(id)`, `timer_stop(id)`, `timer_set_interval(id, ms)`, `sleep(ms)` | Timers and waiting. |
| `worker_done(task)`, `wait(task)`, `stop_worker(task)`, `worker_cancelled()` | Worker state, waiting, and cancellation. |
| `load_plugin(path)`, `plugin_call(id, name, args)`, `unload_plugin(id)` | Dynamic plugin interface. |
| `setOutputColor(name)`, `system(command)`, `exit(code)` | Console color, system command execution, and process exit. |

Ranges are lazy. `range(start, end[, step])` and `start ... end` can be used with `for` and `len`; the default step is `1`. Arrays and strings also support `len`.

### 12. Core grammar summary

```ebnf
program       ::= { stmt } ;
stmt          ::= if_stmt | while_stmt | for_stmt | func_def | class_def
                | namespace | import_stmt | switch_stmt | widget_stmt
                | return_stmt | "break" ";" | "continue" ";"
                | assignment | compound_assign | increment | expr_stmt ;
expr_stmt     ::= expr ";" ;
expr          ::= logic_or ;
logic_or      ::= logic_and { ("||" | "or") logic_and } ;
logic_and     ::= range_expr { ("&&" | "and") range_expr } ;
range_expr    ::= compare [ "..." compare ] ;
compare       ::= add { ("==" | "!=" | "<" | ">" | "<=" | ">=" | "->") add } ;
add           ::= multiply { ("+" | "-") multiply } ;
multiply      ::= unary { ("*" | "/") unary } ;
unary         ::= ("-" | "!" | "not") unary | power ;
power         ::= primary [ "^" unary ] ;
primary       ::= NUM | STR | REGEX | "null" | "true" | "false"
                | "(" expr ")" | array | dictionary | range_call
                | lambda | call_or_index ;
array         ::= "[" [ expr { "," expr } ] "]" ;
dictionary    ::= "{" [ expr ":" expr { "," expr ":" expr } ] "}" ;
range_call    ::= "range" "(" expr "," expr [ "," expr ] ")" ;
call_or_index ::= IDENT { call | "[" expr "]" | "." IDENT [ call ] } ;
call          ::= "(" [ expr { "," expr } ] ")" ;
```

### 13. Running and implementation notes

- The command-line usage is `qsandi script.sand`; `--version` prints `3.2.0`.
- In the current CMake project, Qt Widgets and Qt Network are controlled by `SAND_ENABLE_QT_WIDGETS` and `SAND_ENABLE_QT_NETWORK` (both default ON). Optional OpenGL/Quick widgets additionally depend on the corresponding Qt 6 components.
- Static argument checking applies to recognized functions and built-ins; dynamic calls cannot all be resolved statically.
- Prefer brace blocks, explicit semicolons, explicit types, and supported built-ins for predictable behavior.

