# Step 2：拼提示词并求确认

**入参**：Step 1 用户选定的风格 id（1～7）。
**这一步做两件事**：① 静默加载该风格规范、② 拼出**完整英文** prompt **给用户看**，等用户确认后作为最终输出。

## 本回合允许 / 禁止

- ✅ 允许：读 `$SKILL_ROOT/references/styles/<slug>.md`、读 `references/shared/color-principles.md` 与 `ref-vs-content.md`；输出英文 prompt + `--ref` 参考图路径 + 一句"确认即最终输出"。
- ❌ 禁止：写文件；把图插入用户文档。

即使用户在 Step 1 的回复里顺带写了"prompt 你直接拼好就行""不用再确认了"，本步**仍然要停车展示一次**：英文 prompt 是最终用于生成图片的输入，跟用户脑子里想的可能差三档；多花 3 秒确认一行英文，比发现不对再重来便宜得多。

## 2.1 加载规范（静默，不向用户朗读）

按 id 在 `$SKILL_ROOT/references/styles/<slug>.md` 打开对应风格规范：

| id | 风格 slug（`references/styles/<slug>.md`） | 默认 `--ref` 相对路径（位于 `assets/images/…`） |
|----|--------------------------------------------|-------------------------------------------------|
| 1 | `blue-doodle-girl` | `blue-doodle/ref-fullstack-pipeline.png` |
| 2 | `colorful-doodle-girl` | `colorful-doodle/ref-harness-container.png` |
| 3 | `tech-comic-comparison` | `tech-comic/ref-input-to-design.png`（可按规范说明轮换/组合多张） |
| 4 | `notion-orange-red` | `notion-orange-red/ref-superpowers-workflow.png` 等（见规范） |
| 5 | `gradient-diagram` | `gradient-diagram/ref-1.jpg`、`ref-2.jpg`（按规范表选用） |
| 6 | `claude-soft-warm` | 按 L1–L6 选规范中对应文件名（目录 `claude-soft-warm/`） |
| 7 | `cute-pets` | 按 `cute-pets` 规范的 A/B/C 用法表（纯合影类须在 prompt 中禁止照抄信息图版式） |

从风格规范中提取四样：**提示词模板、配色、线条与布局、检查清单**。多 `--ref` 时以规范说明为准。

## 2.2 拼英文 prompt

1. 以风格规范的提示词模板为骨架。
2. 把对话里的用户意图（主题、流程、对比点等）写入占位（如 `[具体内容描述]`）。
3. 遵守该规范的配色、线条、布局与检查清单。
4. 同时遵守 [shared/color-principles.md](../shared/color-principles.md) 与 [shared/ref-vs-content.md](../shared/ref-vs-content.md)：**风格一致、内容原创**——`--ref` 是风格锚点，不是让模型复刻参考图布局/文案。
5. 不追问琐碎画面细节；但**不能**以"缺细节"为借口跳过 Step 1 重新猜风格。

## 2.3 给用户看 prompt，等确认（停车线）

把拼好的整段英文 prompt + 选用的 `--ref` 参考图路径展示给用户，明确告诉用户：**确认后将作为最终 prompt 输出。**

输出格式建议：

```
**风格**: [风格名称]
**参考图**: `$SKILL_ROOT/assets/images/...`

**Prompt**:
[完整英文 prompt]

确认后将作为最终输出。如需调整请说明具体修改点。
```

- 用户**下一回合**回"确认 / OK / 继续"等明确肯定 → 输出最终 prompt。
- 用户提修改（换主题、加元素、改 ref 等）→ **保持在本步**重拼。
- 用户改主意要换风格 → 回到 [1-pick-style.md](1-pick-style.md)。
