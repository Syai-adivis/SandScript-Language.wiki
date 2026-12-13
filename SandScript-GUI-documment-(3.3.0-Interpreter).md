# SandScript 控件与属性说明 / SandScript Widgets and Properties Reference

> 本文提供简体中文和英文版本。 / This document is available in Simplified Chinese and English.


## 1. 快速开始

下面的示例创建窗口、标签和按钮。点击按钮时，计数变量递增，标签文本会随变量更新：

```sand
counter: number = 0

widget Window {
    property title = "计数器"
    property width = 320
    property height = 180

    widget VerticalLayout {
        widget Label {
            property Ident = counterLabel
            property text = "当前计数：" + string(counter)
        }

        widget Button {
            property text = "加一"
            slot clicked >> lambda() {
                counter++
            }
        }
    }
}
```

要点：

- `widget 控件名 { ... }` 创建控件；控件嵌套表示父子关系。
- `property 名称 = 表达式` 设置控件属性。
- `property Ident = 标识符` 为控件登记脚本内可引用的标识符；标识符是裸名称，不要加引号。
- `slot clicked >> 函数或lambda` 将 Qt 信号连接到脚本函数。
- 以变量表达式设置的控件属性可跟踪其依赖变量；变量变化时，运行时会重新计算并更新属性。
- 根级控件（包括 `Window`）会由运行时显示；其余子控件由父控件或布局承载。

## 2. 控件清单

以下名称来自 `qt_widget_runtime.h` 的控件工厂。控件名称区分大小写。

### 窗口、容器和布局

| SandScript 控件 | 用途 |
|---|---|
| `Window` | 顶层窗口；嵌套时作为普通子控件 |
| `Widget` | 通用容器 |
| `GroupBox` | 带标题的分组容器 |
| `TabWidget` | 多页选项卡容器 |
| `ToolBox` | 工具箱式分页容器 |
| `MdiArea` | 多文档子窗口区域 |
| `DockWidget` | 停靠容器；当前只接受一个子控件 |
| `ScrollArea` | 滚动区域 |
| `Splitter` | 可分隔的子控件容器 |
| `StackWidget` | 堆叠页面容器 |
| `Frame` | 框架容器 |
| `VerticalLayout` | 纵向布局 |
| `HorizontalLayout` | 横向布局 |
| `GridLayout` | 网格布局 |
| `FormLayout` | 表单布局 |
| `HorizontalSpacer`、`VerticalSpacer` | 横向或纵向弹性空白 |
| `HorizontalLine`、`VerticalLine` | 分隔线 |

布局会按脚本中的子控件声明顺序收纳子控件。当前 `GridLayout` 运行时实现按行放置子控件（列为 0）；不要依赖 `rows`、`columns` 属性来配置网格行列。若需要精确行列定位，请先核对当前版本的实现。

### 文本、按钮和输入

| SandScript 控件 | Qt 控件 / 用途 |
|---|---|
| `Label` | 文本标签 |
| `Button` | 普通按钮 |
| `ToolButton` | 工具按钮 |
| `CommandLinkButton` | 命令链接按钮 |
| `DialogButtonBox` | 标准对话框按钮组 |
| `TextBox` | 单行文本输入框 |
| `TextArea` | 多行文本编辑框 |
| `PlainText` | 纯文本编辑框 |
| `TextBrowser` | 富文本浏览控件 |
| `CheckBox` | 复选框 |
| `RadioButton` | 单选按钮 |
| `ComboBox` | 下拉选择框 |
| `FontComboBox` | 字体选择框 |
| `KeySequenceEdit` | 快捷键编辑框 |

### 数值、日期和选择控件

| SandScript 控件 | 用途 |
|---|---|
| `Slider`、`HorizontalSlider`、`VerticalSlider` | 水平/垂直滑块 |
| `ProgressBar` | 进度条 |
| `SpinBox`、`DoubleSpinBox` | 整数/浮点数微调框 |
| `HorizontalScrollBar`、`VerticalScrollBar` | 水平/垂直滚动条 |
| `Dial` | 旋钮 |
| `DateEdit` | 日期编辑 |
| `TimeEdit` | 时间编辑 |
| `DateTimeEdit` | 日期时间编辑 |
| `Calendar` | 日历 |

### 列表、表格、树和其他控件

| SandScript 控件 | 用途 |
|---|---|
| `ListWidget` | 项目列表 |
| `ListView`、`ModelListView` | 列表视图（运行时提供标准项目模型） |
| `TableWidget` | 项目表格 |
| `TableView` | 表格视图（运行时提供标准项目模型） |
| `TreeWidget` | 树形项目控件 |
| `TreeView`、`ModelTreeView` | 树视图（运行时提供标准项目模型） |
| `ColumnView` | 列视图 |
| `UndoView` | 撤销历史视图 |
| `Image` | 图片标签；使用 `pixmap` 设置图片路径 |
| `Canvas` | 自绘画布 |
| `LCDNumber` | LCD 数字显示 |
| `MenuBar`、`ToolBar`、`StatusBar` | 菜单栏、工具栏、状态栏 |
| `GraphicsView` | 图形视图 |

`OpenGLWidget` 需要构建时启用 Qt OpenGLWidgets；`QuickWidget` 和 `QmlWidget` 需要启用 Qt QuickWidgets。未启用相应模块时，创建这些控件会报错。

## 3. 通用属性

控件属性写在控件块内。除特别注明外，属性名大小写敏感。

| 属性 | 类型 | 作用与适用范围 |
|---|---|---|
| `Ident` | 裸标识符 | 登记控件标识符，用于脚本中引用控件或绑定其他控件属性；这是 SandScript 的特殊属性，不是 Qt 属性。 |
| `x`、`y` | 数字 | 控件位置。 |
| `width`、`height` | 数字 | 控件宽、高。 |
| `title` | 字符串 | 窗口标题；对 `GroupBox` 设置组标题。 |
| `text` | 字符串 | 标签、按钮、输入框等文本；对普通窗口作为窗口标题。 |
| `visible`、`isShow` | 布尔值 | 显示或隐藏控件，二者为同一运行时属性。 |
| `enabled` | 布尔值 | 启用或禁用控件。 |
| `anchorLeft`、`anchorRight`、`anchorTop`、`anchorBottom` | 布尔值 | 将控件边缘锚定到父控件对应边缘。 |
| `anchorMargins` | 整数 | 锚定边距，默认值为 0。 |

`width`、`height`、位置和锚点适用于手动几何布局；在布局管理器中，控件尺寸可能同时受布局规则影响。读取 `width` 时运行时也接受旧拼写 `weith`，建议始终使用 `width`。

### 示例：控件标识符和属性读取

```sand
widget Window {
    widget TextBox {
        property Ident = nameInput
        property placeholderText = "请输入名称"
    }

    widget Label {
        property text = "输入内容：" + nameInput.text
    }
}
```

## 4. 控件专用属性

### 按钮和选择状态

| 属性 | 类型 | 适用控件 | 说明 |
|---|---|---|---|
| `checked` | 布尔值 | 按钮、`CheckBox`、`RadioButton` | 读写选中状态；设置按钮的 `checked` 会将按钮设为可选中。 |
| `buttons` | 字符串或字符串数组 | `DialogButtonBox` | 指定标准按钮名称：`ok`、`cancel`、`yes`、`no`、`save`、`open`、`apply`、`close`、`reset`、`help`。名称不区分大小写。 |

### 数值控件

| 属性 | 类型 | 适用控件 | 说明 |
|---|---|---|---|
| `value` | 数字 | `Slider`、`ProgressBar`、`SpinBox`、`DoubleSpinBox` | 当前值。 |
| `minimum`、`maximum` | 数字 | 上述数值控件 | 值的范围。 |
| `orientation` | `"horizontal"` / `"vertical"` | 滑块、滚动条 | 设置方向；字符串必须是所列值之一。 |

### 文本输入控件

| 属性 | 类型 | 适用控件 | 说明 |
|---|---|---|---|
| `placeholderText` | 字符串 | `TextBox`、`TextArea` | 输入提示文字。 |
| `readOnly` | 布尔值 | `TextBox`、`TextArea` | 设为只读或可编辑。 |

### 下拉框、列表、表格和视图

| 属性 | 类型 | 适用控件 | 说明 |
|---|---|---|---|
| `items` | 字符串数组；也接受逗号分隔字符串 | `ComboBox`、`ListWidget`、`TableWidget`、基于标准项目模型的列表/表格/树视图 | 替换控件项目。数组形式更可靠；表格按当前列数顺序填入。 |
| `currentIndex` | 整数 | `ComboBox`、`TabWidget`、项目视图 | 当前索引；项目视图的索引对应行。 |
| `currentText` | 字符串 | `FontComboBox` | 读写当前字体名称。列表项的 `currentText` 可读取当前文本。 |
| `currentRow` | 整数 | 列表、表格、项目视图 | 当前行。 |
| `currentColumn` | 整数 | 表格、项目视图 | 当前列。 |
| `rowCount`、`columnCount` | 整数 | 表格、项目视图 | 项目模型的行数、列数。 |
| `currentFont` | 字符串 | `FontComboBox` | 当前字体族名称。 |

### 日期和快捷键

| 属性 | 类型 | 适用控件 | 说明 |
|---|---|---|---|
| `date` | 字符串 | `DateEdit` | ISO 日期格式 `YYYY-MM-DD`。 |
| `time` | 字符串 | `TimeEdit`、`DateTimeEdit` | `HH:mm:ss`，也可带毫秒。 |
| `dateTime` | 字符串 | `DateTimeEdit` | ISO 8601 日期时间。 |
| `keySequence` | 字符串 | `KeySequenceEdit` | 快捷键序列，使用 Qt PortableText 表示。 |

### 图片和画布

| 属性 | 类型 | 适用控件 | 说明 |
|---|---|---|---|
| `pixmap` | 图片文件路径字符串 | `Image` | 加载图片；路径无效时运行时会报错。 |
| `background` | 颜色值 | `Canvas` | 设置画布背景。 |
| `drawLine` | 数组 | `Canvas` | 绘制线段，数组格式为 `[x1, y1, x2, y2]`。 |
| `drawRect` | 数组 | `Canvas` | 绘制矩形，数组格式为 `[x, y, width, height]`。 |
| `drawText` | 数组 | `Canvas` | 绘制文字，数组格式为 `[x, y, "文本"]`。 |

## 5. 信号与槽

槽连接写在目标控件的控件块内，信号名称使用 Qt 控件的实际信号名：

```sand
func showMessage() begin
    outputLine("按钮已点击")
end

widget Button {
    property text = "点击"
    slot clicked >> showMessage
}
```

也可以使用 lambda：

```sand
counter: number = 0

widget Button {
    property text = "切换状态"
    slot clicked >> lambda() {
        counter++
    }
}
```

常见信号包括按钮的 `clicked` / `toggled`、输入控件的 `textChanged`、下拉框的 `currentIndexChanged`、滑块的 `valueChanged`。实际可连接信号取决于控件的 Qt 信号；不存在的信号或不兼容的参数类型会触发运行时错误。槽函数可声明与信号参数相匹配的类型，例如 `number`、`bool`、`string`。

## 6. 自定义控件类

可声明以已有控件为基础的 widget class，并导出默认属性：

```sand
widget class Panel:Window {
    export property title = "默认面板"
    export property width = 640
    export property height = 480
}

widget Panel {
    property title = "我的面板"
}
```

类名在 `widget class` 声明中注册；创建 `widget Panel` 时使用指定的基础控件类型，并先应用导出的属性，再应用实例块中的属性。实例属性会覆盖同名默认值。

## 7. Qt 属性与注意事项

- 运行时除上述 SandScript 特殊属性外，也支持 Qt 控件中可写且类型可转换的 Qt 元属性，例如 `styleSheet`。属性名必须符合 Qt 属性名和当前控件的属性类型。
- 对 Qt 未声明的属性，运行时可将值保存为动态属性；但动态属性本身不会自动改变控件外观或行为。
- 专用属性只适用于表格中列出的控件类型。对不兼容的控件设置专用属性会产生运行时错误。
- `Ident` 只能赋为裸标识符，例如 `property Ident = submitButton`，不能写成字符串 `"submitButton"`。
- `items` 优先使用数组，如 `property items = ["红色", "蓝色"]`，避免逗号分隔字符串中项目本身含逗号时产生歧义。
- 条件编译控件（`OpenGLWidget`、`QuickWidget`、`QmlWidget`）需要相应 Qt 模块；部署时也应确保 Qt 平台插件和依赖可用。

---

# English Version


## 1. Quick Start

This example creates a window, label, and button. Clicking the button increments a counter and updates the label:

```sand
counter: number = 0

widget Window {
    property title = "Counter"
    property width = 320
    property height = 180

    widget VerticalLayout {
        widget Label {
            property Ident = counterLabel
            property text = "Current count: " + string(counter)
        }

        widget Button {
            property text = "Increment"
            slot clicked >> lambda() {
                counter++
            }
        }
    }
}
```

Key points:

- `widget ControlName { ... }` creates a control; nesting expresses parent-child containment.
- `property name = expression` sets a control property.
- `property Ident = identifier` registers a bare identifier that scripts can use to refer to the control. Do not quote the identifier.
- `slot clicked >> functionOrLambda` connects a Qt signal to a script function.
- Control properties initialized from variable expressions can track those variables and update when they change.
- A root-level widget, including `Window`, is shown by the runtime. Child controls are hosted by their parent or layout.

## 2. Available Controls

The following names come from the widget factory in `qt_widget_runtime.h`. Names are case-sensitive.

### Windows, containers, and layouts

| SandScript control | Purpose |
|---|---|
| `Window` | Top-level window; a regular child widget when nested |
| `Widget` | Generic container |
| `GroupBox` | Group container with a title |
| `TabWidget` | Tabbed page container |
| `ToolBox` | Toolbox-style page container |
| `MdiArea` | Multiple-document subwindow area |
| `DockWidget` | Dock container; currently accepts one child widget |
| `ScrollArea` | Scrollable area |
| `Splitter` | Container with resizable sections |
| `StackWidget` | Stacked-page container |
| `Frame` | Frame container |
| `VerticalLayout` | Vertical layout |
| `HorizontalLayout` | Horizontal layout |
| `GridLayout` | Grid layout |
| `FormLayout` | Form layout |
| `HorizontalSpacer`, `VerticalSpacer` | Expanding horizontal or vertical spacer |
| `HorizontalLine`, `VerticalLine` | Divider lines |

Layouts add children in declaration order. The current `GridLayout` implementation places children in successive rows in column 0; do not rely on `rows` or `columns` properties to configure a grid. Check the current implementation if exact row/column placement is required.

### Text, buttons, and input

| SandScript control | Qt control / purpose |
|---|---|
| `Label` | Text label |
| `Button` | Push button |
| `ToolButton` | Tool button |
| `CommandLinkButton` | Command link button |
| `DialogButtonBox` | Standard dialog button group |
| `TextBox` | Single-line text input |
| `TextArea` | Multi-line text editor |
| `PlainText` | Plain-text editor |
| `TextBrowser` | Rich-text browser |
| `CheckBox` | Check box |
| `RadioButton` | Radio button |
| `ComboBox` | Drop-down selection box |
| `FontComboBox` | Font selector |
| `KeySequenceEdit` | Keyboard shortcut editor |

### Numeric, date, and selection controls

| SandScript control | Purpose |
|---|---|
| `Slider`, `HorizontalSlider`, `VerticalSlider` | Horizontal or vertical slider |
| `ProgressBar` | Progress indicator |
| `SpinBox`, `DoubleSpinBox` | Integer or floating-point spin box |
| `HorizontalScrollBar`, `VerticalScrollBar` | Horizontal or vertical scroll bar |
| `Dial` | Dial control |
| `DateEdit` | Date editor |
| `TimeEdit` | Time editor |
| `DateTimeEdit` | Date-and-time editor |
| `Calendar` | Calendar widget |

### Lists, tables, trees, and other controls

| SandScript control | Purpose |
|---|---|
| `ListWidget` | Item list |
| `ListView`, `ModelListView` | List view (the runtime supplies a standard item model) |
| `TableWidget` | Item table |
| `TableView` | Table view (the runtime supplies a standard item model) |
| `TreeWidget` | Tree item widget |
| `TreeView`, `ModelTreeView` | Tree view (the runtime supplies a standard item model) |
| `ColumnView` | Column view |
| `UndoView` | Undo-history view |
| `Image` | Image label; use `pixmap` to set the image path |
| `Canvas` | Custom-drawing canvas |
| `LCDNumber` | LCD-style numeric display |
| `MenuBar`, `ToolBar`, `StatusBar` | Menu bar, toolbar, and status bar |
| `GraphicsView` | Graphics view |

`OpenGLWidget` requires Qt OpenGLWidgets at build time. `QuickWidget` and `QmlWidget` require Qt QuickWidgets. Creating these controls without the corresponding module produces an error.

## 3. Common Properties

Write properties inside a control block. Names are case-sensitive unless otherwise noted.

| Property | Type | Purpose and scope |
|---|---|---|
| `Ident` | Bare identifier | Registers a control identifier for script references or control-property bindings. This is a SandScript special property, not a Qt property. |
| `x`, `y` | Number | Control position. |
| `width`, `height` | Number | Control width and height. |
| `title` | String | Window title; sets the group title on `GroupBox`. |
| `text` | String | Text for labels, buttons, and input controls; sets the window title on a regular window. |
| `visible`, `isShow` | Boolean | Shows or hides the control; both names map to the same runtime property. |
| `enabled` | Boolean | Enables or disables the control. |
| `anchorLeft`, `anchorRight`, `anchorTop`, `anchorBottom` | Boolean | Anchors the corresponding control edge to the matching parent edge. |
| `anchorMargins` | Integer | Anchor margin; defaults to 0. |

`x`, `y`, `width`, `height`, and anchors are intended for manual geometry. A layout manager may also constrain widget sizing. When reading `width`, the runtime accepts the legacy misspelling `weith`; use `width` in new code.

### Example: identifiers and property reads

```sand
widget Window {
    widget TextBox {
        property Ident = nameInput
        property placeholderText = "Enter a name"
    }

    widget Label {
        property text = "Input: " + nameInput.text
    }
}
```

## 4. Control-Specific Properties

### Buttons and checked state

| Property | Type | Controls | Description |
|---|---|---|---|
| `checked` | Boolean | Buttons, `CheckBox`, `RadioButton` | Reads or sets the checked state. Setting it on a button makes the button checkable. |
| `buttons` | String or array of strings | `DialogButtonBox` | Standard button names: `ok`, `cancel`, `yes`, `no`, `save`, `open`, `apply`, `close`, `reset`, `help`. Names are case-insensitive. |

### Numeric controls

| Property | Type | Controls | Description |
|---|---|---|---|
| `value` | Number | `Slider`, `ProgressBar`, `SpinBox`, `DoubleSpinBox` | Current value. |
| `minimum`, `maximum` | Number | The numeric controls above | Value range. |
| `orientation` | `"horizontal"` / `"vertical"` | Sliders and scroll bars | Sets orientation; the value must be one of the listed strings. |

### Text input controls

| Property | Type | Controls | Description |
|---|---|---|---|
| `placeholderText` | String | `TextBox`, `TextArea` | Placeholder text. |
| `readOnly` | Boolean | `TextBox`, `TextArea` | Makes the editor read-only or editable. |

### Combo boxes, lists, tables, and views

| Property | Type | Controls | Description |
|---|---|---|---|
| `items` | Array of strings; comma-separated string also accepted | `ComboBox`, `ListWidget`, `TableWidget`, and list/table/tree views backed by a standard item model | Replaces the control items. Arrays are recommended; table values are filled in order using the current column count. |
| `currentIndex` | Integer | `ComboBox`, `TabWidget`, item views | Current index; for item views, the index corresponds to a row. |
| `currentText` | String | `FontComboBox` | Reads or sets the current font name. For list items, `currentText` can be read. |
| `currentRow` | Integer | Lists, tables, item views | Current row. |
| `currentColumn` | Integer | Tables, item views | Current column. |
| `rowCount`, `columnCount` | Integer | Tables, item views | Number of model rows or columns. |
| `currentFont` | String | `FontComboBox` | Current font-family name. |

### Date and keyboard shortcut controls

| Property | Type | Controls | Description |
|---|---|---|---|
| `date` | String | `DateEdit` | ISO date format: `YYYY-MM-DD`. |
| `time` | String | `TimeEdit`, `DateTimeEdit` | `HH:mm:ss`, optionally with milliseconds. |
| `dateTime` | String | `DateTimeEdit` | ISO 8601 date and time. |
| `keySequence` | String | `KeySequenceEdit` | Shortcut sequence in Qt PortableText format. |

### Images and canvas

| Property | Type | Controls | Description |
|---|---|---|---|
| `pixmap` | Image file path string | `Image` | Loads an image; an invalid path raises a runtime error. |
| `background` | Color value | `Canvas` | Sets the canvas background. |
| `drawLine` | Array | `Canvas` | Draws a line using `[x1, y1, x2, y2]`. |
| `drawRect` | Array | `Canvas` | Draws a rectangle using `[x, y, width, height]`. |
| `drawText` | Array | `Canvas` | Draws text using `[x, y, "text"]`. |

## 5. Signals and Slots

Declare a slot inside the target control block. Use the actual Qt signal name:

```sand
func showMessage() begin
    outputLine("Button clicked")
end

widget Button {
    property text = "Click"
    slot clicked >> showMessage
}
```

Lambdas can also be used:

```sand
counter: number = 0

widget Button {
    property text = "Toggle"
    slot clicked >> lambda() {
        counter++
    }
}
```

Common signals include button `clicked` / `toggled`, input-control `textChanged`, combo-box `currentIndexChanged`, and slider `valueChanged`. Connectable signals depend on the Qt control. An unknown signal or incompatible argument type raises a runtime error. Slot parameters may declare matching types such as `number`, `bool`, and `string`.

## 6. Custom Widget Classes

Declare a widget class based on an existing control and export default properties:

```sand
widget class Panel:Window {
    export property title = "Default panel"
    export property width = 640
    export property height = 480
}

widget Panel {
    property title = "My panel"
}
```

The class is registered by its name. Creating `widget Panel` uses its specified base control, applies exported defaults first, then applies properties from the instance block. Instance properties override defaults with the same name.

## 7. Qt Properties and Notes

- In addition to the SandScript-specific properties above, the runtime supports writable Qt meta-properties whose values can be converted to the required type, such as `styleSheet`. Property names and types must match the Qt control.
- Properties not declared by Qt may be stored as dynamic properties. A dynamic property does not automatically change the control's appearance or behavior.
- Control-specific properties only apply to the control types listed in the tables. Setting one on an incompatible control raises a runtime error.
- `Ident` must be assigned a bare identifier, for example `property Ident = submitButton`; do not use the string `"submitButton"`.
- Prefer an array for `items`, such as `property items = ["Red", "Blue"]`, to avoid ambiguity when an item contains a comma.
- Conditionally compiled controls (`OpenGLWidget`, `QuickWidget`, `QmlWidget`) require their Qt modules. Deployments must also include the required Qt platform plugins and dependencies.
