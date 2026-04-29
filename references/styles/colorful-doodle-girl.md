# 彩色涂鸦小女孩信息图

## 生成引擎

将下方英文模板作为图片生成的 `prompt`；`--ref` 传入参考图**绝对路径**（见「参考图」）用于风格锚定。

## 风格规范

### 整体基调

- **风格**：手绘涂鸦风，像用马克笔和彩铅在白纸上随手画的感觉
- **笔触**：所有元素都带有手绘纹理，不是干净的矢量扁平风。填充区域要有铅笔涂抹/马克笔笔触的痕迹，线条有轻微的不规则感
- **背景**：纯白纸张感，干净但不是数字化的"完美白"
- **氛围**：温柔、轻松、有温度，色彩丰富、活泼不单调

### 核心角色：彩色小女孩

每张图中必须包含一个可爱的卡通小女孩角色：

- **发型**：黑色短发或齐肩发，简洁造型
- **表情**：可爱、微笑、灵动
- **服装**：淡蓝色系休闲装（T恤、连衣裙等）——蓝色仅为角色主题色，不占画面主导
- **姿态**：根据主题变化（坐着看平板、站立指引、抱着物品等）
- **画法**：简笔画风格，线条流畅但带手绘的自然感，不是完美矢量
- **风格参考**：类似 Pablo Stanley / Open Peeps 的简约人物风格

### 配色

**核心理念**：蓝色是**主题色**，不是**滤镜色**。整体画面应有丰富多样的色彩，切忌整张图偏蓝、单调。

**主色（占画面 35-45%，仅用于主题相关元素）**

| 颜色 | 色值 | 用途 |
|------|------|------|
| 天蓝 | #3B8DD6 | 标题、主要箭头、小女孩服装 |
| 淡蓝 | #A8D4F0 | 部分卡片、背景装饰（不宜大面积） |

**辅助色（占画面 40-50%，必须均衡分布，营造丰富感）**

| 颜色 | 色值 | 用途 |
|------|------|------|
| 暖橙 | #F5A623 | 灯泡、星标、重点标注、警示 |
| 柔粉 | #F8B4B4 | 爱心、情感类元素、柔性提示 |
| 薄荷绿 | #7ED6A8 | 对勾、成功状态、完成标记 |
| 浅紫 | #C4B5FD | 创意类图标、思考气泡装饰 |
| 暖黄 | #FFF4A3 | 高光、星星、阳光感元素 |
| 珊瑚橙 | #FF9AA2 | 强调、边框、彩虹/渐变元素 |

**基础色（线条与文字）**

| 颜色 | 色值 | 用途 |
|------|------|------|
| 深灰 | #2D3436 | 线条、人物轮廓、正文文字 |
| 中灰 | #636E72 | 次要标注、辅助说明 |
| 浅灰 | #E8E8E8 | 虚线、分隔线 |
| 纯白 | #FFFFFF | 背景 |

**配色原则**：
- 蓝色定主题，不占主导。小女孩服装可用淡蓝，其余区域多用暖色和多彩元素。
- **每张图必须使用 3-4 种辅助色**，且分布均衡，不同模块用不同颜色区分。
- 流程图中不同阶段用不同辅助色（成功用绿、警告用橙、创意用紫、情感用粉）。
- 装饰元素（星星、气泡、小图标）应使用多种颜色，避免统一成蓝色。

**禁止**：整张图呈现蓝色滤镜感、大面积蓝色填充、辅助色不足导致单调。

### 配色禁止事项

- **禁止**：整张图或大部分区域被蓝色覆盖，形成「蓝色滤镜」效果
- **禁止**：装饰元素（星星、气泡、箭头、边框）全部或主要以蓝色呈现
- **禁止**：仅使用 1-2 种辅助色，导致画面单调
- **建议**：每次生成时在 description 中显式写出多种辅助色及其用途，确保模型理解

### 线条与造型

- **线条**：手绘感，2-3px，带轻微粗细变化和不规则抖动，不是完美均匀的矢量线
- **造型**：圆角矩形、圆形、云朵、气泡等基础形状，但边缘要有手画的松弛感，不追求几何精确
- **填充质感（关键）**：不要用纯色平涂。用铅笔涂抹/马克笔笔触/斜线阴影等手绘纹理填充
- **箭头**：手绘风箭头，主流程可用蓝色，分支或次要流程可用暖橙、薄荷绿等辅助色，增加层次
- **图标**：简笔画风格，按语义选色（齿轮灰色、灯泡暖橙、对勾薄荷绿、代码蓝色等），每个图标都带手绘笔触纹理
- **小物件**：时钟、信封、手机、日历、书本、咖啡杯等生活化物件，用来丰富画面

### 文字规范

- **语言**：中文为主，英文可作为括号内注释
- **标题**：天蓝色 #3B8DD6，粗体无衬线字体
- **正文标签**：深灰色，无衬线字体
- **内容**：仅提取核心关键词（3-7 字），不堆砌大段文字

### 布局原则

- **流向**：从左到右或从上到下的逻辑流
- **连接**：主流程用蓝色箭头，分支可用暖色箭头
- **密度**：画面要饱满充实，用图标和装饰元素填充空白区域
- **装饰元素**：在主流程之外添加小装饰（思考气泡、小星星、小云朵、圆点、波浪线等）
- **小女孩位置**：通常在右侧或中心位置，作为场景的参与者

## 提示词模板

### 完整版（推荐）

```
A hand-drawn doodle-style infographic illustration on a white paper background, drawn with markers and colored pencils. NOT flat vector art — every element should have visible pencil/marker stroke textures and slight imperfections, like someone sketched it by hand on paper.

CRITICAL — AVOID blue filter or monochromatic look: Blue is the THEME only, not dominant. Use a diverse pastel palette. Light blue (#3B8DD6, #A8D4F0) for title and girl's clothes only. Every other area MUST use varied accent colors: warm orange #F5A623, mint green #7ED6A8, soft pink #F8B4B4, light purple #C4B5FD, warm yellow #FFF4A3, coral #FF9AA2. Assign different colors to different modules (success=green, warning=orange, idea=purple, love=pink). Decorative elements (stars, hearts, bubbles) should use 3-4 different colors, NOT all blue.

The illustration should be visually rich and content-dense — fill the canvas with sketched icons, small objects (clocks, envelopes, phones, books, coffee cups, calendars), and decorative doodles so there is minimal empty space while remaining organized.

Must include a cute cartoon girl character with short black hair, wearing light blue casual clothes, in a simple line-art style similar to Pablo Stanley / Open Peeps. The girl should be [specific pose based on topic] and interact with surrounding elements (pointing at, holding, looking at). Her clothes and hair filled with colored pencil texture, not flat color.

Every filled area uses pencil-hatching or marker-stroke texture, NOT solid flat fills. Lines 2-3px with natural hand-drawn wobble. Icons sketched in doodle style: clouds=blue, gears=gray, lightning=orange, checkmarks=green, hearts=pink, lightbulbs=yellow/orange.

Chinese text labels, core keywords 3-7 characters per label. English in parentheses for technical terms.

REFERENCE-IMAGE BOUNDARY: the attached reference is a STYLE anchor only (color diversity, hand-drawn texture, line weight). DO NOT copy its specific composition, character poses, icons or wording. Compose a fresh scene that fits the user's topic below.

[在此插入具体主题与元素描述]
```

### 精简版（快速生成）

```
Hand-drawn doodle infographic with pencil/marker texture fills (NOT flat vector), white background. AVOID blue filter — blue (#3B8DD6, #A8D4F0) for theme only (title, girl's clothes). Use diverse accents: orange #F5A623, green #7ED6A8, pink #F8B4B4, purple #C4B5FD, yellow #FFF4A3. Cute cartoon girl, short black hair, light blue clothes (Pablo Stanley style). Content-dense, 3-4 accent colors distributed across modules. Hand-drawn wobbly lines, doodle arrows. Chinese keywords 3-7 chars.

Reference is a style anchor only — DO NOT copy its layout, poses or text. Compose fresh from the topic.

[具体内容描述]
```

## 参考图

优先：`$SKILL_ROOT/assets/images/colorful-doodle/ref-harness-container.png`（绝对路径）。若仓库尚未收录，可使用 `img-colorful-doodle` skill 内 `assets/image/ref.png`。

**注意**：配色必须多彩，不要被参考图带偏成蓝色滤镜。

## 输出

- 默认生成文件名建议 `img_colorful-doodle_{主题slug}.png`

## 检查清单

生成前确认：

- [ ] 画面中包含可爱的彩色小女孩角色（服装可为淡蓝）
- [ ] **蓝色为主题色，非滤镜**：蓝色仅用于标题、小女孩服装等主题元素，不占主导
- [ ] **至少使用 3-4 种辅助色**（橙/绿/粉/紫/黄/珊瑚橙），且分布均衡
- [ ] **无蓝色滤镜感**：整体画面色彩丰富多样，不同模块/区域使用不同颜色
- [ ] 手绘线条有自然抖动感
- [ ] 填充区域使用铅笔涂抹/马克笔笔触纹理
- [ ] 画面内容饱满，无大面积空白
- [ ] 装饰元素（气泡、星星、云朵等）使用多种颜色，而非统一蓝色
