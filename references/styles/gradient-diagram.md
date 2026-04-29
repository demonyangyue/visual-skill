# 紫蓝渐变流程图（柔美玻璃质感）

风格标识：`gradient-diagram`

## 生成引擎

将下方英文模板作为图片生成的 `prompt`；`--ref` 传入参考图**绝对路径**（见「参考图」）用于风格锚定。

## 风格规范

### 整体基调

- **风格**：现代矢量渐变 + **玻璃态（glassmorphism）**，柔美、通透、有留白；避免模板化「泳道 PPT」感
- **质感**：**浅色多段渐变** + **同色柔光外发光** + 内层半透明白卡；不是手绘风、也不是高饱和拼贴
- **背景**：**纯白画布 #FFFFFF**；四角可铺**极低对比**装饰 icon（齿轮、云、点阵），像水印
- **氛围**：高级、干净、舒适，适合技术文档与演示配图

### 禁止项

- **禁止**深色/粗黑描边、高对比硬边框
- **禁止**大面积实心深色矩形作主容器
- **禁止**模块与箭头各画各的、色彩不连贯
- **禁止**大面积**深紫 / 海军蓝 / 靛蓝 / 中等饱和紫蓝**；紫和蓝**只允许浅色档位**（见下节配色）
- **禁止**每张图都套同一泳道模板；布局须随主题变化（见「布局弹性」）

### 配色

> **核心约束**：紫与蓝**仅限浅色档位**（明度约 75%–88%、饱和度低-中），整图不可出现深紫深蓝大色块。需要层次时靠**多段浅色之间的渐变**与**柔光**做出来，不靠加深。

**主色——浅紫蓝渐变（占画面约 50–65%）**

| 颜色 | 色值 | 用途 |
|------|------|------|
| 浅薰衣草 | `#D6CDF2` | 渐变最浅起点、上层主阶段 |
| 浅紫 | `#C8BEEE` | 主色「紫」基准（不再深于此） |
| 浅蓝 | `#BFD4F2` | 主色「蓝」基准（不再深于此） |
| 雾蓝 | `#CDDDF1` | 渐变中段 / 衔接 |
| 浅青蓝 | `#C9E1EE` | 渐变尾段、箭头末端 |

**点缀色（可选；与浅紫蓝过渡自然）**

| 颜色 | 色值 | 用途 |
|------|------|------|
| 柔粉橙 | `#F5C8BD` → `#FDDDC8` | 闭环第三段、强调 |
| 薄荷绿（柔） | `#C7EBDD` | 收敛中心 / 完成 |
| 珊瑚（柔） | `#F2C8B8` | 评审、分支提示 |

**玻璃与中性**

| 颜色 | 色值 | 用途 |
|------|------|------|
| 玻璃白 | `rgba(255,255,255,0.55)`–`0.85` | 内层小卡 |
| 极淡分隔 | `rgba(255,255,255,0.25)` 或近白浅灰 | 必要时分层，不画粗线 |

**文字**

| 颜色 | 色值 | 用途 |
|------|------|------|
| 深灰 | `#2D3436` | 浅色块上的标题、标签 |
| 白 | `#FFFFFF` | 渐变主柱里的标题字（只用在浅紫蓝柱上，不用在「深紫蓝柱」——根本就不该有深紫蓝柱） |

**配色原则**

- **浅档位优先**：所有紫/蓝先取浅档位（明度 ≥ 75%），缺层次时**用多段浅色叠加**或**柔光投影**，不要换更深色
- 渐变须**多段过渡**，避免「一块紫一块蓝」硬切
- 箭头/弧线渐变与相邻模块色相**衔接**，整体一条气脉
- 需对比强调时用「点缀色（柔粉橙/薄荷绿/珊瑚）」，不通过加深紫蓝来强调

### 线条与造型

- **边框**：**默认无深色描边**；层次靠 **soft glow** 与浅色投影
- **主容器**：**大圆角**（20px+ 或胶囊感），内填浅色多段渐变
- **内层核心框**：见下节「核心内框（透明玻璃感）」——半透明乳白浮在浅渐变柱上，**不要**画成不透明白实心块
- **阴影**：轻、大模糊、浅灰或带一点环境色，忌厚重黑影
- **箭头（实线）**：中等粗度弧线（不宜过粗，宽度随模块尺寸自适应），填色为**与相邻模块色相连续的浅渐变**，带轻微半透明，箭头尖干净利落
- **箭头（虚线）**：与实线**完全同风格**——同浅渐变色、同粗细、同箭头尖，仅线型为均匀短虚线（dash ≈ 线宽×3、gap ≈ 线宽×2）；用于回流/反馈/可选路径
- **图标**：扁平矢量，简洁；可白底圆标放在渐变条标题旁

### 核心内框（透明玻璃感）

主渐变柱内承载步骤的小卡：

- **通透感**：半透明白填充，乳白磨砂感（不透明度感受 40%–60%），让浅渐变隐约透出来
- **边框**：**禁止**深色或高对比描边；极细近白边或仅靠柔边/内高光
- **层次**：极轻白色柔光外扩或浅白弥散投影，忌厚重黑影
- **圆角**：与主柱一致，明显圆角
- **内容**：上图标（白色扁平）+ 下短文案（深灰中文，3–8 字），水平居中、内边距留足
- **多列纵叠**：每列内可纵向叠 2–4 个玻璃内框，密度中等

提示词中可强调：`light pastel purple/blue only`, `frosted glass inner chips`, `milky semi-transparent white (40–60% feel)`, `no opaque white slabs`, `subtle white rim or glow only`, `white flat icons above dark gray Chinese labels`, `medium-weight curved gradient arrows`, `dashed arrows same gradient and stroke weight as solid arrows`.

### 布局弹性

按主题任选一种主结构（不要次次相同）：

1. **三角 / 闭环**：三个浅渐变块呈环状，弧渐变箭头连接，中央可放浅色小圆承载一句中文
2. **纵向分层 + 泳道**：2–4 条泳道，极淡背景带可选；阶段标签在左或顶
3. **左到右主线 + 分支**：主流程为若干浅渐变竖柱，柱内叠玻璃小卡；列与列之间弧渐变箭头连接

模块间距充足，箭头触达模块边缘时与模块渐变**自然过渡**。

### 装饰元素（白底上）

- 小齿轮、简笔云、圆点网格——**浅灰或淡紫，透明度低**
- 占画面约 5–12% 视觉权重；主体不满时可略增，已满则减

### 文字规范

- **语言**：标签与模块内文字以**中文**为主
- **标题**：顶部大标题深灰或深紫灰，粗体无衬线，居中
- **步骤标题**：浅渐变主柱内可用白字粗体「Step / 阶段名」
- **禁止**：大段说明挤在图外；信息尽量进模块与短标签

## 提示词模板

> 写 prompt 时，把用户的真实主题（阶段名、模块名、连接关系、对比点等）填到末尾占位，并明确告诉模型：参考图只是风格锚点，**不要**复刻其布局/分栏/文字；具体构图由用户主题决定。

### 完整版（推荐）

```
A premium, soft, modern vector process diagram on a pure white (#FFFFFF) canvas. Glassmorphism aesthetic with LIGHT PASTEL purple-blue ONLY (lavender #D6CDF2, light purple #C8BEEE, light blue #BFD4F2, mist blue #CDDDF1, light cyan-blue #C9E1EE). NEVER use mid-saturation or dark purple/blue, NO indigo, NO navy, NO deep violet — keep all purple/blue tones airy and washed-out. Layering and depth come from MULTIPLE light-pastel gradient stops and soft outer glow, NOT from darkening colors.

Use large rounded rectangles (corner radius 20px+) filled with soft multi-stop pastel gradients. Optional accent segment in soft peach/coral (#F5C8BD → #FDDDC8) or muted mint (#C7EBDD) for emphasis or a third stage. NO heavy black strokes, NO thick dark outlines, NO high-contrast borders. Use soft colored outer glow matching each panel's hue instead of outlines. Inner content uses frosted-glass semi-transparent white panels with subtle white edge or light shadow only — airy and soft, not chunky solid blocks.

BACKGROUND: keep the canvas white; add very subtle ghosted technical decorations (faint gear icons, simple cloud shapes, light dot grids) near corners/edges, ultra-low contrast, professional watermark feel.

FLOW: choose layout that fits THIS specific topic — triangular/cyclic loop, OR clean swimlanes, OR left-to-right pipeline. ARROWS: medium-weight curved gradient arrows, width scales proportionally with module size; gradient blends from upstream module's light hue to downstream module's light hue, with slight translucency, sharp clean tips. DASHED ARROWS: same gradient color, same proportional weight, same arrowhead style as solid arrows — only the line becomes evenly spaced dashes. Use dashed arrows for feedback loops, optional paths, or reverse flows. Avoid floating disconnected boxes.

INNER CORE BOXES: inside each light-gradient column, use frosted-glass "chips" — milky semi-transparent white overlays (~40–60% opacity feel) so the column gradient subtly shows through. NOT solid opaque white blocks. No dark borders — only a hairline soft white rim and/or very soft white lift shadow. Rounded corners. White flat mini-icons centered above short dark-gray Chinese labels inside each chip.

ICONS: flat vector, minimal. White glyph badges on light-pastel chips inside panels.

SHADOWS: soft, wide blur, light gray or lightly tinted — never harsh.

ALL MAIN LABELS AND MODULE TEXT IN CHINESE. No long standalone caption block at the bottom — integrate text into the diagram.

REFERENCE-IMAGE BOUNDARY: the attached reference is a STYLE anchor only (color temperature, glass texture, line weight, overall airy mood). DO NOT copy its specific composition, swimlane count, module wording, arrow paths, or example characters/text. Compose a fresh layout that fits the user's topic below; let the reference influence look-and-feel only.

[在此插入具体内容：阶段名称、模块名称、连接关系、流程步骤；可主动选择最适配该主题的布局家族（三角闭环 / 泳道 / 横向主线 / 分层栈）]
```

### 精简版（快速生成）

```
Soft premium vector diagram, pure white background, glassmorphism. LIGHT PASTEL purple-blue ONLY — lavender #D6CDF2, light purple #C8BEEE, light blue #BFD4F2, mist blue #CDDDF1, light cyan-blue #C9E1EE. NO mid-saturation or dark purple/blue, NO indigo/navy. Optional soft peach #F5C8BD or mint #C7EBDD accent.

Large rounded corners, no dark borders — soft glow only. Inner steps: milky frosted glass chips (semi-transparent white, ~40–60% feel), white icons above dark Chinese text. Ghosted gears/clouds/dot grids in corners, very faint. Medium-weight curved gradient arrows scaled to module size; dashed arrows same style/color as solid, only line type differs. Cohesive flow, not disconnected. Vary layout (cycle, swimlane, or pipeline) to fit THIS topic. Chinese labels inside modules. NOT hand-drawn, NOT heavy outlines.

Reference is a style anchor only — DO NOT copy its layout, swimlanes, modules or text. Compose fresh from the topic below.

[具体内容描述]
```

## 参考图

### 权威参考（优先）

| 文件（在 `$SKILL_ROOT/assets/images/gradient-diagram/` 或 `img-gradient-diagram/assets/image/`） | 内容 |
|------|------|
| `ref-1.jpg` | 三泳道全流程（如前后端研发）：需求与设计 / 开发与联调 / 测试与上线，前后端分块 + 玻璃内竖卡 |
| `ref-2.jpg` | 三角闭环：模型出题 → 评价 → 优化，中心「持续迭代 / 收敛优化」，弧渐变箭头 + 虚线辅线（虚线与实线同色同粗，仅线型不同） |

`--ref` / `reference_image_paths`：上述文件的**绝对路径**（一张或多张）。**仅作风格锚点**：取色温、玻璃质感、线条与气质，**不要**让模型照抄它的布局、模块数、文案与箭头路径。

## 常见图表类型

| 类型 | 中文模块示例 |
|------|-------------|
| 工作流 | 数据集 → 训练过程 → 模型 → 输出 |
| 架构图 | 输入层、隐藏层、输出层 |
| 研发流程 | 需求评审 → 技术方案 → 开发 → 测试 → 上线 |
| 流程图 | 开始 → 判断 → 处理 → 结束 |
| 对比图 | 方案 A vs 方案 B |
| 闭环迭代 | 提问 → 评估 → 优化 → 回到提问 |

## 输出

- 默认文件名建议 `gradient-diagram_{主题slug}.png`

## 检查清单

生成前确认：

- [ ] 背景为**纯白**；装饰 icon 仅极淡水印感
- [ ] **紫与蓝全部为浅档位**（明度约 75%+），无深紫/海军蓝/靛蓝/中饱和紫蓝
- [ ] **无**深色/粗黑边框；层次靠柔光、浅影、玻璃层与多段浅渐变
- [ ] 主容器为**浅色多段渐变**，避免大块实心或加深处理
- [ ] 大圆角 + 玻璃内框为**乳白半透明**（约 40%–60% 通透感），非不透明白实心块
- [ ] 内框：**无**深色描边；浅白边或柔光；上白图标、下深灰中文
- [ ] 箭头/弧线颜色与相邻模块**连贯**；实线/虚线**同浅渐变同粗细**，仅线型不同
- [ ] **布局来自当前主题**，未临摹参考图的分栏/模块数/文案/箭头路径
- [ ] 主要文字为中文，信息进图内，无大段底部说明
- [ ] 整体矢量现代感，柔美、通透、有高级感
