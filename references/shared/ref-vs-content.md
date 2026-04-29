# 参考图 vs 画面内容

`--ref` 是**风格锚点**，不是「照着这张再画一遍」的模板。模型若把参考图的具体构图/分栏/文字/角色姿态搬过来，结果就会变成「第二张样例图」——失败。

## 风格锁死（仅取这些）

- 在 Step 1 已选风格的 `references/styles/<id>.md` 里规定的**配色、线宽、笔触、块面质感、整体氛围**
- 与 [color-principles.md](color-principles.md) 一致的「浅色 / 通透 / 白底优先」总原则（除非用户明确要暗色主题）

## 画面内容必须发散（不要照搬参考图）

- **主题与叙事**：讲的是用户**当前**的事——流程、对比、模块关系；与参考图里的示例主题、业务名词、产品名、文案**完全无关**，禁止抄录
- **布局与分栏**：不临摹参考图的分区形状、列数、泳道、箭头条数与走向；可借鉴「层级清晰」的抽象原则，但**具体格子按当前任务重新编排**
- **角色与装饰**（若该风格允许）：用新的姿态、新道具，避开与参考图同一构图、同一站位
- **文字块**：图内短标签、标题、步骤编号都服务于**当前**用户内容；与参考图文字雷同即失败

## 指令模式（提示词末尾建议加一句）

写英文 prompt 时显式声明**参考图边界**，例如：

```
REFERENCE-IMAGE BOUNDARY: the attached reference is a STYLE anchor only
(color, line weight, texture, overall mood). DO NOT copy its specific layout,
swimlane count, module wording, arrow paths, characters or text. Compose a
fresh layout that fits the user's topic.
```

各 `references/styles/<id>.md` 的提示词模板已统一在末尾加入这句；如果用户主题更偏离参考图（例如参考图是泳道，但主题更适合三角闭环），**直接换布局**，不要硬套参考图结构。
