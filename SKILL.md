---
name: visual-prompt
description: >-
  Generate high-quality image generation prompts with mandatory style selection.
  Use when the user wants to create an image prompt, design a visual, or generate
  artwork descriptions. Supports 7 preset styles with detailed prompt templates.
  Two-step workflow: pick style → build prompt.
---

# 图片 Prompt 生成器（编排器）

为大模型生成高质量的英文图片 prompt。**两步走，每步停下来等用户回复，再进下一步。**

`$SKILL_ROOT`：本文件所在目录，即 `visual-prompt/`。

## 单回合规则（最重要的一条）

**每一次助手回合，最多只能推进一步。** 把每步当作一次串行电流：上一步的"用户确认"是这一步的电源开关，电源没合上前不许跑下一步的任何动作。

| 当前所处 | 本回合**唯一允许**输出 | 本回合**禁止**的动作 |
|----------|---------------------|------------------------|
| 进 Step 1 之前 | 风格选项列表（1–7）+ 一句问句 | 读 `references/styles/*`；读 `references/shared/*`；读用户其它文档/附件用于"猜风格" |
| 拿到风格回复，进 Step 2 | 英文 prompt + `--ref` 路径 + "确认即最终输出"提示 | 写文件 |

**"用户确认"必须是用户**这一回合**新发的消息**，且能从消息正文清楚看出"选 X / 确认"。以下都**不**算确认：
- 上下文里出现"紫蓝渐变""暖色""手绘"等风格字眼。
- 用户附件里有同主题的现成图。
- 用户文档里写了"配图描述/插图建议"。
- 用户说"帮我生成一张 X 的图片 prompt"——这是**触发本编排器**，不是选定风格。
- 助手自己的内心独白（"看起来 Notion 橙红比较合适"）。

进入每个回合**前**先做这个三秒自检——**任何一条不通过，本回合就停在当前步**：

1. 我手上是否有**用户这一回合新发**的、明确的"风格 1–7 选择"？没有 → Step 1。
2. 我手上是否有**用户这一回合新发**的、对上一回合所给 prompt 的明确确认？没有 → Step 2 或 Step 1。
3. 上面两条都通过 → 输出最终 prompt。

## 不替用户做的两件事（硬门禁）

- **不替用户选风格**：哪怕用户消息或附件里已经写了"紫蓝渐变""蓝白漫画""暖色"等字眼，仍**先列 1～7 让用户回数字/名称**。这些字眼可能只是上下文描述，不等同于"我要这种风格"；猜错 = 整个 prompt 方向错误。
- **不替用户敲定 prompt**：拼好的英文 prompt **先展示给用户看、等用户确认**，再作为最终输出。

## 两步表

| 步骤 | 做什么 | 必须停下来等用户 | 详细 |
|------|--------|-----------------|------|
| 1 选风格 | 列 7 种风格 → 用户回数字/名称 | ✅ 等用户回选 | [references/steps/1-pick-style.md](references/steps/1-pick-style.md) |
| 2 拼提示词 | 加载 `references/styles/<slug>.md` → 拼整段英文 prompt → 给用户看 → 等确认 | ✅ 等用户确认 | [references/steps/2-build-prompt.md](references/steps/2-build-prompt.md) |

**推进规则**：每轮**只**展开当前步骤对应的那一份 `references/steps/*.md`；上一步未"停车确认"前不读下一步、不读风格规范、不拼词。

## 横切（按需读，不预读全）

- 配色 [references/shared/color-principles.md](references/shared/color-principles.md)
- 风格 vs 内容 [references/shared/ref-vs-content.md](references/shared/ref-vs-content.md)

## 错误处理与反模式

### 编排器反模式（最易翻车的 4 类）

- **一回合冲到底**：用户一句"帮我生成 prompt"就 Step 1→2 全跑完。**补救**：套用上面的"单回合规则"。
- **自动选风格**：从对话里的"紫蓝渐变""蓝白漫画"等字眼、附件原图、正文配色、用户文档里的"插图建议"替用户选定 id。**补救**：回到 Step 1，列 1–7 让用户回数字/名称。
- **跳过 prompt 确认**：拼完英文 prompt 直接输出为最终结果。**补救**：Step 2 必须先把 prompt 展示给用户、等明确确认。
- **把参考图当模板照着描**：会产出"第二张样例图"。**补救**：遵循 [shared/ref-vs-content.md](references/shared/ref-vs-content.md)，**风格**锁死、**内容/布局**原创。

## 添加新风格

1. **复制最相近的现成风格**作为骨架：`cp references/styles/<最相近 slug>.md references/styles/<新 slug>.md`，照章节改写配色 / 提示词模板 / 检查清单 / 参考图段落。
2. 把参考图放入 `assets/images/<新 slug>/`，并把绝对路径写进新风格文件的「参考图」段。
3. 同步追加到 [references/steps/1-pick-style.md](references/steps/1-pick-style.md) 与 [references/steps/2-build-prompt.md](references/steps/2-build-prompt.md) 的两张表。

## 根目录树（维护用）

```text
visual-prompt/
├── SKILL.md
├── references/
│   ├── models.json
│   ├── shared/
│   │   ├── color-principles.md
│   │   └── ref-vs-content.md
│   ├── steps/
│   │   ├── 1-pick-style.md
│   │   └── 2-build-prompt.md
│   └── styles/                # 各风格规范，文件名 = id 表里的 slug
│       ├── blue-doodle-girl.md
│       ├── colorful-doodle-girl.md
│       ├── tech-comic-comparison.md
│       ├── notion-orange-red.md
│       ├── gradient-diagram.md
│       ├── claude-soft-warm.md
│       └── cute-pets.md
└── assets/
    └── images/<slug>/         # 各风格的参考图
```
