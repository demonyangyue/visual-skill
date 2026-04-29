# Visual Prompt — 图片 Prompt 生成器

为大模型图片生成场景创建高质量英文 prompt 的 AI Skill。通过预设的 7 种视觉风格，两步交互即可产出可直接使用的图片生成提示词。

## 工作流程

```
Step 1: 选风格 → Step 2: 生成 Prompt
```

| 步骤 | 说明 | 需要用户确认 |
|------|------|:---:|
| **1 选风格** | 展示 7 种预设风格，用户选择一种 | ✅ |
| **2 拼提示词** | 根据风格规范 + 用户主题，拼出完整英文 prompt | ✅ |

## 支持的风格

| id | 风格 | 简述 |
|----|------|------|
| 1 | 蓝色涂鸦小女孩 | 淡蓝手绘涂鸦，通用信息图 |
| 2 | 彩色涂鸦小女孩 | 多彩手绘涂鸦，活泼主题 |
| 3 | 蓝白技术对比漫画 | 墨水漫画风，技术对比 |
| 4 | Notion 橙红色 | 极简手绘，概念图 |
| 5 | 紫蓝渐变流程图 | 玻璃渐变，架构/闭环 |
| 6 | 柔光暖色架构图 | 极浅粉彩扁平，多种布局（L1–L6） |
| 7 | 萌宠手绘群像 | 白底萌宠群像，治愈信息图 |

## 目录结构

```
├── SKILL.md                    # 主编排文件（Skill 入口）
├── references/
│   ├── models.json             # 可用模型定义
│   ├── shared/
│   │   ├── color-principles.md # 配色总原则
│   │   └── ref-vs-content.md   # 参考图 vs 画面内容
│   ├── steps/
│   │   ├── 1-pick-style.md     # Step 1 详细说明
│   │   └── 2-build-prompt.md   # Step 2 详细说明
│   └── styles/                 # 7 种风格的详细规范
│       ├── blue-doodle-girl.md
│       ├── colorful-doodle-girl.md
│       ├── tech-comic-comparison.md
│       ├── notion-orange-red.md
│       ├── gradient-diagram.md
│       ├── claude-soft-warm.md
│       └── cute-pets.md
├── assets/
│   └── images/                 # 各风格的参考图
└── README.md
```

## 添加新风格

1. 复制最相近的 `references/styles/<slug>.md` 作为骨架，修改配色 / 提示词模板 / 检查清单
2. 将参考图放入 `assets/images/<新 slug>/`
3. 同步更新 `references/steps/1-pick-style.md` 和 `references/steps/2-build-prompt.md` 中的映射表
