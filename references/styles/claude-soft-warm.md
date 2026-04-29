# 柔光暖色架构图（Claude 风简约 UI）

风格标识：`claude-soft-warm`

**与 `gradient-diagram` 的差异**：本风格为**暖米白纸质底** + **低饱和粉彩模块** + **细边、扁平、无投影**，整体接近 Claude.ai 产品页的柔和高级感；**不是**紫蓝强渐变玻璃柱主视觉。

---

## 关键认知：风格 ≠ 布局

`claude-soft-warm` 是一套**视觉语言**，**不绑定具体构图**。同一套色板 / 文字层级 / 线条规范，可以承载流程图、坐标散点图、阶梯图、双轨图、同心圆、X-Y 数轴图……不要把它默认当成"流程示意图"。

**判断顺序：**

1. 先看主题适合哪种**布局**（流程？分类？分层？对照？防御？数据空间？）
2. 再叠加本风格的**底层共性**（暖米白底 / 极浅粉彩 / 无投影 / 细线 / 中文为主）
3. 不同布局有各自的 prompt 模板，**不要混用**

---

## 布局家族（Layout Family）

布局 ID **按阅读与选用顺序逐级递增**：**L1 → L2 → L3 → L4 → L5 → L6**（与下表行序一致）。

| ID | 布局 | 适合的主题 | 参考图 |
|----|------|-----------|--------|
| **L1** | 极简流程版 | 多模块系统架构、需要顶栏 + 分区，前后端联调 / 模块拆解 / 完整信息图 | `ref-fe-be-preferred.png` |
| **L2** | **二维坐标散点图谱** | 把概念按两个维度铺开（如风险×约束、复杂度×成本） | `ref-coord-scatter.jpg` |
| **L3** | **纵向优先级阶梯** | 排序 / 优先级 / 流水线判断顺序 | `ref-priority-ladder.jpg` |
| **L4** | **左右双轨并行** | 对照（生成方 vs 评估方、旧方案 vs 新方案、客户端 vs 服务端） | `ref-dual-track.jpg` |
| **L5** | **同心圆守护** | 向心防御、洋葱模型、内核 vs 外围 | `ref-concentric-rings.jpg` |
| **L6** | **X-Y 数据坐标图** | 量化空间（token × 消息条数）、阈值带、可行域 | `ref-xy-data.png` |

下文「构图细则」对每种布局给出独立的 prompt 片段。生成时挑一种布局，用其 prompt 片段替换「完整版」模板里的 `[Insert specific content...]` 部分。

---

## 风格底层共性（所有布局通用）

### 整体基调

- **风格**：现代简约 UI / 系统示意图，偏暖、低对比、有呼吸感；像高端产品站（Claude 首页气质），而非工业风线框或赛博霓虹
- **质感**：**极简扁平**——**不要任何阴影**（无 drop shadow、无弥散投影、无内阴影）；层次仅靠**细边框**、**留白**与**粉彩填充**区分；关键节点强调时仅用**双层细边**，不借投影
- **背景**：**暖米白 / 奶油纸感**（约 `#F9F7F2` 或同类极浅暖灰白），**避免**冷灰或纯 `#FFFFFF` 的刺眼感
- **氛围**：克制、温润、可信，适合技术分享与架构说明

### 禁止项（重点约束）

- **禁止**纯黑描边、高对比硬框、粗箭头、荧光色块
- **禁止**大面积深色底 + 细白字（除非用户明确要求暗色主题）
- **禁止**与紫蓝玻璃强渐变柱混淆——本风格主色为**多色粉彩分区**
- **禁止**信息密度过高；保留**显著留白**
- **禁止**任何形式的**阴影/投影**（含卡片投影、弥散阴影、内阴影、假立体）

### 配色

#### 色阶（易偏深，必读）

块色须为**极浅粉彩、低饱和**，接近「奶油纸上淡淡一层色相」，**禁止**偏深、偏艳的彩色矩形。若生成结果**更深、更实**，须在 prompt 中加重：`extra-light wash fills`, `lower saturation than typical pastel`, `match reference lightness`, `no mid-tone color blocks`。

**画布与文字**

| 颜色 | 色值 | 用途 |
|------|------|------|
| 暖米白底 | `#F9F7F2`（或极近色） | 全画布背景 |
| 炭灰/深棕字 | `#3C3633` | 主文案（避免纯黑） |
| 次要说明 | `#6B6560` 或 `#9A9490` | 副标题、说明、轴标签 |

**节点填充（须浅于常见 pastel；宁浅勿深）**

| 颜色 | 色值（偏浅示例） | 语义建议 |
|------|---------------|---------|
| 雾蓝 | `#E4EBF5～#EEF3FA` | 入口 / 客户端 / 生成方 / 低风险 |
| 海沫绿 / 鼠尾草 | `#E6F0EC～#EDF5F0` | 安全 / 静默放行 / 已验证 |
| 杏橙 / 蜜桃 | `#F3E6DD～#F8EDE6` | 中间态 / 需要审查 / 评估方 |
| 暖沙 / 浅杏 | `#EFE8E2～#F4EDE8` | 契约 / Mock / 中性区 |
| 浅珊瑚 / 暖红粉 | `#F5DDD5～#F8E5DE` | 拦截 / 硬底线 / 高风险 |
| 暖灰 / 紫灰 | `#E8E6E4～#EEECE8` | 日志 / 环境 / 元信息 |

**禁止**：中灰、赭石、橄榄绿等**偏深**填充；块与背景的明度差要**小**，整体轻、透。

**渐进语义**：当布局有"程度递进"时（风险递增、约束加强等），按 **blue → sage → peach → coral** 的顺序做色相递进，全程仍保持极浅。

### 线条与造型

- **节点**：**大圆角**矩形（圆角半径 generous，20px+ 观感），细边框 = 填充色加深少许；**完全扁平填充**，无立体
- **层次**：关键节点仅可用**双层细边**强调（hub 节点），**禁止**发光/投影/浮起错觉
- **箭头**：主流程**细实线**；次要 / 背景流**细虚线**；线色与相邻模块色相协调
- **走线**：横平竖直折线（正交肘形）或**柔和小弧线**；**禁止**粗、直、长对角线横穿留白；箭头头部**小、克制**

### 文字与标签

- **极简版**：模块与连线**默认全中文**
- **标签英文**：仅作小型大写**角色 tag** 出现（如 `ALLOW` `ASK` `ENTRY` `CORE`），**字号小、浅灰色**
- **顶栏 / 分区标题**：默认无；定稿信息图变体（L1、L6）有
- 主名**不要标题级过大**——盒内字号偏小到中小，留出呼吸感

### 防单调小手段（任选 2-3 个）

1. **色相节奏**：相邻卡片做极轻微冷暖差异，避免一糊色
2. **焦点锚点**：1-2 个 hub 节点用双层细边
3. **主线律动**：主路径用一条柔棕弧线，比正交折线略强调
4. **极淡底纹**：画布四角 ≤3% 视觉权重的圆点阵或小灰点
5. **轻分区**：浅灰小字标分区，**远小于**模块名

---

## 构图细则（每种布局对应 prompt 片段）

下文给出每种布局的 **prompt 片段**——生成时把这一段融入「完整版模板」中替换 `[Insert specific content...]` 占位符。

### L1 · 极简流程版（详细信息图）

适合：有 6-10 个模块、需要顶栏主标题 + 副标题 + 三分区标题的完整信息图（典型场景：前后端联调、系统模块拆解）。

**Prompt 片段：**

```
Use the layout and hierarchy of the reference image (warm pastel, flat, no shadows).
TOP: main title [主标题], subtitle [副标题].
THREE dashed zones with section titles: [分区A] | [分区B] | [分区C].
Each card THREE lines: (1) small uppercase English role tag, (2) bold Chinese name moderate size NOT oversized, (3) small gray Chinese description—meaningful, NO repeated nonsense phrases.
Hub double-line: [枢纽节点1], [枢纽节点2]. Thin solid/dashed connectors with labels. Keep fills extra-light pale wash on cream.
NO bottom legend.
```

参考图：`assets/images/claude-soft-warm/ref-fe-be-preferred.png`

### L2 · 二维坐标散点图谱 ⭐

适合：把多个概念按**两个维度**铺开（X = 操作风险、复杂度、成本……；Y = 约束强度、收益、置信度……）。视觉语言："决策空间地图"。

**核心元素：**

- 极淡 X / Y 轴线 + 浅灰轴标签（小英文 + 中文双语）
- 背景三条对角斜带（pale sage → peach → coral），代表三档程度
- 8-10 个散点卡片沿对角线主趋势分布
- 一条柔棕弧线作为"趋势线"从左下穿向右上
- 1-2 个 hub 节点用双层细边
- 角落极淡圆点装饰

**Prompt 片段：**

```
A 2D coordinate-style scatter map / decision-space diagram.

Very subtle hairline X / Y axes with light-gray labels:
- Bottom horizontal axis: '[X 维度英文] · [X 中文] →'
- Left vertical axis (rotated 90deg): '↑ [Y 维度英文] · [Y 中文]'
- A few tiny gray tick marks along each axis—hairline, almost whisper.

Three soft diagonal gradient bands behind the scatter (running from bottom-left to top-right), all extra-light washes on cream:
- Bottom-left band: very pale sage green wash, with a tiny gray Chinese label inside the band corner '[档位1]'
- Middle band: very pale peach wash, label '[档位2]'
- Top-right band: very pale coral wash, label '[档位3]'

About 8-10 rounded rectangle cards plotted across the plane (radius 18+, hairline border, FLAT no shadow), each card has TWO lines: small uppercase English role tag in light gray + bold Chinese name in charcoal #3C3633.

Two of the cards use double hairline border as focal hubs.

ONE soft warm-brown thin curved arc tracing from bottom-left to top-right across the diagram (skirt around nodes), with a small arrowhead at the top-right end. NO web of arrows, NO other connectors.

Tiny pale dot ornaments at canvas corners. NO main title banner, NO legend.

[列出 8-10 个散点节点的 (位置, 英文 tag, 中文名)]
```

参考图：`assets/images/claude-soft-warm/ref-coord-scatter.jpg`

### L3 · 纵向优先级阶梯 ⭐

适合：表达**严格顺序**（流水线判断、优先级、规则匹配先后）。

**核心元素：**

- 6-8 张横向拉长的圆角卡片，从上到下垂直堆叠，**轻微水平错位**（阶梯感）
- 左侧轴：浅灰 `↑ PRIORITY · 优先级递减`
- 每张卡片三栏：左端英文小步骤 tag（如 `1A` `1F` `2B`）+ 中间中文主名 + 右端浅灰说明
- 颜色按位置色相递减：顶部 coral（强约束）→ 中部 peach → 底部 sage / blue
- 右侧细的下行箭头 + 浅灰小字（如"先扫到 先生效"）
- 可在底部加一行"次级元素"小药丸串（注意命名！见下文避雷）

**Prompt 片段：**

```
A vertical priority ladder. 6-8 horizontally-stretched rounded rectangle cards stacked vertically from TOP (highest priority) to BOTTOM (lowest), each with generous border radius (20+), thin border, FLAT no shadow. Cards slightly offset horizontally (subtle staircase rhythm).

Left side of the diagram: a tiny light gray Chinese axis label '↑ PRIORITY · 优先级递减'.

Each card has THREE elements:
- Far LEFT inside card: small uppercase English step code in light gray (e.g. '1A', '1F', '2B')
- CENTER: bold Chinese name, charcoal #3C3633, NOT oversized
- Far RIGHT inside card: small light gray Chinese description (one short phrase)

Color rhythm from top to bottom: pale coral → pale peach → pale sage → pale blue (strongest constraint at top, most permissive at bottom). Two middle cards use double hairline border as focal hubs.

Right side of the diagram: a single thin warm-brown vertical arrow with small head pointing DOWN, accompanied by tiny gray Chinese '先扫到 先生效' (or your equivalent). Hairline only.

Optional bottom row: a single faint horizontal connecting line with 5-7 tiny pale gray pills carrying short Chinese labels (NOT a separate diagram, just an ancillary strip).

Tiny pale dot ornaments at canvas corners. NO main title banner, NO legend.

[列出每个台阶 (步骤代码, 中文名, 说明)]
```

参考图：`assets/images/claude-soft-warm/ref-priority-ladder.jpg`

### L4 · 左右双轨并行 ⭐

适合：**对照关系**——生成方 vs 评估方、客户端 vs 服务端、旧方案 vs 新方案、看 vs 不看。

**核心元素：**

- 画布纵向二分，两个**虚线圆角容器**为左右轨
- 左轨用冷色（雾蓝），右轨用暖色（蜜桃）；色相对比即语义对比
- 每轨内 3-4 张垂直堆叠的卡片
- 中间一条柔棕细弧线 + 小箭头表示"传递"
- 顶部可选一条对照横条（左右各半，列举"看 vs 不看"或"做 vs 不做"等对照清单）
- 一侧顶部 hub 节点用双层细边

**Prompt 片段：**

```
TWO parallel vertical tracks. Divide canvas vertically into two tall rounded zones (very pale dashed-line containers, hairline), each with a tiny zone label at the top in light gray small Chinese: '[左轨标题]' / '[右轨标题]'.

LEFT track — 3-4 stacked rounded rectangle cards, very pale BLUE wash fills:
[列出每张卡片 (英文 tag, 中文主名, 可选浅灰说明)]

RIGHT track — 3-4 stacked rounded rectangle cards, very pale PEACH wash fills, with one card using double hairline border as the focal hub:
[列出每张卡片]

CONNECTING ARROW: one thin warm-brown horizontal arrow with small head from one card on the LEFT track to one card on the RIGHT track, labeled with tiny gray Chinese '[传递动作]'. Hairline only, gentle slight curve.

Optional TOP comparison strip: a thin band above the two tracks split into two halves with light gray Chinese:
- Left half: '[做什么/看什么]：…'
- Right half: '[不做什么/不看什么]：…'

Tiny pale dot ornaments at canvas corners. NO main title banner, NO legend.
```

参考图：`assets/images/claude-soft-warm/ref-dual-track.jpg`

### L5 · 同心圆守护 ⭐

适合：**向心防御 / 洋葱模型 / 内核 vs 外围**——表达"越往中心越严格"或"越往外越通用"的层级关系。

**核心元素：**

- 4-5 层同心圆，每层是**极浅环带**（不是实心圆盘）
- 颜色由外向内：blue → sage → peach → coral 渐进
- 每层环带顶部弧线上有浅灰小字 + 英文 tag（如 `AUTO-ALLOW · 静默放行`）
- 沿环带散布几个小药丸（pill），列举该层典型操作
- 最内圈是实心 disk，双层细边，center 写"核心"或"硬底线"
- 圈外可选：左上角小卡片 + 向心箭头表示"外部尝试进入"
- 角落小字脚注引用源码注释

**Prompt 片段：**

```
A concentric ring defense diagram (onion / shield model). 4 concentric rings centered on the canvas, each is a thin hairline boundary with extra-light pastel band fill between boundaries (NOT solid disks).

From OUTERMOST to INNERMOST:
- Ring 1 (outer): very pale BLUE band, top-arc label '[最外层英文] · [中文]', with 2-3 tiny pill labels along the band.
- Ring 2: very pale SAGE band, label '[第二层]', with 2 pills.
- Ring 3: very pale PEACH band, label '[第三层]', with 2 pills.
- Ring 4 (innermost): very pale CORAL filled disk with double hairline border. Center text: small uppercase English label + bold Chinese '[硬核心名]'. Below center: a tiny mini-grid of 3-4 pale rounded pills with short Chinese labels.

Optional TOP-LEFT corner: a very small floating card with a tiny down-pointing arrow into the rings, labeled in small light gray Chinese '[外部进入尝试，如 bypassPermissions 模式开启]'.

Optional BOTTOM-RIGHT corner: a tiny gray annotation note ('[源码注释引用或脚注]').

Tiny pale dot ornaments at canvas corners. NO main title banner, NO legend.
```

参考图：`assets/images/claude-soft-warm/ref-concentric-rings.jpg`

### L6 · X-Y 数据坐标图 ⭐

适合：**量化空间表达**——X 轴和 Y 轴是**真实数值**（token 数、时间、QPS、内存…），中间画**矩形可行域 / 阈值带 / 散点轨迹**。这是最"学术高级感"的一种布局。

**核心元素：**

- 顶部允许有大标题 + 副标题（其它布局多为无标题，但 L6 通常需要标题点明数据维度）
- 标准 X 轴 + Y 轴（实线，但仍细且浅）
- X 轴有 2-3 个数值刻度（如 `10,000` `25,000` `40,000`）
- Y 轴有 2-3 个数值刻度（如 `5` `10` `15`）
- 中间是**一个浅色矩形可行域**（如 pale sage 填充），标"安全保留区"或类似
- 矩形内或附近 1-2 个圆点 + 浅棕短弧线 + 浅灰小字注解（"扩展方向"、"最小约束"等）
- 边界上有虚线（"最大上限"、"最少下限"等）+ 右侧浅灰中文标签
- 右下角小字标源文件路径（如 `sessionMemoryCompact.ts`），呼应学术引用风

**Prompt 片段：**

```
A clean X-Y data coordinate chart in warm soft UI style. Cream background, flat, no shadows.

TOP: large but calm title '[主标题]', smaller gray subtitle '[副标题]'.

AXES: solid hairline X and Y axes with small arrowheads at the positive ends. Light gray axis labels:
- X axis (bottom): '[X 维度名]' (e.g. 'Token 数量')
- Y axis (left, rotated): '[Y 维度名]' (e.g. '消息条数')

X axis ticks (2-3 values evenly spaced): [数值1], [数值2], [数值3] (e.g. 10,000 / 25,000 / 40,000).
Y axis ticks (2-3 values): [数值1], [数值2], [数值3] (e.g. 5 / 10 / 15).

CENTER: a single pale sage / pale peach rounded rectangle filling a sub-region of the plane, representing the feasible zone. Inside it, a small gray Chinese label '[区域名，如：安全保留区]'.

EDGES of the feasible zone: dashed hairline guide lines extending from the rectangle corners to the axes; on the right side near the dashed line, light gray Chinese annotations like '[上限名]' / '[下限名]'.

OPTIONAL annotations: 1-2 small dots on the rectangle's corners with a soft warm-brown short curve and light gray Chinese annotation (e.g. '扩展方向：从最后已总结消息往前').

BOTTOM-RIGHT corner: tiny gray monospace-looking label '[源文件名.ts]' or similar academic citation tag.

NO scatter clutter. NO grid in the background—the chart should feel like a high-end academic infographic. NO bottom legend.
```

参考图：`assets/images/claude-soft-warm/ref-xy-data.png`

---

## Prompt 关键词避雷（重要 ⚠️）

模型会**直接把 prompt 里的某些大写"结构提示词"画进图里当文字**，让成图露出像"开发说明"一样的术语。务必避免以下用法：

| ❌ 易被画进图里的词 | ✅ 替代写法 |
|------|-------|
| `TOP STRIP`, `BOTTOM ROW`, `SECONDARY ROW` | 直接描述成"a thin band above..."，不要给区域命名 |
| `CORE` 单独作为内圈 ring 的 label | 用具体业务名（"硬底线"、"内核"），或不写 |
| `HUB` | 用"focal node" / "double hairline node"，避免大写 HUB |
| `ZONE A` / `SECTION 1` | 给具体业务名（"前端与入口"），不要用占位标识 |
| `LAYER 1`, `STAGE 2` | 同上，给业务名 |
| Prompt 里的 `Cards from TOP to BOTTOM:` 这种**大写结构动词** | 改用小写描述句 `The cards, listed from top to bottom, are:` |

**写 prompt 时的纪律：**

1. **凡是想出现在画面里的字**，必须明确写在 `'引号'` 里（连同英文 tag、中文名、轴标签都加引号）
2. **凡是不想出现在画面里的结构指令**，用小写、句式化描述，不要做成`大写 + 冒号`的标题块
3. 区块名必须是**真业务名**（"主 Agent · 生成方"），不要 `LEFT TRACK ZONE` 这类工程化命名

---

## 提示词总模板

把上面任一布局的「Prompt 片段」嵌入下方模板的 `[Insert layout-specific prompt fragment]` 位置即可。

```
A premium minimalist infographic in warm soft UI style (Claude-like, calm, trustworthy, elegant). Low-to-medium contrast, generous whitespace, organic and refined—NOT industrial wireframe, NOT cyberpunk.

BACKGROUND: warm cream paper canvas, approximately #F9F7F2 (cream / warm eggshell). Even flat lighting, no vignette, no shadows on canvas.

NODES: rounded rectangles with generous border radius (20+). Thin borders only slightly darker than each fill. Extra-light desaturated fills—pale wash on cream, NOT mid-tone pastels. Slight hue rhythm between adjacent cards (cool vs warm undertone) while staying airy.

FLAT — NO SHADOWS: NO drop / diffuse / inner shadows, NO glow for depth. Visual hierarchy via double hairline on focal nodes only; other nodes single hairline—still flat.

CONNECTORS: thin strokes, small arrowheads. Mix orthogonal elbows with one gentle curved main-flow line for rhythm (not all lines identical). NO chunky diagonal arrows, NO thick black strokes.

TEXT: bold Chinese names in charcoal #3C3633, NOT headline-sized. English appears only as tiny uppercase role tags in light gray (#9A9490). On-connector labels in Chinese unless user asks otherwise.

NO heavy black outlines, NO neon, NOT purple-blue glass pillars. Calm, refined, premium.

REFERENCE-IMAGE BOUNDARY: the attached reference is a STYLE anchor only (cream canvas, extra-light pastel fills, flat hairlines, calm Claude-like mood). DO NOT copy its specific modules, axis values, ring counts, track contents or wording. Pick ONE layout L1–L6 that fits the user's topic and compose the contents fresh from the topic below.

[Insert layout-specific prompt fragment from L1–L6 here]
```

---

## 参考图

| 文件 | 布局 | 备注 |
|------|------|------|
| `assets/images/claude-soft-warm/ref-fe-be-preferred.png` | L1 | 极简流程版（含顶栏 + 三分区）的版式与浅度参照 |
| `assets/images/claude-soft-warm/ref-coord-scatter.jpg` | L2 | 二维坐标散点图谱 + 三色斜带 + 趋势线 |
| `assets/images/claude-soft-warm/ref-priority-ladder.jpg` | L3 | 纵向优先级阶梯 + 色相递减 |
| `assets/images/claude-soft-warm/ref-dual-track.jpg` | L4 | 左右双轨 + 顶部对照横条 |
| `assets/images/claude-soft-warm/ref-concentric-rings.jpg` | L5 | 同心圆守护 + 内核硬底线 |
| `assets/images/claude-soft-warm/ref-xy-data.png` | L6 | 标准 X-Y 数轴 + 矩形可行域 + 学术注解 |

生成时**优先使用对应布局的参考图**作为 `--ref`，可最强锁定该布局的版面与浅色阶。

---

## 输出

- 默认文件名建议 `claude-soft-warm-{布局ID}-{主题slug}.png`
- 画幅与 `SKILL.md` Step 4 一致：**16:9** 推荐 `--width 1920 --height 1080`

---

## 检查清单

**通用（所有布局共享）**

- [ ] 背景为**暖米白 / 奶油纸感**；节点**极浅粉彩**（宁浅勿深），**无**粗黑框
- [ ] **无任何阴影 / 投影**；连线**细**，正交肘形或柔弧
- [ ] **无**右下角线型图例（除非用户要求）
- [ ] 主名字号**不要标题级**；英文仅作小型大写 role tag
- [ ] **未泄露 prompt 结构词**（无 `TOP STRIP` `SECONDARY ROW` `CORE` `HUB` `ZONE A` 等画进图里）
- [ ] 已传入对应布局的参考图作 `--ref`

**L1 极简流程版（详细信息图）**

- [ ] 顶栏 + 三分区标题齐全
- [ ] 盒内三行：英文顶条 + 中文主名（勿过大）+ 底行说明（**无**无意义重复词）

**L2 二维坐标散点图谱**

- [ ] X / Y 轴标签**只出现一次**（避免模型重复画 axis label）
- [ ] 三色对角斜带：sage → peach → coral，每条带的小字 label 也只出现一次
- [ ] 散点 8-10 个，沿对角线分布；2 个 hub 双层细边
- [ ] 一条柔棕弧线趋势线，单条，避免多条交错

**L3 纵向优先级阶梯**

- [ ] 6-8 张卡片自上而下色相递减（coral → peach → sage → blue）
- [ ] 卡片轻微水平错位呈阶梯感
- [ ] 每张卡片三栏：步骤代码 + 中文主名 + 说明
- [ ] 右侧只一个细下行箭头 + 一个简短中文标语

**L4 左右双轨并行**

- [ ] 左冷右暖；两个虚线圆角容器；各 3-4 张卡片
- [ ] 中间**只一根**传递箭头，避免成网
- [ ] 顶部对照横条（如有）的两半内容互为反义

**L5 同心圆守护**

- [ ] 4 层环带，颜色由外向内 blue → sage → peach → coral
- [ ] 最内圈双层细边；中心字"硬底线 / 内核"等业务名（**避免**只写 `CORE`）
- [ ] 沿环带的小药丸不要太多（每环 ≤3）

**L6 X-Y 数据坐标图**

- [ ] 顶部有大标题 + 副标题（L6 是少数允许标题的布局）
- [ ] X / Y 轴有数值刻度（2-3 个），单位与业务对应
- [ ] 中间有**一个**矩形可行域 / 散点轨迹，**不**画散乱多个
- [ ] 右下角小字源文件名 / 学术引用作脚注（可选但加分）
