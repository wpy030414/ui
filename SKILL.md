---
name: ui
description: 设计现代、功能导向、信息密度合理的 Web UI。当任务涉及设计或实现界面、页面、组件、布局、配色、字体、图标、交互状态，或需要避免「AI 味」模板化设计时使用。
---

## 概览

界面存在的意义是帮用户达成目标。好的设计不是装饰，而是**把最重要的信息放到最显眼的位置，把不重要的信息收到安静处**。

设计始于意图。动手前先回答：这个页面里，用户最需要看到/做的一件事是什么？其余一切围绕它排布。

适用范围：通用 Web UI（React + Tailwind + shadcn/ui、ui-sdk.dev 或等价方案；纯 HTML/CSS 同样适用）。移动/桌面端的原则可迁移。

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

无衬线字体用 SF Pro SC，等宽字体用 JetBrains Mono。

```css
@font-face {
  font-family: "SF Pro SC";
  src: url("https://www.apple.com.cn/wss/fonts/SF-Pro-SC/v1/PingFangSC-Regular.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}
@font-face {
  font-family: "SF Pro SC";
  src: url("https://www.apple.com.cn/wss/fonts/SF-Pro-SC/v1/PingFangSC-Semibold.woff2") format("woff2");
  font-weight: 600;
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
  src: url("https://resources.jetbrains.com/storage/jetbrains-mono/v2.304/webfonts/JetBrainsMono-Medium.woff2") format("woff2");
  font-weight: 500;
  font-display: swap;
}
@font-face {
  font-family: "JetBrains Mono";
  src: url("https://resources.jetbrains.com/storage/jetbrains-mono/v2.304/webfonts/JetBrainsMono-Bold.woff2") format("woff2");
  font-weight: 700;
  font-display: swap;
}

:root {
  --font-sans: "SF Pro SC";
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

- **首屏即任务**：主任务（主按钮、主表单、主数据）在首屏可见，无需滚动。
- **区域划分**：顶栏（导航 + 全局操作）、侧栏（次级导航）、主区（内容）、可选的详情面板或底部操作栏。每块职责单一。
- **三种常见骨架**：
  - **工作台**：左侧导航 + 主区卡片网格 + 顶部筛选条，适合管理/仪表盘。
  - **列表-详情**：左列表右详情，适合消息、条目、工单。
  - **单任务焦点**：居中窄栏 + 底部主操作，适合表单、引导、结账。
- **分组靠邻近与层级**，不要靠给每个卡片加标题和小字说明。卡片本身是一种分组，别再在卡片里套卡片。
- **空状态是一个设计机会**：说明为什么空 + 给出下一步操作的按钮，而不是一句「暂无数据」。

---

## 七、组件与交互（Controls & States）

优先使用成熟组件库，并**按 token 统一定制**：

- **shadcn/ui**（https://ui.shadcn.com/）：组件源码直接复制进项目，基于 Radix 无障碍原语，可深度定制，推荐用于需要长期维护的 Web 产品。
- **ui-sdk.dev**：按需挑选，适合快速原型或轻量页面。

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
