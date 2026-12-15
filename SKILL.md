---
name: ui
description: 设计现代、功能导向、信息密度合理的 Web UI。当任务涉及设计或实现界面、页面、组件、布局、配色、字体、图标、交互状态，或需要避免「AI 味」模板化设计时使用。
---

## 概览

界面存在的意义是帮用户达成目标。好的设计不是装饰，而是**把最重要的信息放到最显眼的位置，把不重要的信息收到安静处**。

设计始于意图。动手前先回答：这个页面里，用户最需要看到/做的一件事是什么？其余一切围绕它排布。

适用范围：通用 Web UI（React + Tailwind + shadcn/ui、ui-sdk.dev 或等价方案；纯 HTML/CSS 同样适用）。移动/桌面端的原则可迁移。

---

## 设计风格（Style）

**没有指定风格时，默认 LiquidGlass** —— https://liquidglass.onemorethink.dev/llms.txt

动手前先读这份文档；做整屏（编辑器、仪表盘、设置页）还必须读 https://liquidglass.onemorethink.dev/docs/layout.md，它定义了这类页面的骨架与自检项。

### 风格纯度：选定一套，贯彻到底

风格是整体，不是可拼装的零件。一旦选定（默认 LiquidGlass），整个产品的**控件、布局、字体、图标、圆角、动效**都只说这一种语言——目标观感是「就像 macOS / iOS 原生 App」，而不是「Web 页面贴了几块玻璃」。

**不混搭**：

- 同一屏、同一组、同一个流程里，不出现第二套观感：玻璃组件旁边不摆 shadcn 默认按钮、Ant Design / MUI / M3 控件、手写 CSS 按钮或原生 `<select>` / checkbox。功能层要玻璃，就整组都用 kit 对应组件；kit 没有的控件用最朴素的 HTML 元素 + 项目 token，而不是再装一个设计系统或第三方「差不多」的玻璃实现。
- 不混风格流派：LiquidGlass 不与玻璃拟态（backdrop-blur 卡片）、新拟态、Material 3 Expressive、Tahoe 之前的扁平 macOS 外观同框。

**布局按 Apple HIG 设计，不按 Web 后台模板**：

- 骨架是原生 App 的骨架：窗口顶部**通栏工具条**（标题，玻璃控件成组放在两侧或中部）、可选的**侧栏**（目的地列表，选中项为胶囊高亮）、移动端**底部悬浮岛**。内容在 chrome 之下滚动，滚到 chrome 下方时被它遮住/淡出——不是 Web 那种每块内容各占一行的顶栏，也不再在工具条下面放第二个页面 h1。
- 用 Apple 的控件语言，不用 Web 的：分段用 `GlassTabs`（segmented control）而不是下划线 tab；选项用 `GlassMenu` / picker 而不是一排 radio 卡片；设置页用**分组列表**（grouped inset list：圆角组 + 组标题），不是带边框的卡片墙；弹层是居中的玻璃 sheet / dialog，行级操作收进 `⋯` menu 或 popover。
- 苹果的尺度：工具条高 44–52px，控件高 28–36px，容器大圆角、控件全圆胶囊；正文 13–17px 为主，行高紧凑；间距 8 / 12 / 16，分组间距 24；一屏一个清晰层级（large title → 分组 → 行）。
- 图标与颜色：SF 风格图标（如 Hugeicons，统一线宽），不用 emoji、不混图标集；系统蓝为唯一强调色，红 / 橙 / 绿只做语义；不用渐变与发光。
- 交互按 HIG：hover / pressed 只做轻微透明度与缩放，动效 150–250ms ease-out，sheet 滑出、popover 带指向箭头；不做 Web 式全屏遮罩大弹窗。

**自检**：把玻璃换成普通灰按钮，布局还像一个原生 macOS / iOS App 吗？如果它仍然像 Bootstrap 后台，那是布局没按 HIG，而不是玻璃加得不够。

### 默认风格下的用度：该用满，不滥用

Liquid Glass 的边界不是审美偏好，而是它**属于哪一层**：它是悬浮在内容之上的**功能层**，只给控件与导航，不给内容。Apple HIG 的两句原话是这条线的来源——*Don't use Liquid Glass in the content layer*，*Use Liquid Glass effects sparingly… limit these effects to the most important functional elements*（https://developer.apple.com/design/human-interface-guidelines/materials#Liquid-Glass）。

| 层 | 放什么 | 用什么 |
| --- | --- | --- |
| 内容层 | 侧栏 / inspector / 内容区的底，列表行、表格、卡片、正文、页面背景 | 普通元素，自己的背景与边框 |
| 功能层 | 顶栏工具条、tabs / 底部岛、按钮、选择器、输入、菜单、弹层、toast、slider / switch / checkbox | kit 的玻璃组件；这一层有控件就用 kit 对应动词的组件，不要一排里半玻璃半普通 |
| 强调层 | 这一屏存在的那一个动作 | 至多一个 `GlassActionButton`，或一个 tinted 主按钮 |

动手前先圈预算：把这一屏功能层的控件列出来，圈出配玻璃的 1–3 组和唯一的主操作，其余默认普通。

**用满**：功能层就是玻璃的地盘，大方用。工具条用 `GlassButtonGroup` / `GlassButton`，分段用 `GlassTabs`，选择用 `GlassSelect` / `GlassMenu` / `GlassDropdownMenu`，浮层用 `GlassDialog` / `GlassPopover` / `GlassToaster`，输入用 `GlassInput` / `GlassSearch`，开关用 `Switch` / `Checkbox` / `RangeSlider`。该玻璃的那 1–3 组控件整组用 kit，比只给一半控件上玻璃更一致，也更接近 Apple。有东西可透的地方（滚动内容、图片、彩色内容之上）用 clear glass；底下是平的纯色面板时用 `material="tinted"` + `bg-*`——Apple 的 regular 变体：先保可读，再谈通透。

**收手**：

- **玻璃不进内容层**：面板 / 侧栏 / inspector 的底、列表行、表格行、卡片容器、正文底、整页背景都不加玻璃；`GlassCard` 只托少量内容，不做布局盒子。内容区里的 slider / switch / checkbox 本身是控件，不在此列。
- **玻璃不叠玻璃**：`GlassCard` 里不再放一排 `GlassButton`，玻璃面板里不再套玻璃弹层。
- **一屏只给最重要的功能元素**：顶栏一组导航 + 一个主操作 + 一两组高频控件到顶。列表每行一个玻璃按钮、每张卡片一个玻璃按钮、每个行内操作都套 `GlassButton`——都是滥用，改用普通按钮 / ghost / 文字链接 / 行内 `⋯` menu。
- **玻璃不替层级打工**：布局、字号、留白拉不开层级时，不要指望玻璃救场。想象把玻璃换成普通灰按钮，页面还立得住，才算用对。
- **动词只留给真实的状态变化**：合并、滑动、拉伸、展开只在控件状态真的变化时发生；不为「有玻璃」加 `sweepPage`、漂浮、循环动效。
- **可读性**：玻璃上的文字用成对颜色（`bg-blue-600 text-white`）；clear glass 压在明亮繁杂的图上时，在它下面垫一层约 35% 的暗色 scrim。clear glass 只弯折它下面的 DOM——背景色、渐变、图片、文字、内联 SVG（阴影、伪元素、滤镜不算），底下没东西可透它只会是一颗灰药丸。

其余固定要求：

- **安装用原文，不自己实现**：按文档用 shadcn CLI 安装并固定版本（如 `shadcn@4.24.1`），不要 `@latest`；或从源码仓库原样复制组件文件。绝不重写、移植或「简化」引擎与着色器——观感取决于那套常量。
- **只通过文档暴露的 props 与类名定制**：`className`、`bg-*`、`text-*`、`--glass-tint`，以及每行统一的 `size`。
- **前提**：React 19、Tailwind CSS v4、`@/` 别名；该 kit 不含图标，需自备图标集（文档示例用 Hugeicons，任何内联 SVG 均可）。

用户点名了其他风格（如 m3e / M3 Expressive）时，按指定风格做，不和 LiquidGlass 混搭——一次只选一种风格（见上文「风格纯度」）；项目已有 token、组件库与视觉语言时，沿用项目那一套。默认值只补「什么都没指定」的空缺。

---

## 一、三条不可妥协的底线

1. **信息密度是设计出来的，不是堆出来的**。每一屏都有主次：一个主视觉/主任务，一圈支撑信息，一组低频操作。密度均匀 = 没有重点 = 没人看。
2. **用视觉语言表达含义，不要用文字注释救场**。层级靠字号/字重/颜色/留白/分组，状态靠颜色/图标/微动效，操作靠 affordance；滥用 subtitle、hint、说明性小字是能力不足的遮羞布。
3. **一致性 > 单个像素的完美**。同类元素用同一套 token（颜色、圆角、间距、字号、阴影），再谈每个细节。

---

## 二、设计流程（先想清楚，再写代码）

1. **定义意图**：用户是谁？此刻要完成什么？页面唯一的主任务是什么？
2. **列信息**：把页面所有内容写成一列，标注「主 / 支撑 / 次要 / 可隐藏」。删掉无法归类的那部分。
3. **分工布局**：主任务占视觉中心或最大面积；支撑信息紧邻；次要信息放侧栏/底部/折叠/空状态；可隐藏的进菜单或 popover。
4. **定层级**：每个区域只允许一个「最响」的元素（最大字号、最强颜色、最多留白三选一，避免同时叠加）。
5. **定状态**：每个交互元素都要有 default / hover / focus / active / disabled / loading / error 中的相关状态。
6. **自检**：遮住颜色只看黑白灰——层级还在吗？用手机宽度看一眼——主任务还在首屏吗？

---

## 三、排版（Typography）

字号、字重、行高、留白是层级的主要工具。**同一层级用同一个字号**，不要为一个元素的「美观」发明新字号。

### 字体栈与加载

无衬线字体用 PingFang，等宽字体用 JetBrains Mono。

```css
@font-face {
  font-family: "PingFang";
  src: url("https://cdn.jsdelivr.net/gh/wpy030414/PingFang/PingFang-Regular.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}
@font-face {
  font-family: "PingFang";
  src: url("https://cdn.jsdelivr.net/gh/wpy030414/PingFang/PingFang-Bold.woff2") format("woff2");
  font-weight: 700;
  font-display: swap;
}
@font-face {
  font-family: "JetBrains Mono";
  src: url("https://resources.jetbrains.com/storage/jetbrains-mono/v2.304/webfonts/JetBrainsMono-Regular.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}
@font-face {
  font-family: "JetBrains Mono";
  src: url("https://resources.jetbrains.com/storage/jetbrains-mono/v2.304/webfonts/JetBrainsMono-Bold.woff2") format("woff2");
  font-weight: 700;
  font-display: swap;
}

:root {
  --font-sans: "PingFang";
  --font-mono: "JetBrains Mono";
}

body { font-family: var(--font-sans); }
code, pre, kbd, samp { font-family: var(--font-mono); }
```

- 每个字体变量都指向确定字体，不写 fallback 链：字体加载失败应当暴露出来，而不是被系统字体悄悄顶替成另一种观感。

- 正文、控件、标题统一用 `--font-sans`，层级靠字号与字重拉开，不靠换字体族；代码/数据用 `--font-mono`。

### 字号阶梯（建议 5–6 级足够）

| 用途 | 字号 | 字重 |
| --- | --- | --- |
| 页面标题 / 主指标 | 28–36px | 600 |
| 区块标题 | 18–20px | 600 |
| 列表项标题 / 关键值 | 15–16px | 600 |
| 正文 / 控件 | 14–15px | 400 |
| 辅助元信息（时间、计数） | 12–13px | 400 |

---

## 四、色彩（Color）

色彩定义了两件事：**层级（什么重要）** 和 **状态（现在怎样）**。先定语义，再挑色值。

- **中性色基底**：用一组灰阶（如 50/100/200/300 …/900）承载 90% 的界面。背景、卡片、边框、文字全靠灰阶拉出层次。
- **品牌色只给主操作**：一屏最多一个主按钮（solid），其余是次按钮（outline / ghost）。不要所有按钮都变色。
- **语义色固定**：成功/警告/危险/信息各一组，包含 `bg / text / border` 变体。状态颜色不用来装饰。
- **文字对比**：正文 ≥ 4.5:1，大号文字 ≥ 3:1（WCAG AA）。浅灰放在浅底上是最常见的 AI Slop。
- **深色模式**：深色模式下降低饱和度、抬高背景而非纯黑（如 `#0b0b0d`），阴影换成分隔线或亮度差。

```css
:root {
  --bg: #ffffff;            --bg-subtle: #f7f7f8;      --bg-elevated: #ffffff;
  --fg: #1d1d1f;            --fg-muted: #6e6e73;       --fg-subtle: #86868b;
  --border: #e5e5e7;        --border-strong: #d2d2d7;
  --brand: #0066cc;         --brand-hover: #0071e3;    --on-brand: #ffffff;
  --success: #1d8a3a;       --warning: #b26a00;        --danger: #d70015;  --info: #0066cc;
  --radius: 12px;           --radius-sm: 8px;
  --shadow-sm: 0 1px 2px rgba(0,0,0,.04), 0 1px 3px rgba(0,0,0,.06);
  --shadow-md: 0 4px 12px rgba(0,0,0,.06);
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0b0b0d;          --bg-subtle: #141416;      --bg-elevated: #1a1a1d;
    --fg: #f5f5f7;          --fg-muted: #a1a1a6;       --fg-subtle: #86868b;
    --border: #2a2a2e;      --border-strong: #3a3a3f;
    --brand: #2997ff;       --brand-hover: #4aa8ff;    --on-brand: #0b0b0d;
  }
}
```

色值只是起点：**项目已有设计 token 时覆盖上面的默认值，不要自造两套色彩体系**。

---

## 五、间距、栅格与密度（Spacing & Density）

- **4px 基准**：间距只用 4 的倍数（4, 8, 12, 16, 24, 32, 48, 64）。组件内边距小于组件间距；区块间距大于组件间距，靠空间关系完成分组，少用分割线。
- **对齐**：文本左对齐；表单标签与输入左对齐；指标数字右对齐；同一区域内只允许一套对齐方式。
- **内容宽度**：正文阅读宽度 60–75 字符（约 `max-width: 720px`）；数据密集型页面可放宽到 1280–1440px 并配合栅格。
- **留白是用来强调的**：最重要的元素周围留白最多。塞满屏幕等于什么都不强调。
- **响应式**：手机单列（16px 边距）、平板两列、桌面侧栏 + 主区。用容器查询或断点让布局适应，而不是缩放。

---

## 六、布局与信息架构（Layout）

布局真正决定的是：**哪些东西值得常驻，哪些该退到一次操作之后**。现代应用的外壳就那几件——侧栏、顶栏、tabbar/island、详情面板——但按任务挑选，不要凑齐。外壳负责「去哪」，面板负责「看什么」，popover 与 menu 负责「还能做什么」。

### 外壳

- **侧栏（sidebar）**：装目的地（模块/空间），不装当前页面里的动作。宽屏常驻，可折成图标轨，hover/focus 时用 tooltip 或 popover 露出子项；窄屏收进抽屉。当前项靠背景 + 字重标记，不要给每项都配彩色图标底。
- **顶栏**：装「你在哪」（标题/面包屑）+ 全局能力（搜索、命令入口、通知、账户）。别在这里重复侧栏的导航，也别留一段空白把它劈成两半。
- **Tabbar / 底部岛（island）**：装同一空间里的视图或模式，移动端则是拇指可达的目的地。选中状态用滑动的 pill/lens 指示器，不要给每个 tab 加边框；超过 5 个就该换成侧栏或 select。
- **详情面板 / inspector**：放当前选中项的属性与操作，可收起给主区让位。主区永远不能被它挤成一条缝。
- **外壳不滚，面板各自滚**：`h-dvh` + `grid-rows-[auto_minmax(0,1fr)]`，每栏 `min-h-0 overflow-auto`。面板随内容提前结束、下面留个洞，是最容易露怯的粗糙感。

### 把操作收到该在的层级

**高频一次点击可及，中低频进 popover，低频进行内 `⋯` menu，全局操作进命令面板（⌘K）。** 平铺的按钮越多，主任务越不显眼。

- 对整行/整项的操作收进 `⋯`，与某个字段的局部操作分开，不要混进同一个菜单。
- 筛选、排序、显示设置做成 popover 或 select，而不是常驻一整行表单。
- 破坏性与罕见操作沉到菜单底部，用分隔线隔开；菜单项带图标、快捷键提示和禁用态。
- popover 装载上下文信息（详情、预览、快速编辑），menu 装载动作，二者别互换。

### 常见骨架

- **工作台 / 仪表盘**：侧栏 + 顶栏 + 主区栅格，筛选条只占一行，主指标最大。
- **列表-详情**：中间列表 + 右侧详情，详情可折叠；靠间隙与背景差分栏，别三栏各套一张卡片。
- **单任务焦点**：居中窄栏 + 底部主操作，周围全部退场。
- **编辑器 / 多面板**：顶栏工具条 + 可调宽度的多栏 + 底部时间线或状态栏，每栏独立滚动。

### 边界、密度与响应

- 分组靠邻近、对齐与背景差；分割线少用，卡片不套卡片。
- 桌面可以密（工具条 + 多栏 + 悬浮岛），移动必须疏（单列 + 底部操作条），次要动作收进 menu 或 sheet。
- 首屏即任务：主任务（主按钮、主表单、主数据）首屏可见，无需滚动。
- 空状态是设计机会：说明为什么空 + 给下一步按钮，而不是一句「暂无数据」。

---

## 七、组件与交互（Controls & States）

优先使用成熟组件库，并**按 token 统一定制**：

- **shadcn/ui**（https://ui.shadcn.com/）：组件源码直接复制进项目，基于 Radix 无障碍原语，可深度定制，推荐用于需要长期维护的 Web 产品。
- **ui-sdk.dev**：按需挑选，适合快速原型或轻量页面。
- **LiquidGlass**：默认风格的玻璃控件，见上文「设计风格」；不要用普通组件仿制玻璃观感。

实现要求：

- **每个可交互元素都有状态**：hover、focus-visible（清晰的焦点环，不要 `outline: none` 了事）、active、disabled、loading（按钮内 spinner 或骨架）、error（字段级 + 区块级）。
- **反馈要即时**：点击后 100ms 内给出视觉响应；超过 1s 的操作显示 loading；超过 10s 显示进度或可取消。
- **可恢复**：危险操作二次确认并说明后果；提交后可撤销；错误提示说明「发生了什么 + 怎么修」。
- **无障碍**：语义标签、label 关联、键盘可操作、`aria-*` 状态、`prefers-reduced-motion` 尊重。
- **图标**：使用统一图标集（Lucide / SF Symbols），同一含义同一图标，尺寸与线宽一致；图标有含义时必须配可访问名称（或视觉上不言自明时 tooltip 兜底）。
- **动效克制**：150–250ms、`ease-out`，只用于状态转换与层级变化（展开、滑出、出现），不做无意义的装饰动画。

---

## 八、反 AI Slop 检查清单

写完后逐条过一遍，越靠前的问题越严重：

- [ ] 页面是否存在一个明确的「最响」元素？还是所有卡片、标题、按钮大小相同？
- [ ] 是否出现了满屏占位符式小字（subtitle / hint / 「点击此处…」）？删掉它们后，信息还能否被理解？不能就改视觉层级，而不是加回小字。
- [ ] 是否用了紫色/青色的渐变、发光、blob 背景、emoji 当图标、居中大标题 + 副标题 + 两个按钮 + 三张特性卡这种落地页模板？
- [ ] 按钮是否全是主色？每屏主操作是否只有 1 个？
- [ ] 间距是否只有一种（全部 16px 或全部 24px）？组件内/组件间/区块间是否拉开了差距？
- [ ] 所有操作是否都平铺在页面上？高频之外的是否收进了 popover / `⋯` menu / 命令面板？
- [ ] 侧栏、顶栏、tabbar 是否各司其职，还是在重复同一套导航？
- [ ] 外壳是否撑满视口（`h-dvh`）、各面板是否各自滚动，没有在底部留洞？
- [ ] 主区是否被侧栏 + 详情面板挤到只剩一条缝？
- [ ] 用了 LiquidGlass（默认或指定）时，玻璃是否只落在功能层（控件与导航），面板与内容区仍是普通元素？该玻璃的控件是否整组用满？
- [ ] 有没有玻璃叠玻璃、每行/每张卡片一个玻璃按钮、把玻璃当装饰？把玻璃换成普通灰按钮，层级还立得住吗？
- [ ] 风格是否纯一：有没有玻璃组件旁边摆着 shadcn / Ant / 手写按钮等第二套观感？整体骨架是否按 Apple HIG（通栏工具条、侧栏、分组列表、segmented control、sheet / popover），而不是 Web 后台模板？
- [ ] 圆角、阴影、边框是否在同类元素上一致？
- [ ] 颜色是否只承担层级与状态语义？有装饰性颜色吗？
- [ ] 浅底浅灰文字、无焦点环、disabled 与正常状态难分——三选一出现就修。
- [ ] 是否有加载、空、错误、无权限状态？
- [ ] 手机宽度下是否横向溢出、主操作是否被挤出首屏？
- [ ] 把所有说明性小字去掉、只看结构和颜色，页面仍然说得通吗？

---

## 九、交付前自检（Ask yourself）

1. 用户第一眼该做什么？这个动作是否是页面上最显眼的？
2. 最重要的三条信息，能否在 3 秒内找到？
3. 每个元素都有存在理由，删掉任何一个都会损失信息吗？
4. 键盘走一遍：焦点顺序合理、焦点可见、能完成主任务吗？
5. 断网/慢速/报错时会怎样？状态是否都被设计过？
6. 和产品里其他页面对照，token、组件行为、语气是否一致？
7. 用了 LiquidGlass：是否按 layout.md 过了一遍——一行一个高度、玻璃按钮间距 ≥ 8px、每屏至多一个 GlassActionButton、玻璃只给控件？再对一遍用度——功能层该用的是否整组用满，内容层是否一处玻璃都没有？
