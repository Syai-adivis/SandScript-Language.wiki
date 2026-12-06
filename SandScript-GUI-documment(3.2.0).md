# SandScript Widget Properties & Slots 手册 / Manual
## 中文

### 1. 最小窗口与标识符

用 `widget Type { ... }` 创建 widget。最外层 widget 会显示为窗口；嵌套 widget 作为父 widget 的子级。`property Ident = name` 将当前 widget 绑定到脚本标识符 `name`；右侧必须是裸标识符，不能加引号。之后可用 `name.property` 读写属性。

```sand
widget Window {
    property title = "Counter";
    property width = 320;
    property height = 180;

    widget VerticalLayout {
        widget Label {
            property Ident = caption;
            property text = "Count: 0";
        }

        widget Button {
            property text = "Add";
            slot clicked >> lambda() {
                caption.text = "Count: 1";
            };
        }
    }
}
```

属性语句在创建子 widget 的顺序中执行。由于布局容器可见性/窗口显示由运行时处理，主窗口关闭后事件循环退出。Qt Widgets 若未编入程序，`widget` 声明不具备可用的 Qt 支持。

### 2. 支持的 widget 类型

`widget` 后的类型名区分大小写：

| SandScript 类型 | Qt 控件/行为 |
|---|---|
| `Window`, `Widget` | 顶层窗口 / 普通容器 |
| `VerticalLayout`, `HorizontalLayout`, `GridLayout`, `FormLayout` | 对应 Qt 布局容器；顶层布局会自动创建窗口宿主 |
| `Label`, `Button`, `ToolButton`, `CommandLinkButton`, `DialogButtonBox` | 标签、按钮、对话框按钮盒 |
| `TextBox`, `TextArea`, `PlainText`, `TextBrowser` | 单行输入、多行富文本、多行纯文本、浏览器文本 |
| `CheckBox`, `RadioButton`, `GroupBox` | 复选框、单选框、分组框 |
| `ComboBox`, `FontComboBox`, `KeySequenceEdit` | 下拉框、字体选择器、快捷键编辑器 |
| `Slider`, `HorizontalSlider`, `VerticalSlider`, `Dial` | 滑块/旋钮；`Slider` 默认水平 |
| `HorizontalScrollBar`, `VerticalScrollBar` | 水平/垂直滚动条 |
| `ProgressBar`, `SpinBox`, `DoubleSpinBox` | 进度条、整数/浮点微调框 |
| `DateEdit`, `TimeEdit`, `DateTimeEdit`, `Calendar` | 日期、时间、日期时间编辑器、日历 |
| `ListView`, `ModelListView`, `ListWidget` | 列表视图；前两个采用内建标准 item model |
| `TreeView`, `ModelTreeView`, `TableView`, `ColumnView`, `UndoView` | 模型视图；创建时配置标准 item model |
| `TableWidget`, `TreeWidget` | item-based 表格/树 |
| `TabWidget`, `ToolBox`, `StackWidget`, `Splitter`, `MdiArea`, `DockWidget`, `ScrollArea` | 页面/容器控件 |
| `Frame`, `HorizontalLine`, `VerticalLine` | 框架、水平线、垂直线 |
| `HorizontalSpacer`, `VerticalSpacer` | 布局伸缩项 |
| `LCDNumber`, `MenuBar`, `ToolBar`, `StatusBar`, `GraphicsView` | 对应 Qt 控件 |
| `Image` | QLabel 图像控件；使用 `pixmap` 加载图片 |
| `Canvas` | SandScript 简易绘图控件 |
| `OpenGLWidget` | 可选；需 Qt6 OpenGLWidgets |
| `QuickWidget`, `QmlWidget` | 可选；需 Qt6 QuickWidgets |

列表/表格模型控件初始化为标准 item model。`GridLayout` 将新增控件逐行放在第 0 列；`FormLayout` 将控件作为一行追加。向 `TabWidget`、`ToolBox`、`StackWidget`、`Splitter`、`MdiArea` 或 `DockWidget` 添加嵌套 widget 时按相应容器规则处理；标签/工具箱页名称取子 widget 的 `title`。

### 3. 通用属性

属性通过 `property name = expr;` 设置，或通过 `widgetId.name = expr;` 更新。下表区分可设置、可读取与适用类型；不适用的内建属性会报错。

| 属性 | 值类型 | 支持对象 / 行为 |
|---|---|---|
| `x`, `y` | 整数 | 读写 widget 位置。 |
| `width`, `height` | 整数 | 读写尺寸。 |
| `visible` / `isShow` | 数字布尔值 | 读写显示状态；两个名称等价。 |
| `enabled` | 数字布尔值 | 读写启用状态。 |
| `title` | 字符串 | 读写窗口标题；`GroupBox` 映射为分组框标题。TabWidget/ToolBox 子页标题也取此值。 |
| `text` | 字符串 | QLabel、按钮、TextBox、TextArea、PlainText、CheckBox、RadioButton、GroupBox 等控件文本；其他 widget 写入时映射为窗口标题。 |
| `anchorLeft`, `anchorRight`, `anchorTop`, `anchorBottom` | 数字布尔值 | 控制子 widget 对父容器边缘锚定。 |
| `anchorMargins` | 整数 | 锚点边距；设置锚点属性时应用几何布局。 |
| `weith` | — | 只读兼容拼写，读取宽度；写入不属于专用属性。请使用 `width`。 |

SandScript 没有独立的布尔字面量类型：`true`/`false` 即 `1`/`0`。`enabled`、`visible`、锚点与 `checked` 均要求数字值；`1` 表示真。

### 4. 控件专用属性

| 属性 | SandScript 类型 | 适用控件与细节 |
|---|---|---|
| `value` | 数字 | `Slider`/滚动条、`ProgressBar`、`SpinBox`、`DoubleSpinBox`。DoubleSpinBox 可用小数；其余按整数处理。 |
| `minimum`, `maximum` | 数字 | 上述滑块/滚动条、进度条、整数/浮点微调框范围。 |
| `checked` | 数字布尔值 | `Button`、`CheckBox`、`RadioButton`；设置 QPushButton 时会使其成为可选中按钮。 |
| `currentIndex` | 整数 | `ComboBox`、`TabWidget`、item view。item view 的索引设置为指定行的第 0 列。 |
| `currentText` | 字符串 | 读取 ComboBox、ListWidget、item view、FontComboBox 当前文本/字体族。写入仅支持 FontComboBox。 |
| `items` | 字符串数组或逗号分隔字符串 | `ComboBox`、`ListWidget`、标准模型视图、`TableWidget`。设置会清空并替换现有项；表格/多列模型按行优先填入。 |
| `currentRow`, `currentColumn` | 整数 | ListWidget、TableWidget、模型视图的当前选择；`currentColumn` 也适用于 TableView 等模型视图。 |
| `rowCount`, `columnCount` | 非负整数 | TableWidget 或标准 item model。 |
| `placeholderText` | 字符串 | TextBox、TextArea。 |
| `readOnly` | 数字布尔值 | TextBox、TextArea。 |
| `orientation` | `"horizontal"` / `"vertical"` | Slider、滚动条；`HorizontalSlider` 等类型也可在创建后调整。 |
| `date` | `"YYYY-MM-DD"` | DateEdit。 |
| `time` | `"HH:mm:ss"` 或 `"HH:mm:ss.zzz"` | TimeEdit、DateTimeEdit。 |
| `dateTime` | ISO 8601 字符串 | DateTimeEdit。 |
| `currentFont` | 字体族字符串 | FontComboBox；读取/写入。 |
| `keySequence` | 快捷键字符串 | KeySequenceEdit；使用 Qt PortableText 解析。 |
| `buttons` | 字符串数组或逗号分隔字符串 | DialogButtonBox；可用 `ok`, `cancel`, `yes`, `no`, `save`, `open`, `apply`, `close`, `reset`, `help`。 |
| `pixmap` | 文件路径字符串 | Image；加载失败会报错。 |
| `background` | 颜色字符串 | Canvas 背景色，例如 `"white"`、`"#f0f0f0"`。 |
| `drawLine` | 4 个整数的数组 | Canvas；`[x1, y1, x2, y2]`。 |
| `drawRect` | 4 个整数的数组 | Canvas；`[x, y, width, height]`。 |
| `drawText` | `[x, y, text]` | Canvas；前两项整数，最后一项字符串。 |

通过属性读取支持的控件值（如 `value`、`checked`、`currentIndex`、`items`、`text`）会返回数字、字符串或数组。**设置表格 `items` 会填充单元格文本，不提供单独的单元格对象 API。**

```sand
widget Window {
    property title = "Controls";
    property width = 420;
    property height = 260;

    widget VerticalLayout {
        widget TextBox {
            property Ident = nameInput;
            property placeholderText = "Your name";
        }
        widget ComboBox {
            property Ident = choice;
            property items = ["Red", "Green", "Blue"];
            property currentIndex = 1;
        }
        widget ProgressBar {
            property value = 35;
            property minimum = 0;
            property maximum = 100;
        }
    }
}
```

### 5. 自定义动态属性与布局注意事项

未列在专用属性表中的属性会作为 Qt dynamic property 设置。该回退路径只接受数字或字符串；读取时仅能转回 SandScript 数字、字符串或布尔值。动态属性适合应用自己的标记/值，不会自动变成 SandScript 控件 API。

### 6. 属性绑定与响应式更新

控件属性表达式可引用已声明标识符的控件属性。运行时会追踪表达式中识别到的源属性，在对应源事件发生后重新计算目标属性。例如文本输入内容改变时，绑定到它的另一个控件属性可刷新。

```sand
widget Window {
    property title = "Live binding";

    widget VerticalLayout {
        widget TextBox {
            property Ident = editor;
            property text = "type here";
        }
        widget Label {
            property text = editor.text;
        }
    }
}
```

追踪由控件事件实现，不是完整的通用数据绑定系统。已覆盖的常见变化包含尺寸/位置/显示、滑块/进度值、输入文本、复选状态、列表/表格选择、日期时间、tab index 等；任意 C++ 属性变化或每一种 Qt 信号都不保证触发绑定。

### 7. Qt widget slots：语法和回调

在当前 widget 声明体内写 `slot signalName >> expression`。左侧是当前 widget 的 Qt signal 名；右侧必须是有实现的函数值，通常写 `lambda() { ... }`。信号参数不会传给 SandScript 回调；使用无参数 lambda。该语法只能放在 `widget { ... }` 的成员位置。

```sand
widget Button {
    property text = "Click";
    slot clicked >> lambda() {
        outputLine("clicked");
    };
}
```

也可在表达式层使用 `(widgetObject >> callback)` 或 `(widgetObject !> callback)` 进行 SandScript 普通对象的连接/断开；它们不是 Qt widget 属性语法。Qt widget 连接目前由 `slot ... >> ...` 声明并由运行时绑定原生 signal。

### 8. 支持的 Qt signals

| Widget 类别 | 可用 signal 名 | 备注 |
|---|---|---|
| `Button`、`ToolButton`、`CommandLinkButton`、`CheckBox`、`RadioButton`、`DialogButtonBox` 等按钮 | `clicked`, `pressed`, `released`, `toggled` | 回调无参数；`clicked` / `toggled` 的 Qt 布尔参数被丢弃。 |
| `Slider`、`HorizontalSlider`、`VerticalSlider`、滚动条、`Dial` | `valueChanged` | 数值参数不传入回调。 |
| `SpinBox`, `DoubleSpinBox` | `valueChanged` | 整数/浮点值不传入回调。 |
| `TextBox` (`QLineEdit`) | `textChanged` | 输入文本不传入回调。 |
| `PlainText` (`QPlainTextEdit`) | `textChanged` | 注意：`TextArea` 是 `QTextEdit`，当前 signal adapter 未显式接入 `QTextEdit::textChanged`。 |
| `KeySequenceEdit` | `keySequenceChanged` | 参数被丢弃。 |
| `FontComboBox` | `currentFontChanged` | 参数被丢弃。 |
| `ComboBox` | `currentIndexChanged`, `activated` | 索引不传入回调。 |
| `ListWidget` | `currentRowChanged`, `currentItemChanged` | 当前实现两种名称都连接到 current-row-change。 |
| `TableWidget` | `currentCellChanged` | 行列参数不传入回调。 |
| `ListView` / `TableView` 等 item view | `currentChanged`, `currentIndexChanged`, `currentRowChanged`, `currentCellChanged` | 需有 selection model；名称映射到当前项变化。 |
| `DateEdit`, `TimeEdit`, `DateTimeEdit` | `dateChanged`, `timeChanged`, `dateTimeChanged` | 由 `QDateTimeEdit` adapter 接收。 |
| `TabWidget` | `currentChanged` | index 参数不传入回调。 |

### 9. 窗口、布局与生命周期

- 顶层 `Window`、普通 widget 或顶层 layout host 在声明结束后显示；子控件自动挂到当前父控件。
- 每个 widget 只能有一个 layout。布局内控件按创建顺序添加。
- `TabWidget` 页名和 `ToolBox` 页名从子 widget 的 `title` 取值；`StackWidget`、`Splitter`、`MdiArea`、`DockWidget` 的子项按容器规则添加。DockWidget 最多接受一个子控件。
- Qt 回调执行时会暂时恢复该 widget 的当前上下文；回调中可访问外层作用域变量以及通过 `Ident` 注册的控件。
- 定时器/对话框也依赖 QApplication。若程序中已有非 Widgets 的 `QCoreApplication`，不能再由 runtime 创建 Widgets 应用。

### 10. Widget class 的实现边界

Parser 识别 `widget class Name [: Base] { ... }`、`export property name = expr;`和`export widget child { ... }`。当前解释器会将 widget class 按其基类型（缺省为 `Widget`）创建，并应用导出的 property / child widget。。

### 11. 排错清单

1. 确认 CMake 构建启用了 `SAND_ENABLE_QT_WIDGETS`，且机器能找到 Qt6 Widgets。
2. widget 类型拼写/大小写需与表格完全一致。
3. `Ident` 的值必须为裸标识符，例如 `property Ident = input;`。
4. `text`, `title`, `placeholderText`, `items`, `orientation`, `date` 等属性需使用正确值类型；SandScript 不会自动把数字/数组转成字符串。
5. 确认属性适用于对应控件：例如 `placeholderText` 仅适用于 TextBox/TextArea，`pixmap` 仅适用于 Image，`drawLine` 等仅适用于 Canvas。
6. slot 必须写在 widget 的声明体中；信号名和类型组合必须出现在支持表内，回调需是无参数 lambda 或已实现函数。
7. 表格/列表的 `items` 是初始化内容设置，不是逐个 cell/item 的增删 API。

## English

### 1. Minimal window and identifiers

Create a widget with `widget Type { ... }`. A root widget is shown as a window; nested widgets become children of the current parent. `property Ident = name` binds the current widget to the bare identifier `name` (do not quote it). Access its properties later through `name.property`.

```sand
widget Window {
    property title = "Counter";
    property width = 320;
    property height = 180;

    widget VerticalLayout {
        widget Label {
            property Ident = caption;
            property text = "Count: 0";
        }

        widget Button {
            property text = "Add";
            slot clicked >> lambda() {
                caption.text = "Count: 1";
            };
        }
    }
}
```

Properties execute as each widget is created. The runtime manages root visibility and the Qt event loop. A build without Qt Widgets cannot provide usable Qt widget support.

### 2. Supported widget types

Type names after `widget` are case-sensitive:

| SandScript type | Qt control / behavior |
|---|---|
| `Window`, `Widget` | Top-level window / generic container |
| `VerticalLayout`, `HorizontalLayout`, `GridLayout`, `FormLayout` | Corresponding Qt layouts; a root layout gets an automatically created window host |
| `Label`, `Button`, `ToolButton`, `CommandLinkButton`, `DialogButtonBox` | Labels, buttons, dialog button box |
| `TextBox`, `TextArea`, `PlainText`, `TextBrowser` | Single-line input, rich multiline, plain multiline, browser text |
| `CheckBox`, `RadioButton`, `GroupBox` | Check box, radio button, group box |
| `ComboBox`, `FontComboBox`, `KeySequenceEdit` | Combo, font selector, key-sequence editor |
| `Slider`, `HorizontalSlider`, `VerticalSlider`, `Dial` | Sliders/dial; `Slider` defaults to horizontal |
| `HorizontalScrollBar`, `VerticalScrollBar` | Horizontal/vertical scroll bars |
| `ProgressBar`, `SpinBox`, `DoubleSpinBox` | Progress bar, integer/floating-point spin boxes |
| `DateEdit`, `TimeEdit`, `DateTimeEdit`, `Calendar` | Date, time, date-time editors, calendar |
| `ListView`, `ModelListView`, `ListWidget` | List views; the first two use a built-in standard item model |
| `TreeView`, `ModelTreeView`, `TableView`, `ColumnView`, `UndoView` | Model views initialized with a standard item model |
| `TableWidget`, `TreeWidget` | Item-based table/tree |
| `TabWidget`, `ToolBox`, `StackWidget`, `Splitter`, `MdiArea`, `DockWidget`, `ScrollArea` | Page/container widgets |
| `Frame`, `HorizontalLine`, `VerticalLine` | Frame, horizontal line, vertical line |
| `HorizontalSpacer`, `VerticalSpacer` | Expanding layout spacers |
| `LCDNumber`, `MenuBar`, `ToolBar`, `StatusBar`, `GraphicsView` | Corresponding Qt controls |
| `Image` | QLabel-based image control; load an image with `pixmap` |
| `Canvas` | Basic SandScript drawing widget |
| `OpenGLWidget` | Optional; requires Qt6 OpenGLWidgets |
| `QuickWidget`, `QmlWidget` | Optional; requires Qt6 QuickWidgets |

Model-view widgets are initialized with a standard item model. `GridLayout` inserts children sequentially in column 0; `FormLayout` appends one row per child. Children added to `TabWidget`, `ToolBox`, `StackWidget`, `Splitter`, `MdiArea`, or `DockWidget` follow the respective container rules. Tab/toolbox page labels use the child widget's `title`.

### 3. Common properties

Set properties with `property name = expr;` or update them with `widgetId.name = expr;`. The table identifies type, availability, and widget mapping; using a built-in property on an incompatible widget raises an error.

| Property | Value type | Supported objects / behavior |
|---|---|---|
| `x`, `y` | Integer | Read/write widget position. |
| `width`, `height` | Integer | Read/write size. |
| `visible` / `isShow` | Numeric boolean | Read/write visibility; the names are aliases. |
| `enabled` | Numeric boolean | Read/write enabled state. |
| `title` | String | Read/write window title; maps to `GroupBox` title. Also supplies tab/toolbox child labels. |
| `text` | String | Text for QLabel, buttons, TextBox, TextArea, PlainText, CheckBox, RadioButton, GroupBox, etc.; setting on other widgets maps to window title. |
| `anchorLeft`, `anchorRight`, `anchorTop`, `anchorBottom` | Numeric boolean | Anchor a child widget to parent edges. |
| `anchorMargins` | Integer | Anchor margin; geometry is applied when an anchor property is set. |
| `weith` | — | Read-only compatibility typo for width. Use `width` for writes. |

SandScript has no separate boolean literal type: `true`/`false` are `1`/`0`. `enabled`, visibility, anchors, and `checked` require numeric values; `1` is true.

### 4. Control-specific properties

| Property | SandScript type | Applicable widgets and details |
|---|---|---|
| `value` | Number | `Slider`/scroll bars, `ProgressBar`, `SpinBox`, `DoubleSpinBox`. DoubleSpinBox accepts decimals; others use integers. |
| `minimum`, `maximum` | Number | Range for those sliders/scroll bars, progress bars, and spin boxes. |
| `checked` | Numeric boolean | `Button`, `CheckBox`, `RadioButton`; setting it makes a QPushButton checkable. |
| `currentIndex` | Integer | `ComboBox`, `TabWidget`, item views. For item views, selects the requested row in column 0. |
| `currentText` | String | Reads current text from ComboBox, ListWidget, item view, or font family from FontComboBox. Writable only on FontComboBox. |
| `items` | String array or comma-separated string | `ComboBox`, `ListWidget`, standard model views, `TableWidget`. Replaces existing entries; table/multi-column models are filled row-major. |
| `currentRow`, `currentColumn` | Integer | Current selection in ListWidget, TableWidget, and model views; `currentColumn` also applies to TableView and other model views. |
| `rowCount`, `columnCount` | Non-negative integer | TableWidget or standard item model. |
| `placeholderText` | String | TextBox, TextArea. |
| `readOnly` | Numeric boolean | TextBox, TextArea. |
| `orientation` | `"horizontal"` / `"vertical"` | Slider and scroll bar; can also change the orientation of `HorizontalSlider` etc. after creation. |
| `date` | `"YYYY-MM-DD"` | DateEdit. |
| `time` | `"HH:mm:ss"` or `"HH:mm:ss.zzz"` | TimeEdit, DateTimeEdit. |
| `dateTime` | ISO 8601 string | DateTimeEdit. |
| `currentFont` | Font-family string | FontComboBox; readable and writable. |
| `keySequence` | Key-sequence string | KeySequenceEdit; parsed as Qt PortableText. |
| `buttons` | String array or comma-separated string | DialogButtonBox; values: `ok`, `cancel`, `yes`, `no`, `save`, `open`, `apply`, `close`, `reset`, `help`. |
| `pixmap` | File-path string | Image; load failures raise an error. |
| `background` | Color string | Canvas background, e.g. `"white"` or `"#f0f0f0"`. |
| `drawLine` | Array of 4 integers | Canvas; `[x1, y1, x2, y2]`. |
| `drawRect` | Array of 4 integers | Canvas; `[x, y, width, height]`. |
| `drawText` | `[x, y, text]` | Canvas; integer coordinates and a string. |

Reading supported control properties (`value`, `checked`, `currentIndex`, `items`, `text`, etc.) yields a number, string, or array. **Setting `items` on a table fills cell text; there is no separate cell-object API.**

```sand
widget Window {
    property title = "Controls";
    property width = 420;
    property height = 260;

    widget VerticalLayout {
        widget TextBox {
            property Ident = nameInput;
            property placeholderText = "Your name";
        }
        widget ComboBox {
            property Ident = choice;
            property items = ["Red", "Green", "Blue"];
            property currentIndex = 1;
        }
        widget ProgressBar {
            property value = 35;
            property minimum = 0;
            property maximum = 100;
        }
    }
}
```

### 5. Dynamic properties and layout caveats

### 6. Property bindings and reactive updates

A widget property expression can reference properties of previously identified widgets. The runtime tracks recognized source properties in the expression and reevaluates the target property when the corresponding source event occurs.

```sand
widget Window {
    property title = "Live binding";

    widget VerticalLayout {
        widget TextBox {
            property Ident = editor;
            property text = "type here";
        }
        widget Label {
            property text = editor.text;
        }
    }
}
```

This is event-based tracking, not a general-purpose data-binding system. Common tracked changes include size/position/visibility, slider/progress values, input text, checked state, list/table selection, date/time, and tab index. Arbitrary C++ property changes and every Qt signal are not guaranteed to trigger a binding.

### 7. Qt widget slots: syntax and callbacks

Inside a widget declaration, write `slot signalName >> expression`. The left side is a Qt signal supported by the current widget; the right side must be a function value with an implementation, usually `lambda() { ... }`. Signal arguments are not passed into SandScript; use a no-argument lambda. This syntax belongs inside a `widget { ... }` body.

```sand
widget Button {
    property text = "Click";
    slot clicked >> lambda() {
        outputLine("clicked");
    };
}
```

At expression level, `(widgetObject >> callback)` / `(widgetObject !> callback)` connect/disconnect a SandScript ordinary object. They are not Qt widget property syntax. Qt widget signal connections are declared using `slot ... >> ...` and bound by the runtime.

### 8. Supported Qt signals

Signal names are case-sensitive. Only the names below are explicitly connected by the runtime; other Qt signals are not automatically exposed.

| Widget category | Supported signal names | Notes |
|---|---|---|
| `Button`, `ToolButton`, `CommandLinkButton`, `CheckBox`, `RadioButton`, `DialogButtonBox`, etc. | `clicked`, `pressed`, `released`, `toggled` | No callback arguments; Qt bool arguments for `clicked`/`toggled` are discarded. |
| `Slider`, `HorizontalSlider`, `VerticalSlider`, scroll bars, `Dial` | `valueChanged` | Numeric argument is discarded. |
| `SpinBox`, `DoubleSpinBox` | `valueChanged` | Integer/floating value is discarded. |
| `TextBox` (`QLineEdit`) | `textChanged` | Text is not passed to the callback. |
| `PlainText` (`QPlainTextEdit`) | `textChanged` | Note: `TextArea` is `QTextEdit`; the current signal adapter does not explicitly connect `QTextEdit::textChanged`. |
| `KeySequenceEdit` | `keySequenceChanged` | Argument is discarded. |
| `FontComboBox` | `currentFontChanged` | Argument is discarded. |
| `ComboBox` | `currentIndexChanged`, `activated` | Index is not passed to the callback. |
| `ListWidget` | `currentRowChanged`, `currentItemChanged` | Both names currently connect to current-row change. |
| `TableWidget` | `currentCellChanged` | Row/column arguments are discarded. |
| `ListView` / `TableView` and other item views | `currentChanged`, `currentIndexChanged`, `currentRowChanged`, `currentCellChanged` | Requires a selection model; names map to current-item change. |
| `DateEdit`, `TimeEdit`, `DateTimeEdit` | `dateChanged`, `timeChanged`, `dateTimeChanged` | Handled by the `QDateTimeEdit` adapter. |
| `TabWidget` | `currentChanged` | Index argument is discarded. |

This mechanism cannot listen to arbitrary Qt signals. For example, `ProgressBar` has no exposed widget signal. Unsupported widget/signal combinations fail at runtime.

### 9. Windows, layouts, and lifecycle

- A root `Window`, generic widget, or root layout host is shown after declaration; nested widgets attach to the current parent.
- A widget can have only one layout. Child controls are added in creation order.
- `TabWidget` and `ToolBox` labels use each child widget's `title`. Children of `StackWidget`, `Splitter`, `MdiArea`, and `DockWidget` are added according to container behavior. A DockWidget accepts at most one child.
- During a Qt callback, the runtime restores the current widget context temporarily; the callback can access outer-scope variables and widgets registered with `Ident`.
- Timers and dialogs also require QApplication. If a non-Widgets `QCoreApplication` already exists, the runtime cannot create a Widgets application afterward.

### 10. Widget class implementation boundary

The parser recognizes `widget class Name [: Base] { ... }`, `export property name = expr;`, `export widget child { ... }`, and `export signal name;`. The current interpreter creates a widget class using its base type (default `Widget`) and applies exported properties/child widgets. The current runtime does not register `export signal` as a connectable custom Qt signal; do not treat it as implemented.

### 11. Troubleshooting checklist

1. Ensure the CMake build enables `SAND_ENABLE_QT_WIDGETS` and Qt6 Widgets is available.
2. Widget type names and case must match the table.
3. `Ident` must be assigned a bare identifier, e.g. `property Ident = input;`.
4. Match property value types: `text`, `title`, `placeholderText`, `items`, `orientation`, and `date` require the documented types. SandScript does not automatically convert numbers/arrays to strings.
5. Verify the property applies to the widget: `placeholderText` is for TextBox/TextArea, `pixmap` for Image, and drawing properties for Canvas.
6. Declare slots inside a widget body. The widget/signal pair must be supported, and the callback must be a no-argument lambda or an implemented function.
7. `items` initializes/replaces list or table content; it is not an API for incremental cell/item operations.

