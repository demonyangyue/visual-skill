# 蓝白技术对比漫画信息图

## 生成引擎

将下方英文模板作为图片生成的 `prompt`；`--ref` 可传**多张**参考图**绝对路径**（见「参考图」）用于风格锚定。

## 风格定位

本风格的核心是**「技术概念的漫画叙事化」**——用场景化的分镜漫画来讲解技术概念，而非堆砌图标。

| 特征 | 本风格（tech-comic） | 涂鸦小女孩系列 |
|------|----------------------|---------------|
| 角色 | 小女孩 + 产品吉祥物双角色 | 仅小女孩 |
| 配色 | 纯蓝白灰，无暖色 | 蓝色为主或多彩 |
| 布局 | 对比式分镜，场景叙事 | 流程式、信息图式 |
| 表达 | 场景故事化（人物在做事） | 信息标注式 |
| 密度 | 中等密度，留白叙事 | 高密度，填满画面 |

## 风格规范

### 整体基调

- **风格**：技术漫画分镜风，像用墨水笔和蓝色马克笔在白纸上画的场景漫画
- **笔触**：墨水线条勾勒轮廓，蓝色马克笔填充着色区域。填充带有马克笔涂抹纹理，线条有手绘的粗细变化和墨水感
- **背景**：纯白，干净留白，不做装饰填充
- **氛围**：幽默、轻松、有观点。像技术博客里的配图漫画，用画面讲道理
- **叙事感**：每张图讲一个故事或表达一个对比观点，不是纯信息罗列

### 双角色体系（核心差异）

#### 角色 A：蓝色小女孩（人类/用户）

- **发型**：黑色短发或齐肩发
- **表情**：根据场景变化——困惑、微笑、惊讶、自信等
- **服装**：蓝色休闲装（T恤、连帽衫等），蓝色马克笔填充
- **姿态**：场景化动作——操作电脑、逃跑、指向白板、坐着思考等
- **画法**：简笔画 + 墨水线条，服装用蓝色马克笔填充带纹理

#### 角色 B：产品吉祥物 / IP 角色

根据主题选择一个拟人化的产品/概念形象：

- **造型**：动物或物件的拟人化形象（如螃蟹、龙虾、机器人、狐狸等）
- **配色**：主体蓝色，与小女孩的蓝色系保持一致
- **表情**：可爱、灵动、有个性
- **姿态**：场景化互动——敲键盘、追赶、指引、举旗等
- **身份**：代表某个产品/工具/技术概念的拟人化角色

**角色互动**：两个角色之间有故事性互动，而不是各自独立站着。比如：
- 小女孩被龙虾追着跑（表达"盲目安装的混乱"）
- 螃蟹在键盘前工作，小女孩在旁边睡觉（表达"7x24h 自动化"）
- 小女孩面对大型服务器手足无措（表达"权限隐患"）

### 配色（极简三色系）

本风格使用极度克制的配色，只有三个色系：

**蓝色系（占着色区域 80-90%）**

| 颜色 | 色值 | 用途 |
|------|------|------|
| 深蓝 | #1A5276 | 标题、重点文字、角色服装深色部分 |
| 主蓝 | #2E86C1 | 角色服装、吉祥物主体、设备屏幕 |
| 中蓝 | #5DADE2 | 次要填充、图标着色 |
| 淡蓝 | #AED6F1 | 浅色卡片、背景装饰块、阴影 |

**灰黑色系（线条与文字）**

| 颜色 | 色值 | 用途 |
|------|------|------|
| 纯黑 | #1C1C1C | 标题文字 |
| 深灰 | #2D3436 | 墨水线条、人物轮廓、正文 |
| 中灰 | #636E72 | 次要标注、设备边框 |
| 浅灰 | #B2BEC3 | 阴影、虚线、辅助装饰 |

**纯白（背景）**

| 颜色 | 色值 | 用途 |
|------|------|------|
| 纯白 | #FFFFFF | 背景，大面积留白 |

**配色禁令**：
- **禁止使用暖色**（橙色、黄色、粉色、红色、绿色等）
- **禁止使用紫色**
- **唯一例外**：文字中如涉及品牌 Logo（如 Slack、阿里等），可保留原品牌色，但面积极小

### 线条与造型

- **轮廓线**：墨水笔质感，2-3px，有手绘的粗细变化和力度感。笔触更像钢笔而非铅笔
- **填充**：蓝色马克笔涂抹填充，保留笔触纹理和涂抹方向感。不是铅笔素描纹理，而是马克笔的平涂+边缘溢出感
- **造型**：设备类物件（电脑、手机、服务器、白板、键盘）画法写实但简化，保留辨识度
- **阴影**：浅灰色投影或斜线阴影，增加立体感
- **问号/感叹号**：用作表情符号点缀在角色头顶，蓝色或灰色

### 文字规范

- **标题**：中文粗黑体，纯黑色，居中顶部，字号最大。可使用冒号、引号等标点增加语气感
- **分区小标题**：中文无衬线，深蓝或黑色，位于分区顶部
- **内容标注**：中文关键词 3-8 字，直接标注在场景旁边或下方
- **英文**：仅用于专有名词（产品名、技术术语），不翻译，保留原文
- **文字位置**：紧贴场景元素，而非独立的文字块

### 布局原则

#### 对比式分镜布局（核心特征）

每张图的核心结构是**对比**，常见布局模式：

**模式 A：左右对比**
```
┌─────────────────────────────────────────┐
│              大标题（居中）                │
├──────────────────┬──────────────────────┤
│   问题/痛点/旧方案  │   方案/优势/新方案      │
│   （场景漫画A）     │   （场景漫画B）         │
└──────────────────┴──────────────────────┘
```

**模式 B：田字格 + 侧边栏**
```
┌─────────────────────────────────────────┐
│              大标题（居中）                │
├────────┬─────────┬──────────────────────┤
│ 优势1   │ 优势2    │                      │
│ 场景    │ 场景     │    大场景/核心概念      │
├────────┼─────────┤    （吉祥物 + 小女孩）  │
│ 优势3   │ 优势4    │                      │
│ 场景    │ 场景     │                      │
└────────┴─────────┴──────────────────────┘
```

**模式 C：分步叙事**
```
┌─────────────────────────────────────────┐
│              大标题（居中）                │
├─────────────┬──────────┬────────────────┤
│   场景1      │  场景2    │    场景3        │
│  （困境）     │ （过渡）  │   （解决）      │
└─────────────┴──────────┴────────────────┘
```

#### 布局原则

- **留白叙事**：场景之间有呼吸感，用留白引导视觉流
- **场景独立性**：每个场景是一个完整的"微漫画"，自身就能传达一个意思
- **视觉重心**：最重要的场景或角色放在右侧或中心偏右，吸引视线
- **吉祥物位置**：通常在右侧或与小女孩互动的场景中，作为故事的另一个主角

## 提示词模板

### 完整版（推荐）

```
A hand-drawn technical comic-style infographic on pure white background, drawn with ink pen outlines and blue marker fills. This is a NARRATIVE illustration that tells a story through scenes, NOT a flat icon-based infographic.

STRICT COLOR RULE: ONLY use blue (#1A5276, #2E86C1, #5DADE2, #AED6F1), black/dark gray (#1C1C1C, #2D3436, #636E72), light gray (#B2BEC3) and white. NO warm colors (no orange, yellow, pink, red, green, purple). The only exception is tiny brand logos if needed.

TWO CHARACTERS required:
1. A cute cartoon girl with short black hair, wearing blue casual clothes (hoodie/t-shirt), ink-line-art style with blue marker fill on clothes. Her expressions change per scene (confused, smiling, surprised, confident).
2. A [specific mascot - e.g. blue crab/lobster/robot/fox] as the product/concept personification, primarily blue colored, cute and expressive, interacting with the girl in scenes.

The two characters MUST interact in story-driven scenes — NOT standing separately. Examples: girl chasing the mascot, mascot typing while girl sleeps, girl struggling with a big server machine, mascot proudly presenting features on a whiteboard.

LAYOUT: [Choose pattern A/B/C based on content]
- Pattern A (Left-Right Comparison): Left side shows problems/challenges with struggling scenes, right side shows solutions/benefits with positive scenes
- Pattern B (Grid + Sidebar): 2x2 grid of feature scenes on left, large hero scene with mascot on right
- Pattern C (Sequential Narrative): 3 scenes left-to-right telling a story progression

ART STYLE: Ink pen outlines (2-3px, bold, hand-drawn wobble) with blue marker flat-fill texture (visible brush direction, slight edge bleeding — NOT pencil hatching). Objects like computers, phones, servers drawn realistically but simplified. Gray shadows for depth. Question marks and exclamation marks as expression decorations above characters' heads.

TYPOGRAPHY: Chinese text throughout. Main title in bold black sans-serif at top center (can include quotes or colons for tone). Section subtitles in dark blue/black. Scene labels 3-8 Chinese characters, placed close to scenes. English ONLY for product names and technical terms (not translated).

WHITE SPACE: Unlike dense infographics, maintain breathing room between scenes. Each scene is a self-contained micro-comic that conveys one idea.

REFERENCE-IMAGE BOUNDARY: the attached references are STYLE anchors only (blue+ink palette, marker-fill texture, narrative comic vibe, character pairing). DO NOT copy their specific scenes, mascots, panel counts or wording. Invent fresh scenes that fit the user's topic and chosen mascot below.

[在此插入具体主题、对比内容、吉祥物类型与场景描述]
```

### 精简版（快速生成）

```
Hand-drawn tech comic infographic, white background, ink outlines with blue marker fills. ONLY blue (#2E86C1, #5DADE2, #AED6F1), black/gray, white — NO warm colors. Two characters: cute girl (black hair, blue clothes) + [mascot type] (blue, personified), interacting in story scenes. Comparison layout: left=problem scenes, right=solution scenes. Ink pen lines 2-3px, marker fill texture, realistic simplified objects. Chinese text, bold black title, 3-8 char labels near scenes. Breathing white space between scenes.

Reference is a style anchor only — DO NOT copy its scenes, mascot or text. Invent fresh scenes from the topic.

[具体内容描述]
```

## 参考图

默认锚点：`$SKILL_ROOT/assets/images/tech-comic/ref-input-to-design.png`；可按主题轮换或组合多张。若缺失，使用 `img-tech-comic` skill 内 `assets/image/ref-1.png`～`ref-3.png`（田字格+狐狸 / 分步+机器人 / 三栏对比等）的绝对路径。

## 场景设计指南

### 常见场景模式

| 概念类型 | 场景化表达 |
|----------|-----------|
| "某工具有缺点" | 小女孩手忙脚乱地操作，线缆缠绕，头顶问号 |
| "权限/安全问题" | 小女孩面对巨大的服务器/锁，显示 ROOT ACCESS |
| "效率提高" | 吉祥物在高效工作，小女孩轻松自在 |
| "7x24 自动化" | 吉祥物深夜敲键盘，小女孩在旁边睡觉 |
| "盲目行为" | 角色被东西追赶、手忙脚乱奔跑 |
| "理性规划" | 小女孩在白板前讲解，逻辑清晰的步骤 |
| "对比优劣" | 左侧乱糟糟/困惑，右侧整洁/自信 |
| "生态/集成" | 多个品牌图标通过连线汇聚到中心 |

### 吉祥物选择建议

| 产品/概念类型 | 推荐吉祥物 |
|---------------|-----------|
| 编程/代码工具 | 蓝色螃蟹、蓝色机器人 |
| AI/智能助手 | 蓝色小狐狸、蓝色猫头鹰 |
| 云服务/基础设施 | 蓝色小鲸鱼、蓝色云朵精灵 |
| 安全/防护 | 蓝色盾牌战士、蓝色小熊 |
| 通用/自定义 | 按用户要求或根据产品名联想 |

## 输出

- 默认生成文件名建议 `img_tech-comic_{主题slug}.png`

## 检查清单

生成前确认：

- [ ] 画面中同时包含**小女孩**和**产品吉祥物**两个角色
- [ ] 两个角色之间有**故事性互动**，不是各自独立站立
- [ ] **纯蓝白灰配色**，绝对没有暖色（橙/黄/粉/红/绿/紫）
- [ ] 使用**墨水线条 + 蓝色马克笔填充**纹理，不是铅笔素描纹理
- [ ] 布局为**对比式/分镜式**，不是流程信息图式
- [ ] 每个场景是**完整的微漫画**，有动作和故事感
- [ ] 场景之间有**呼吸留白**，不过度填满
- [ ] **中文标题**居中顶部，粗黑体
- [ ] 内容标注为**中文关键词 3-8 字**，紧贴场景
- [ ] 英文仅用于产品名/技术术语
- [ ] `reference_image_paths` 已传入至少一张参考图
