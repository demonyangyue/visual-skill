# Notion 橙红色信息图

## 生成引擎

将下方英文模板作为图片生成的 `prompt`；`--ref` 传入参考图**绝对路径**（见「参考图」）用于风格锚定。

## 风格规范

### 整体基调

- **风格**：极简手绘涂鸦风，Pablo Stanley 式，Notion 轻松活力
- **质感**：扁平化，零纹理，纯色填充——和蓝色涂鸦系列的铅笔/马克笔质感完全不同
- **背景**：纯白，无阴影，无渐变，高对比度
- **氛围**：轻松、活泼、有 Notion 式的设计感

### 配色（严格限定四色）

| 颜色 | 色值 | 用途 |
|------|------|------|
| 珊瑚橙 | #FF6B6B | 主色、强调、大面积填充 |
| 暗红 | #C44569 | 辅色、轮廓、点缀 |
| 纯白 | #FFFFFF | 背景、留白 |
| 深灰 | #2D3436 | 线条、次要元素、文字 |

**配色原则**：仅限以上四色，禁止引入其他颜色。珊瑚橙为视觉主角，暗红做点缀和轮廓强调。

### 线条与造型

- **线条**：手绘感，2-4px 均匀粗细，简洁有力
- **造型**：几何化、干净、无多余细节。圆形、矩形、三角形为基础形状
- **填充**：纯色平涂（珊瑚橙或暗红），无渐变、无纹理、无阴影
- **图标**：极简线条图标，笔画最少化，辨识度优先

### 文字规范

- **语言**：优先中文，英文仅用于技术术语
- **字体**：无衬线
- **内容**：帕累托法则，仅提取核心关键词（3-5 字），绝不大段文字
- **呈现**：以视觉元素为主，文字为辅

### 布局原则

- **留白**：大胆留白，Notion 式呼吸感，不追求填满画面
- **对齐**：元素整齐对齐，网格感强
- **层次**：用珊瑚橙面积大小区分信息层级——主要信息大面积橙色，次要信息用线条和深灰
- **流向**：从上到下或从左到右的清晰逻辑流

## 提示词模板

### 完整版（推荐）

```
A minimalist hand-drawn doodle infographic in Pablo Stanley / Notion style. Clean, geometric, playful.

STRICT 4-COLOR PALETTE: coral orange #FF6B6B (primary fills, emphasis), dark red #C44569 (outlines, accents), pure white #FFFFFF (background), dark gray #2D3436 (lines, text). NO other colors allowed.

STYLE: Flat design, zero texture, solid color fills only. No gradients, no shadows, no pencil/marker textures. Clean hand-drawn lines 2-4px, uniform weight. Geometric shapes: circles, rectangles, triangles. Minimal icons with fewest possible strokes.

LAYOUT: Bold white space, Notion-style breathing room. Grid-aligned elements. Information hierarchy through coral orange area size. Clear top-to-bottom or left-to-right flow.

Chinese text, sans-serif. Core keywords only, 3-5 characters per label. Visual elements dominate, text is secondary.

REFERENCE-IMAGE BOUNDARY: the attached reference is a STYLE anchor only (4-color palette, geometric flatness, breathing whitespace). DO NOT copy its specific layout, scenes or wording. Compose a fresh scene that fits the user's topic below.

[在此插入具体主题与元素描述]
```

### 精简版（快速生成）

```
Pablo Stanley / Notion style minimal doodle infographic. ONLY 4 colors: coral #FF6B6B, dark red #C44569, white, dark gray #2D3436. Flat fills, zero texture, no gradients. Hand-drawn lines 2-4px, geometric shapes. Bold white space, grid-aligned. Chinese keywords 3-5 chars.

Reference is a style anchor only — DO NOT copy its layout or text. Compose fresh from the topic.

[具体内容描述]
```

## 参考图

优先：`$SKILL_ROOT/assets/images/notion-orange-red/ref-superpowers-workflow.png` 等（与 Step 2 表一致）。若缺失，使用 `img-notion-orange` skill 内 `assets/image/ref-1.png`、`ref-2.png`。

## 输出

- 默认生成文件名建议 `img_notion-orange_{主题slug}.png`

## 检查清单

生成前确认：

- [ ] 配色仅使用四色：珊瑚橙 #FF6B6B、暗红 #C44569、纯白、深灰 #2D3436
- [ ] 无其他颜色混入（特别注意不要出现蓝色、绿色、紫色）
- [ ] 手绘线条 2-4px，造型几何化
- [ ] 纯色平涂，无渐变、无纹理、无阴影
- [ ] 纯白背景，大胆留白
- [ ] 元素网格对齐，布局整洁
- [ ] 文字仅核心关键词 3-5 字，无大段文字
- [ ] 视觉图示为主，非文字堆砌
- [ ] reference_image_paths 已传入参考图
