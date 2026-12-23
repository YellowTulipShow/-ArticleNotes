# CSS2 → WinForms 布局与样式对照速查表

> 从 CSS2 转向 WinForms，最大的认知转变在于：**CSS 是"声明式样式表"，而 WinForms 是"对象属性模型"**。你不再写选择器和规则，而是直接设置控件的属性；布局也不再是"流"式的，而是由 `Dock`、`Anchor` 和专用布局面板共同决定的"约束式"系统。

---

## 📐 布局与定位 (Layout & Positioning)

| CSS2 属性 | WinForms 对应 | 相同点 | 关键区别 |
|---|---|---|---|
| `position: static/relative/absolute/fixed` | `Location` + `Dock` + `Anchor` | 都能控制元素在容器中的位置 | **核心差异**：WinForms **没有**统一的 `position` 属性。`Location` 是**固定坐标**（类似 `absolute`），`Dock`/`Anchor` 是**约束式**的，父容器尺寸变化时行为由这两个属性动态决定，而不是靠 `top/left/right/bottom` 偏移量。 |
| `top` / `left` | `Location` (Point) | 都指定左上角坐标 | CSS 的 `top/left` 可与 `relative` 配合产生偏移；WinForms 的 `Location` 一旦设置，在 `Dock` 或 `Anchor` 生效时会被**覆盖**，不能手动修改。 |
| `right` / `bottom` | `Anchor` (Right/Bottom) | 都能将元素"钉"在容器右/下边缘 | WinForms 用 `Anchor = Right` 表示"右边缘与父容器右边缘的距离**保持不变**"，而不是设置一个具体的 `right` 值。这与 CSS 的 `right: 10px` 语义完全不同。 |
| `width` / `height` | `Size` / `Width` / `Height` | 都控制元素尺寸 | WinForms 中 `Dock` 或 `Anchor` 会**接管**尺寸计算，此时手动设置的 `Width`/`Height` 可能被覆盖。`Dock=Top` 时，`Height` 被采用但 `Width` 自动拉伸。 |
| `min-width` / `max-width` / `min-height` / `max-height` | `MinimumSize` / `MaximumSize` | 都约束尺寸范围 | WinForms 的 `MinimumSize`/`MaximumSize` 是 `Size` 类型，**同时包含宽高**，不能像 CSS 那样单独约束某一个维度（需配合 `Dock`/`Anchor` 间接实现）。 |
| `margin` | `Margin` (Padding 结构) | 控件**外部**的空间 | **顺序不同**：CSS 是 `Top, Right, Bottom, Left`；WinForms 的 `Margin` 结构是 **`Left, Top, Right, Bottom`**。此外，WinForms 的 `Margin` 在绝对定位 (`Location`) 下不参与布局，主要在流式/表格布局面板中生效。 |
| `padding` | `Padding` (Padding 结构) | 控件**内部**内容与边框的间距 | 同样遵循 `Left, Top, Right, Bottom` 的顺序。在 WinForms 中，父容器的 `Padding` 和子控件的 `Margin` **效果会叠加**。 |
| `display: block/inline/inline-block` | `Dock` / `Anchor` / 布局面板 | 控制元素如何参与布局流 | WinForms **没有** `display` 属性。元素是否"块级"或"内联"是由其**所在父容器**的类型决定的（例如在 `FlowLayoutPanel` 中自动流动，在 `Panel` 中则默认绝对定位）。 |
| `float: left/right` | `FlowLayoutPanel` (FlowDirection) | 实现元素的流式排列 | `FlowLayoutPanel` 是 WinForms 对"浮动流"的**结构化替代**。它通过 `FlowDirection` (LeftToRight/TopDown 等) 和 `WrapContents` 控制排列，而不是靠每个元素的 `float`。 |
| `clear` | `FlowBreak` (FlowLayoutPanel 扩展属性) | 强制换行 | 这是 `FlowLayoutPanel` 提供的**附加属性**，设置在子控件上，效果类似 CSS 的 `clear: both`，用于强制后续控件另起一行或一列。 |
| `overflow` / `overflow-x` / `overflow-y` | `AutoScroll` | 内容超出时显示滚动条 | WinForms 的 `AutoScroll` 是**布尔值**，要么开启（自动按需显示滚动条），要么关闭。不能像 CSS 那样精细控制 `overflow-x: hidden; overflow-y: scroll` 等组合。 |
| `z-index` | `Controls` 集合索引 (Z-order) | 控制叠放次序 | 在 WinForms 中，**后添加的控件在顶层**（集合索引越小越靠顶层，但绘制顺序是反的）。`Dock` 的布局也会受到 Z-order 的影响。 |
| `flexbox` / `grid` | `FlowLayoutPanel` / `TableLayoutPanel` | 提供自动化的多元素布局能力 | WinForms 的布局面板是**专门的容器控件**，而非 CSS 中附加在任何元素上的 `display` 值。`TableLayoutPanel` 支持 `Percent`/`Absolute`/`AutoSize` 三种行列尺寸类型，是响应式布局的核心工具。 |

---

## 🎨 样式与外观 (Styling & Appearance)

| CSS2 属性 | WinForms 对应 | 相同点 | 关键区别 |
|---|---|---|---|
| `background-color` | `BackColor` (Color) | 设置背景色 | WinForms 使用 `System.Drawing.Color` 结构体（如 `Color.Red`, `Color.FromArgb(...)`），而非 CSS 的颜色字符串。 |
| `color` | `ForeColor` (Color) | 设置文本颜色 | 同样是 `Color` 结构体。部分控件（如 `Form`）设置 `ForeColor` 可能不会直接影响其自身绘制，主要供子控件继承。 |
| `border` (复合属性) | `BorderStyle` (枚举) | 设置边框 | **巨大差异**：WinForms 的 `BorderStyle` 只有少数几种预设值：`None`、`FixedSingle` (1px 实线)、`Fixed3D` (凹陷/凸起效果)。**不能**像 CSS 那样自由定义 `border-color`、`border-width`、`border-style` (dashed/dotted 等)。 |
| `font-family` / `font-size` / `font-weight` / `font-style` | `Font` (Font 对象) | 控制文本字体 | WinForms 将字体属性**打包成一个 `Font` 对象**，需通过 `new Font("Arial", 12, FontStyle.Bold)` 等方式整体设置，不能单独修改 `Font.Bold = true` 而不重建对象。 |
| `text-align` | `TextAlign` (ContentAlignment) | 文本对齐 | 枚举值丰富（如 `MiddleLeft`, `MiddleCenter`, `TopRight` 等），同时控制水平和垂直对齐，比 CSS 的 `text-align` + `vertical-align` 组合更直接。 |
| `cursor` | `Cursor` (Cursor) | 鼠标指针样式 | WinForms 使用 `Cursors.Hand`、`Cursors.Default` 等**预定义对象**，不能像 CSS 那样自定义 `url(...)` 指针图片。 |
| `visibility: hidden/visible` | `Visible` (bool) | 控制显示/隐藏 | `Visible = false` 时，控件**不参与布局计算**，其占用的空间会被其他 `Dock`/`Anchor` 控件重新分配，这与 CSS `visibility: hidden`（保留占位）不同；反而更接近 `display: none` 的效果。 |
| `opacity` | `Opacity` (double, Form) | 设置不透明度 | **仅 `Form` 有 `Opacity` 属性**。普通控件**没有**原生的透明度支持，要实现半透明效果通常需要自定义绘制 (`OnPaint`) 或使用 `BackColor` 的 Alpha 通道（部分控件支持）。 |
| `background-image` | `BackgroundImage` (Image) | 设置背景图片 | WinForms 使用 `Image` 对象。`BackgroundImageLayout` 属性可控制平铺、拉伸、居中等等，类似 CSS 的 `background-size`/`background-repeat` 的组合，但选项是预设的枚举值。 |

---

## 🧩 文本与内容 (Text & Content)

| CSS2 属性 | WinForms 对应 | 相同点 | 关键区别 |
|---|---|---|---|
| 元素文本内容 | `Text` (string) | 控件显示的文本 | 这是 WinForms 控件的核心属性，几乎所有控件都有。 |
| `white-space` | 无直接对应 | 控制文本换行 | 取决于具体控件。`Label` 可通过 `AutoSize` 和 `MaximumSize` 间接控制换行；`TextBox` 有 `Multiline` 和 `WordWrap` 属性。没有统一的"空白处理"策略属性。 |
| `text-overflow: ellipsis` | `AutoEllipsis` (bool, 部分控件) | 文本过长时显示省略号 | 并非所有控件都支持。`Label`、`Button` 等控件有 `AutoEllipsis` 属性，但 `TextBox` 没有，需要手动处理。 |

---

## ⚙️ 状态与交互 (State & Interaction)

| CSS2 状态/属性 | WinForms 对应 | 相同点 | 关键区别 |
|---|---|---|---|
| `:hover` / `:focus` / `:active` | 事件 + 代码（或自定义绘制） | 根据交互状态改变外观 | WinForms **没有**伪类选择器。要实现悬停/焦点样式，必须**订阅事件**（如 `MouseEnter`/`MouseLeave`、`Enter`/`Leave`），在事件处理器中**手动修改属性**（如 `BackColor`）。这是从 CSS 转向 WinForms 最需要适应的模式转变之一。 |
| `pointer-events: none` | `Enabled = false` | 禁用交互 | `Enabled = false` 不仅阻止点击，还会使控件**视觉上变为"禁用"状态**（通常文本变灰），与 CSS 的 `pointer-events: none`（仅阻止指针事件，不影响外观）不同。 |
| `user-select: none` | 无直接对应 | 禁止文本选择 | WinForms 中部分控件（如 `Label`）默认不可选择文本；`TextBox` 可通过 `ReadOnly` 禁止编辑，但文本仍可被选中复制。没有统一的"选择禁止"属性。 |
| `display: none` | `Visible = false` | 隐藏并移除布局占位 | **这是最接近的等价物**。如上所述，`Visible = false` 的控件不参与布局，这与 `display: none` 的效果一致。 |

---

## 🧱 容器与继承 (Container & Inheritance)

| CSS2 概念 | WinForms 对应 | 相同点 | 关键区别 |
|---|---|---|---|
| 元素嵌套 / 盒模型 | 控件树 (`Controls` 集合) | 都存在父子层级关系 | WinForms 的控件树是**强类型对象容器**，而非标记文档。父控件通过 `Controls.Add()` 管理子控件，并负责其布局和绘制。 |
| 样式继承（如 `color`, `font`） | 环境属性继承 (Ambient Properties) | 子元素可继承父元素的某些属性 | WinForms 支持**有限的环境属性继承**：如果子控件未显式设置 `Font`、`ForeColor`、`BackColor`，它会使用父容器的值。但**不是所有属性都继承**，也没有 CSS 的 `inherit` 关键字来强制继承。 |
| CSS 选择器（`.class`, `#id`, `element`） | **不存在** | 批量应用样式 | WinForms 没有选择器引擎。样式必须通过**直接设置属性**或**在代码中遍历控件树**来应用。要实现类似"CSS 类"的复用，通常需要编写辅助方法或使用 `Component` 设计器。 |
| 伪元素（`::before`, `::after`） | **不存在** | 添加装饰性内容 | WinForms 没有伪元素概念。任何额外的视觉元素都需要是一个**真实的控件**，或者通过自定义绘制 (`Paint` 事件) 来绘制。 |

---

## 💎 核心思维转变总结

1. **从"声明"到"命令"**：CSS 写 `:hover { background: red }` 是声明规则；WinForms 必须写 `button.MouseEnter += (s,e) => button.BackColor = Color.Red;`。
2. **从"流"到"约束"**：CSS 依赖文档流和 `float`/`flex`/`grid`；WinForms 依赖 `Dock`（贴边）和 `Anchor`（绑定边缘距离），两者都是**父容器驱动的约束**，而非元素自身的流动属性。
3. **从"盒子模型"到"属性包"**：CSS 的 `border` 是丰富的复合属性；WinForms 的 `BorderStyle` 只是一个**有限的枚举**。外观定制能力在 WinForms 中相对受限，深度定制需要走向**自定义绘制**（`UserPaint`）。
4. **没有样式表，只有属性赋值**：不存在"全局样式"的概念。要实现类似的效果，需要自己建立一套**样式辅助类或方法**，在代码中统一赋值。

---

## 🧭 设计布局时的自查问题

理解这些映射和差异后，你在 WinForms 中设计布局时，可以下意识地问自己：

- "在 CSS 里我会用 `flex` / `grid`，这里我应该用 `TableLayoutPanel` 还是 `FlowLayoutPanel`？"
- "CSS 里用 `float` 横向排元素，WinForms 里该用哪个 `FlowDirection`？"
- "CSS 里 `:hover` 变色，WinForms 里该订阅 `MouseEnter` / `MouseLeave` 还是用自定义绘制？"
- "CSS 里 `overflow: auto` 滚动，WinForms 里是 `AutoScroll = true` 吗？"
- "CSS 里 `display: none`，WinForms 里 `Visible = false` 是否等同？"

这些自问能帮助你快速找到正确的工具。
