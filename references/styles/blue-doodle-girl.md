# 蓝色涂鸦小女孩信息图

## 生成引擎

将下方英文模板作为图片生成的 `prompt`；`--ref` 传入参考图**绝对路径**（见「参考图」）用于风格锚定。

## 风格规范

### 整体基调

- **风格**：手绘涂鸦风，像用马克笔和彩铅在白纸上随手画的感觉
- **笔触**：所有元素都带有手绘纹理，不是干净的矢量扁平风。填充区域要有铅笔涂抹/马克笔笔触的痕迹，线条有轻微的不规则感
- **背景**：纯白纸张感，干净但不是数字化的"完美白"
- **氛围**：温柔、轻松、有温度，像朋友在白板上给你画的讲解图

### 核心角色：蓝色小女孩

每张图中必须包含一个可爱的卡通小女孩角色：

- **发型**：黑色短发或齐肩发，简洁造型
- **表情**：可爱、微笑、灵动
- **服装**：淡蓝色系休闲装（T恤、连衣裙等）
- **姿态**：根据主题变化（坐着看平板、站立指引、抱着物品等）
- **画法**：简笔画风格，线条流畅但带手绘的自然感，不是完美矢量
- **风格参考**：类似 Pablo Stanley / Open Peeps 的简约人物风格，但服装和头发的填充要有铅笔/马克笔涂抹的纹理

### 配色

主色调为淡蓝色，但画面不能只有蓝色，需要搭配暖色和中性色让视觉层次更丰富。

**主色（占画面 50-60%）**

| 颜色 | 色值 | 用途 |
|------|------|------|
| 天蓝 | #3B8DD6 | 标题、箭头、主要框线 |
| 淡蓝 | #A8D4F0 | 卡片填充、背景装饰 |

**辅助色（占画面 20-30%，用于点缀和区分模块）**

| 颜色 | 色值 | 用途 |
|------|------|------|
| 暖橙 | #F5A623 | 灯泡、星标、重点标注、警示 |
| 柔粉 | #F8B4B4 | 爱心、情感类元素、柔性提示 |
| 薄荷绿 | #7ED6A8 | 对勾、成功状态、完成标记 |
| 浅紫 | #C4B5FD | 创意类图标、思考气泡装饰 |

**基础色（线条与文字）**

| 颜色 | 色值 | 用途 |
|------|------|------|
| 深灰 | #2D3436 | 线条、人物轮廓、正文文字 |
| 中灰 | #636E72 | 次要标注、辅助说明 |
| 浅灰 | #E8E8E8 | 虚线、分隔线 |
| 纯白 | #FFFFFF | 背景 |

**配色原则**：蓝色定基调，暖色做点缀。每张图至少使用 2 种辅助色，避免画面全蓝显得单调。比如流程图中不同阶段用不同辅助色区分，图标根据语义选色（成功用绿、警告用橙、创意用紫）。

### 线条与造型

- **线条**：手绘感，2-3px，带轻微粗细变化和不规则抖动，不是完美均匀的矢量线
- **造型**：圆角矩形、圆形、云朵、气泡等基础形状，但边缘要有手画的松弛感，不追求几何精确
- **填充质感（关键）**：不要用纯色平涂。用铅笔涂抹/马克笔笔触/斜线阴影等手绘纹理填充。参考图中云朵是蓝色铅笔涂鸦填充、闪电是黄色笔触填充、齿轮是灰色素描填充——这种"画上去的"质感是核心特征
- **箭头**：蓝色手绘风箭头，线条有弧度和力度变化，不是直线段拼接
- **图标**：简笔画风格，按语义选色（齿轮灰色、灯泡暖橙、对勾薄荷绿、代码蓝色、盾牌蓝+金等），每个图标都带手绘笔触纹理
- **小物件**：时钟、信封、手机、日历、书本、咖啡杯等生活化物件，用来丰富画面，画法同样是手绘涂鸦

### 文字规范

- **语言**：中文为主，英文可作为括号内注释（如「评估 (Assess)」）
- **标题**：天蓝色 #3B8DD6，粗体无衬线字体
- **正文标签**：深灰色，无衬线字体
- **内容**：仅提取核心关键词（3-7 字），不堆砌大段文字
- **呈现**：以视觉元素为主，文字为辅

### 布局原则

- **流向**：从左到右或从上到下的逻辑流
- **连接**：使用蓝色箭头或弧线连接各概念模块
- **密度**：画面要饱满充实，用图标、装饰元素、小物件填充空白区域，避免大面积留白
- **装饰元素**：在主流程之外添加小装饰（思考气泡、小星星、小云朵、圆点、波浪线等），让画面有生活感
- **小女孩位置**：通常在右侧或中心位置，作为场景的参与者，可以和周围元素产生互动（指向、拿着、看着）

## 提示词模板

### 完整版（推荐）

```
A hand-drawn doodle-style infographic illustration on a white paper background, drawn with markers and colored pencils. NOT flat vector art — every element should have visible pencil/marker stroke textures and slight imperfections, like someone sketched it by hand on paper.

The illustration should be visually rich and content-dense — fill the canvas with sketched icons, small objects (clocks, envelopes, phones, books, coffee cups, calendars), and decorative doodles so there is minimal empty space while remaining organized.

Must include a cute cartoon girl character with short black hair, wearing light blue casual clothes, in a simple line-art style similar to Pablo Stanley / Open Peeps. The girl should be [specific pose based on topic] and interact with surrounding elements (pointing at, holding, looking at). Her clothes and hair filled with colored pencil texture, not flat color.

Primary color theme is light blue (#3B8DD6, #A8D4F0), but must include warm accent colors: warm orange/yellow #F5A623 for lightning bolts/lightbulbs/stars/highlights, soft mint green #7ED6A8 for checkmarks/success, soft pink #F8B4B4 for hearts/emphasis, light purple #C4B5FD for thought bubbles. Dark gray #2D3436 for outlines. Every filled area uses pencil-hatching or marker-stroke texture, NOT solid flat fills.

Lines 2-3px with natural hand-drawn wobble, rounded shapes with loose edges. Hand-drawn arrows with curved strokes. Icons sketched in doodle style with colored pencil fills (clouds filled with blue pencil strokes, gears with gray hatching, lightning with orange scribble fill). Decorative touches: thought bubbles, small stars, tiny clouds, dots, wavy lines.

Chinese text labels, core keywords 3-7 characters per label. English in parentheses for technical terms.

REFERENCE-IMAGE BOUNDARY: the attached reference is a STYLE anchor only (color, line weight, pencil/marker texture, overall mood). DO NOT copy its specific layout, characters' poses, icons or text. Compose a fresh scene that fits the user's topic below; let the reference influence look-and-feel only.

[在此插入具体主题与元素描述]
```

### 精简版（快速生成）

```
Hand-drawn doodle infographic with pencil/marker texture fills (NOT flat vector), white background. Light blue primary (#3B8DD6, #A8D4F0) with accents: orange #F5A623, green #7ED6A8, pink #F8B4B4, purple #C4B5FD. Cute cartoon girl, short black hair, light blue clothes (Pablo Stanley style). Content-dense, filled with sketched icons and small objects. Hand-drawn wobbly lines, pencil-hatching fills, doodle arrows. Chinese keywords 3-7 chars.

Reference is a style anchor only — DO NOT copy its layout, poses or text. Compose fresh from the topic.

[具体内容描述]
```

## 参考图

优先：`$SKILL_ROOT/assets/images/blue-doodle/ref-fullstack-pipeline.png`（绝对路径）。若仓库尚未收录，可使用同风格的 `img-blue-doodle` skill 内 `assets/image/ref.png`。

## 输出

- 默认生成文件名建议 `img_blue-doodle_{主题slug}.png`（输出目录由用户或 Step 3 指定）

## 检查清单

生成前确认：

- [ ] 画面中包含可爱的蓝色小女孩角色
- [ ] 主色调为淡蓝，同时包含至少 2 种辅助色（橙/绿/粉/紫）
- [ ] 手绘线条有自然抖动感，不是完美矢量线
- [ ] 填充区域使用铅笔涂抹/马克笔笔触纹理，不是纯色平涂
- [ ] 画面内容饱满，无大面积空白，用图标和装饰元素填充
- [ ] 文字仅核心关键词 3-7 字，无大段文字
- [ ] 中文为主，英文仅作括号注释
- [ ] 图标按语义选色，不是全部蓝色
- [ ] 有装饰元素（气泡、星星、云朵、圆点等）增加生活感
- [ ] reference_image_paths 已传入参考图
