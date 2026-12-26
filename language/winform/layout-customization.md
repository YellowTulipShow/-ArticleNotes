# 如何开放控件尺寸让用户自定义调整所有窗体和控件尺寸

让用户自定义调整所有窗体与控件的尺寸，核心思路是**放弃固定坐标，改用布局容器**，把尺寸的控制权从“写死的 Location/Size”转移到“可拖拽的分隔条或百分比比例”上。结合你当前使用的 DevExpress 环境，有两种主路径：**原生 WinForms 布局容器**（通用、免费）和 **DevExpress 布局控件**（与你现有皮肤、TabControl 体系集成更顺）。

---

## 方案一：使用 SplitContainer 创建可拖拽的区域

`SplitContainer` 天然提供了一个**用户可以拖拽的分隔条**，适合把窗口分成“左/右”或“上/下”两个可变区域。

**基本用法**：

- 将 `SplitContainer.Dock` 设为 `Fill`，它会自动占满父容器。
- 把左侧（或上方）的控件放入 `Panel1`，右侧（或下方）的放入 `Panel2`。
- `FixedPanel` 设为 `None`，允许用户自由拖动分隔条；如果希望某一侧固定，设为 `Panel1` 或 `Panel2`。
- `SplitterDistance` 控制初始分割位置。

**关键限制**：`SplitContainer` 只能直接管理**两个**区域。如果你有多个需要独立调整的区块（比如你 Tab 里的多组配置），就需要**嵌套**多个 `SplitContainer`，或者改用方案二。

**针对你的 Tab 布局**：可以在每个 `XtraTabPage` 内放一个 `SplitContainer`，把该页的配置项分成左右两栏（例如左侧放标签+输入框，右侧放说明或扩展选项），用户就可以按自己的屏幕比例拖拽了。

---

## 方案二：TableLayoutPanel 按比例分配，间接实现“可调整”

`TableLayoutPanel` 本身**不提供用户可直接拖拽的分隔条**，但它通过**百分比列宽/行高**让控件随窗体等比缩放，适合“窗口拉大，各区块按比例一起变大”的场景。

**配置步骤**：

1. 拖入 `TableLayoutPanel`，`Dock = Fill`。
2. 编辑列/行，将 `SizeType` 设为 `Percent`，设定比例（如左 40%、右 60%）。
3. 把 `GroupBox` 或配置面板放入对应单元格，内部控件设 `Dock = Fill` 或 `Anchor = Top|Bottom|Left|Right`。

**如果你希望用户能“拖拽”而不是只随窗体缩放**，可以做一个**混合方案**：外层用 `SplitContainer` 提供可拖拽分隔条，内层用 `TableLayoutPanel` 保证每个区域内部的控件按比例自适应。这样用户拖动分隔条时，两侧内部的布局也会跟着协调缩放。

---

## 方案三：DevExpress 专用布局控件（与你的项目最契合）

你已经在用 DevExpress 的 `XtraTabControl` 和皮肤，继续使用它的布局体系可以避免混用原生控件带来的样式不一致。

### 1. SplitContainerControl（DevExpress 版）

与原生 `SplitContainer` 用法几乎一致，但外观受 DevExpress 皮肤控制，并且支持 `FixedPanel` 等相同属性。在你的 `SystemParam` 窗体中，可以把每个 Tab 的内容用 `SplitContainerControl` 分隔，用户即可拖拽调整。

### 2. LayoutControl

`LayoutControl` 是 DevExpress 的表单布局容器，支持**自动排列、间距管理、嵌套分组**，并且可以对每个 `LayoutItem` 单独设置大小策略（Stretch、Fixed 等）。它更适合“字段标签+输入框”这类表单型布局，用户调整窗口时，输入框自动伸缩而标签保持固定宽度。

### 3. WorkspaceManager（保存/恢复用户布局的关键）

这是 DevExpress 提供的**布局持久化组件**，可以**一键保存和恢复窗体大小、位置以及所有 DevExpress 控件的布局状态**（包括 `SplitContainerControl` 的分割位置、`XtraTabControl` 的选中页等）。

基本用法：

```csharp
// 窗体 Load 时恢复
workspaceManager1.TargetControl = this;
workspaceManager1.SaveTargetControlSettings = true;
if (workspaceManager1.LoadWorkspace("myLayout", "layout.xml", true))
    workspaceManager1.ApplyWorkspace("myLayout");

// 窗体关闭时保存
workspaceManager1.CaptureWorkspace("myLayout", true);
workspaceManager1.SaveWorkspace("myLayout", "layout.xml", true);
```

这样用户**拖拽调整过的分隔条位置、Tab 页尺寸等**都会被记住，下次打开窗体时自动还原。

---

## 布局持久化：让用户的调整“记住”

无论用哪种布局容器，**用户调整后的状态必须保存**，否则下次启动就恢复默认。

| 方案 | 适用场景 | 保存内容 |
|---|---|---|
| **WorkspaceManager**（DevExpress） | 你当前项目 | 窗体 bounds、SplitContainerControl 分割位置、XtraTabControl 选中页、Grid 列宽等 |
| **手动序列化** | 原生 SplitContainer / TableLayoutPanel | 遍历控件，保存 `SplitterDistance`、`ColumnStyles` 的百分比等 |
| **Application Settings** | 简单的窗体 Size/Location | 仅适合窗体本身，不适合内部复杂布局 |

对于你这种**多个 Tab 内有大量分组和分隔条**的场景，`WorkspaceManager` 是投入产出比最高的选择。

---

## 必须遵守的约束

1. **不要混用固定坐标和布局容器**。一旦某个 `XtraTabPage` 内部用了 `SplitContainer` 或 `TableLayoutPanel`，就不要在代码里再手动设置子控件的 `Location` 和 `Size`，否则布局会错乱。
2. **`AutoScroll` 与布局容器的关系**。如果某些 Tab 内容可能超出可视区域，可以给 TabPage 或外层容器开启 `AutoScroll = true`，但布局容器本身会撑满，滚动条通常由更外层的容器处理。
3. **用户调整后要能“重置”**。建议在窗体上提供一个“恢复默认布局”按钮，调用 `WorkspaceManager` 的默认布局加载，或重新初始化 `SplitterDistance` / 列百分比，避免用户把布局拖乱后无法恢复。
4. **DevExpress 控件初始化顺序**。如果 `WorkspaceManager` 恢复布局时涉及 `GridControl` 等复杂控件，可能需要在 `Form.Load` 中先调用 `ForceInitialize()` 再应用布局。

---

## 总结建议

针对你的 `SystemParam` 窗体（Tab + 多分组配置），推荐路径是：

**每个 `XtraTabPage` 内部用 `SplitContainerControl` 做左右分栏（用户可拖拽），分栏内用 `TableLayoutPanel` 做百分比自适应，最后用 `WorkspaceManager` 在窗体关闭/打开时自动保存和恢复所有分隔条位置。** 这样用户既能拖拽调整，又不会因为拖乱而无法还原，同时与你的 DevExpress 皮肤体系完全兼容。
