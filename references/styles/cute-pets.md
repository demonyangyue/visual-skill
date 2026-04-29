# 萌宠手绘群像（白底信息图 + 极少手绘点缀）

风格标识：`cute-pets`

## 生成引擎

将下方英文模板作为图片生成的 `prompt`；参考图作为 `--ref` 传入绝对路径用于风格锚定。同一套「反写实 + 白底信息图」规范对所有生成入口均生效。

## 风格规范

### 反照片级写实（必须满足）

本风格是 **2D 扁圆插画 / 信息图里的 Q 版小吉祥物**，**不是**动物写真、**不是**3D 毛发渲染、**不是**「以假乱真」的宠物质感图。若成图像棚拍 / 宠物摄影 / 超清写实，**整图判失败，须重做**。

| 必须避免（写真 / 3D 感） | 必须落到的画风 |
| --- | --- |
| 单根毛、发束级毛发、强体积感 | **概括块面**：大色团 + 少量 hatching/腮红，**轮廓优先于毛孔细节** |
| 棚拍光、大光圈虚化、强反光 catchlight | **平光 + 简单 cel 阴影**；**不要**点光高光、**不要**景深虚化 |
| 整屏淡蓝白渐变 / 雾霾色 / 柔焦底当「干净背景」 | **只认 #FFFFFF 纸面白**；动物背后也是白，不为衬托上渐变棚景 |
| 银渐层、龙猫等被模型拉成「真宠写真」 | 一律按 **Q 简笔画品种符号** 处理：圆眼、简鼻、小团子身体；银渐层用银灰+白平涂分块；**禁止**啮齿/异宠的微距绒毛 |
| `4K / hyperrealistic / cinematic / studio photo / Unreal` 等走向 | 明确写 **2D kawaii / flat cute mascot / vector-like editorial pet icon**，与信息图同一套平面语言 |

**一句话判据**：缩到微信头像大小，应仍像**一张扁平可爱插画**，而非一张宠物照片。

### 整体基调

- **风格**：「干净商业信息图为主 + 极少量手绘点缀」的可爱萌宠信息图；主体（分区卡片、气泡、文件夹、图标、徽标、引线、文字）干净利落、近矢量感，像现代 SaaS / Notion 产品插画
- **手绘比例**：**全图视觉总量 100%，手绘质感 ≤ 15%**——只在动物身上和少量边缘点缀；如果整图被排线 / 水渍 / 抖线裹住即比例失衡，必须重画
- **背景（硬性）**：整幅画布 `#FFFFFF`——不是米黄/奶油底、不是浅灰纸纹、不是边缘暗角、不是淡蓝雾霾蒙层；卡片/气泡内部允许局部柔 pastel 填充，**露出来的纸面仍是白**
- **氛围**：温柔、治愈；萌度与符号化识别度优先于毛发真实度，宁可「简萌」不要「真」

### 三种用法

| 用法 | 何时选 | 默认参考图 |
| --- | --- | --- |
| **A · 纯萌宠合影** | 治愈氛围图、封面、内页配图；不带任何信息结构 | `ref-pet-infographic.png`（prompt 须强调**无分区/无流程/无信息图结构**） |
| **B · 萌宠当吉祥物的信息图** | 文件树/流程/分区类信息图，把萌宠塞进各分区做角色、点缀 | `ref-pet-infographic.png`（默认）；左目录树 + 右步骤流可换 `ref-skill-structure-workflow.png` |
| **C · 对比 / 对照型示意图** | 「✓ vs ✗」「有 X / 没 X」「Good / Bad」类比对图：双栏 + 主轴 + 引线短标签 | `image.png`（双栏 ✓/✗ + TOP/BOTTOM 轴 + 引线 + 中英对照定式） |

三种用法**共用**配色、笔触、品种白名单与「纯白底」约束。Step 3 拼 prompt 时按用法增减「无文字 / 中文短标题」「无信息结构 / 允许文件夹+流程卡」「双栏对照 + 引线注释」等约束句。

### 版式语言（B / C 用法专用）

- **标题（中英混排 + 关键词高亮）**：顶部一行英文主标题 + 中文短副标题；关键术语（如 `SKILL.md`、`references/`）用**淡黄/淡绿 pastel 色块**做底色高亮（仅作用于文字，不要扩成大底色）
- **分区（ZONE / 列）**：用 pill 形**淡蓝色徽标**写「LEFT ZONE / RIGHT ZONE」标在每个分区左上；分区之间用**利落的细虚线**做竖向分隔，不画实线方框
- **步骤容器（二选一）**：
  - **编号圆圈**：彩色细圆环（蓝/橙/紫/绿轮换），圆内放图标或品种小头像，圆外角标 ① ② ③ ④；下方一行 3-5 字中文短标题
  - **对话气泡**：圆角白气泡，内放短中文标题；多个气泡用**利落细箭头**串成横向流程
- **对照轴（仅 C 用法）**：左侧 `TOP / BOTTOM`（或「✓ / ✗」）轴标签；上栏带起伏曲线、下栏近乎直线；动物在轴上互动；动物仍**小只**（1/6–1/4 画面高度）
- **注释引线**：从短文字标签拉一条**轻微手感的细引线**（实线或带 1-2 处虚线断点）指向轴上特征点；线末端可加小箭头或小圆点；标签用深灰 `#2D3436` 无衬线，3-8 个汉字
- **状态徽标**：✓ 用薄荷绿 `#7ED6A8`；✗ 用暖灰 `#4A4A4A`；放在每行/每栏左上
- **构图节奏**：全图先**横向二分**或**上下二分**，再在每半内部摆 3-4 个核心元素 + 散落装饰；不满版铺陈、不无主次

### 角色清单

**数量与品种**

- **只数**：每张图 **2–4 只**为宜；不要堆 5–7 只把画面挤满
- **品种数**：狗 + 猫**合计不超过 2–3 个品种**；禁止「集邮」式凑齐多种
- **单只体量**：每只都是**小小一只**——单只约占画面高度 **1/6–1/4**；禁止单只大到占据半幅画布

**允许品种白名单**（其余品种禁用；尤其禁止金毛、英短蓝猫等参考图未出现品种）

| 品种 | 视觉特征 | 主色 |
| --- | --- | --- |
| 柯基 Welsh Corgi | 短腿、大三角耳、蓬松屁股 | 暖橙奶白 `#F5A623` + 白 |
| 萨摩耶 Samoyed（**幼犬**） | 雪白蓬松、卷尾、招牌微笑、小团子体量 | 纯白 + 浅灰阴影 |
| 哈士奇 Siberian Husky（**幼犬**） | 黑白双色、立耳、蓝杏眼、小团子体量 | 暖灰黑 + 白（**忌纯黑**，用 `#4A4A4A`） |
| 矮脚猫 Munchkin | 短腿、圆身、大眼睛 | 奶油色 |
| 三花猫 Calico | 白底 + 橙黑斑、粉腮 | 白 + 橙 + 暖灰黑 |
| 银渐层 Silver Chinchilla | **指猫品种**（非啮齿类「龙猫/栗鼠」）；银白块面 + 翠绿圆眼 + Q 团子体型 | 银灰 + 白 |
| 金渐层 Golden Chinchilla | 金奶色长毛、温柔脸、绿眼 | 暖金奶色 |

萨摩耶与哈士奇**必须按幼犬呈现**——小小一团圆润比例，不要画成成年大型犬占满半屏。

**禁止**：自创品种、拟人化（穿衣服戴眼镜可，但保持四足动物形态）、人类角色、清单外物种的大特写写真。

### 配色

| 类别 | 颜色 | 色值 | 用途 |
| --- | --- | --- | --- |
| 背景 | 纯白 | `#FFFFFF` | 整幅背景；不可有任何蓝/灰底色 |
| 动物主色 | 暖橙奶 | `#F5A623` | 柯基毛色 |
|  | 金奶 | `#E8C896` | 金渐层 |
| 辅助色（占 20-30%） | 雾蓝灰 | `#A8D4F0` | 蝴蝶、哈士奇蓝眼点缀 |
|  | 银灰 | `#C8CDD2` | 银渐层、哈士奇浅块 |
|  | 暖灰黑 | `#4A4A4A` | 哈士奇深块、三花黑斑（**替代纯黑**） |
|  | 柔粉 | `#F8B4B4` | 猫腮、爱心、小花 |
|  | 薄荷绿 | `#7ED6A8` | 草叶、装饰、✓ 状态 |
| 线条与文字 | 深灰 | `#2D3436` | 主体线条与可选文字 |

**配色原则**

- 整幅背景**必须**纯白：禁止全屏米/灰底、禁止全局渐变底、禁止「仿纸张」纹理铺满
- 所有「黑色」区域用暖灰 `#4A4A4A` 替代纯黑，避免画面发硬
- 同图有 2 种以上动物时，让暖色（柯基/金渐层/三花橙斑）与冷色（萨摩耶白/银渐层/哈士奇灰）穿插

### 线条与造型（85% 干净 / 15% 手绘）

**主体线条**（85% 区域：分区、气泡、圆环、文件夹、图标、徽标、引线、文字）

- 粗细：1-1.5px，深灰 `#2D3436`
- 手感：只允许极轻抖动；边缘看起来「近规整但不死板」，不要明显手抖、不要多次叠线
- 填色：柔和 pastel 平涂，可叠极轻渐变或 1-2 道淡铅笔斜线作质感暗示，**不要**全块排线/水渍纹

**动物线条**（15% 区域：仅萌宠主角）

- 粗细：2-2.5px，带轻微粗细变化
- 填充：主色柔和平涂打底，再叠**少量**彩铅 hatching 作大方向点缀（每只动物排线 ≤ 30% 面积），腮红用一点淡水彩晕染；不要根根可数的毛毛边、不要 3D 毛球感
- 造型：Q 版符号化，保持品种识别度即可；眼睛用大圆 + 简单单点反光，不要多层玻璃感高光

**装饰图标**

- 通用（A/B 通用）：爪印 🐾、星星 ✦、云朵 ☁、爱心 ♥、小花、蝴蝶、草丛
- 信息图专用（仅 B）：齿轮 ⚙、灯泡 💡、纸飞机 ✈、放大镜 🔍、对勾 ✓、铅笔 ✎、回形针、书签
- 数量：每张图挑 3-5 种，每种 1-3 个，散落分布；禁止铺满或排成阵列
- 风格：和主体一样**干净细线**——1-1.5px、深灰 `#2D3436`、闭合形状；颜色用辅助色柔和平涂或留白

### 文字规范

- A 用法默认无文字
- B / C 用法允许少量中文短标题（3-5 字、深灰 `#2D3436`、无衬线）；C 用法可中英混排引线注释

### 布局原则

- 少量小只动物点缀（2-4 只、2-3 品种）；可有前后层次但**禁止**靠放大某只形成视觉中心
- 动物之间可轻微重叠，但不密集成「满屏大头」；周围与四角保持适度白底
- 画面饱满靠**结构线 / 卡片 / 流程 / 装饰图标**，**不靠**放大动物
- 装饰元素散落在四角与主体之间空隙，**不**压在主体或文字上

## 提示词模板

> 写 prompt 时把用户的真实主题（A/B/C 用法、动物组合、信息结构、对比点等）填入末尾占位，并保留下面的英文锚点段——它们是模型识别风格的关键词，不应替换为中文。

### 完整版（推荐）

```
Modern clean cute infographic on PURE WHITE #FFFFFF (no paper texture, no full-bleed tint, no vignette, NO blue-white studio gradient backdrop). 2D flat kawaii editorial illustration ONLY — NOT photorealistic, NOT pet photography, NOT 4K hyper fur, NOT 3D render, NOT cinematic lighting/DOF.

Style mix: ~85% crisp digital pastel infographic art (Notion / Figma / SaaS product illustration vibe) + ~15% subtle hand-drawn accents on the animal mascots only. NOT a watercolor sketchbook, NOT a children's-book painting, NOT covered in colored-pencil hatching, NOT a shaky paper sketch.

Body elements (zone pills like LEFT ZONE / RIGHT ZONE, numbered ring badges ① ② ③, speech bubbles, folder & document icons, small icons, titles, dashed dividers, callout pills): clean 1–1.5px near-vector outlines in #2D3436, soft pastel flat fills with at most a faint gradient or one-or-two tiny pencil hatch hints — NEVER full-area hatching, NEVER watercolor washes, NEVER global paper grain.

Animal mascots (the only ~15% hand-drawn part): 2–3px outlines, soft pastel base + LIGHT colored-pencil hatching covering at most ~30% of each body, plus a tiny watercolor cheek blush. Each animal is tiny (1/6–1/4 frame height); no hero close-up.

ONLY 2–4 animals total, only 2–3 different breeds in one image. ALLOWED breeds ONLY: Welsh Corgi, Samoyed, Siberian Husky, Munchkin, Calico, Silver Chinchilla, Golden Chinchilla. Samoyed and Husky must always be PUPPIES — small fluffy bundles. NO Golden Retriever, NO British Shorthair Blue, NO realistic pet portraits, NO rodent macro fluff.

Light scattered icons (clean line-icon style, NOT hand-sketchy, 3–5 types × 1–3 each): paw prints, sparkles, clouds, hearts, daisies; info-graphic also allows gears, lightbulbs, paper planes, magnifying glass, checkmarks. Replace pure black with warm grey #4A4A4A. Palette: #F5A623, #E8C896, #A8D4F0, #C8CDD2, #4A4A4A, #F8B4B4, #7ED6A8.

Chinese short labels (3–8 chars) when info layout requires; English allowed only for product/tech terms.

REFERENCE-IMAGE BOUNDARY: the attached reference is a STYLE anchor only (clean white SaaS-infographic mood + tiny pastel pet mascots + light hand-drawn accents). DO NOT copy its specific zones, breeds, poses, icons or wording. Use the user's chosen usage (A pure portrait / B mascot infographic / C ✓-vs-✗ comparison) and topic below to compose a fresh layout.

[在此插入：用法（A / B / C）、从白名单中选 2–3 个品种共 2–4 只与姿态、信息结构（如分区、流程、对照轴）与中文短标签]
```

### 精简版（快速生成）

```
Pure-white #FFFFFF clean cute SaaS-style infographic, 2D flat kawaii ONLY (no pet photo, no 3D fur, no studio gradient). ~85% crisp pastel infographic body (1–1.5px outlines #2D3436, soft pastel fills, no full hatching, no watercolor) + ~15% lightly hand-drawn animal mascots (2–3px outlines, max 30% colored-pencil hatching per body, tiny cheek blush). 2–4 animals, 2–3 breeds max from: Welsh Corgi, Samoyed (puppy), Siberian Husky (puppy), Munchkin, Calico, Silver Chinchilla, Golden Chinchilla. Replace pure black with warm grey #4A4A4A. Palette: #F5A623 #E8C896 #A8D4F0 #C8CDD2 #4A4A4A #F8B4B4 #7ED6A8. Light scattered icons (3–5 types × 1–3 each).

Reference is a style anchor only — DO NOT copy its zones, breeds, poses or text. Compose fresh from the topic below.

[选用法 A / B / C；选 2–3 个品种共 2–4 只与姿态；写信息结构与中文短标签]
```

## 参考图

| 文件（在 `$SKILL_ROOT/assets/images/cute-pets/`） | 用法 | 内容 |
| --- | --- | --- |
| `ref-pet-infographic.png` | **A / B 默认** | 定稿信息图风：A 仅作色彩 + 笔触锚点，画面按 prompt 做成纯合影；B 可保留分区、流程、中文短标签 |
| `ref-skill-structure-workflow.png` | **B 推荐** | 左右分区示范：左 `tech-proposal/` 等目录树 + 入口 `SKILL.md`；右 萌宠串联工作流；中英标题 + 中文短标签混排 |
| `image.png` | **C 推荐** | 上下双栏 ✓/✗ 对照定式：上「有呼吸 ✓」配波浪曲线 + 柯基奔跑；下「没呼吸 ✗」配近直线 + 哈士奇幼犬睡卧；多条细引线把短中文标签指向特征点 |

`--ref` 单条传入：A/B 用 `ref-pet-infographic.png`；要文件夹树 + 横向步骤 + 角标规则版式时用 `ref-skill-structure-workflow.png`；C 用 `image.png`。也支持迭代轮次传入上一轮在线 URL。

**参考图边界**：参考图只取**配色、笔触、白底信息图气质**；**不要**照搬只数、品种、姿态、文字、分区与对照轴具体形状——具体构图按用户当前主题重排。

## 输出

- 默认输出 `~/Desktop/`，文件名建议 `cute-pets_{主题slug}.png`

## 检查清单

生成前确认：

- [ ] 整幅背景**纯白** `#FFFFFF`：边到角无米/灰底、无淡蓝白棚拍渐变、无全局雾霾、无 vignette；观感对标 `ref-pet-infographic.png` / `ref-skill-structure-workflow.png` / `image.png`
- [ ] **非写真 / 非 3D**：不像宠物摄影、不像单反虚化、不像超清绒毛微距、不像 3D 毛发；缩略图下应判为**扁平可爱插画**
- [ ] 动物为 **Q 版吉祥物线稿+平涂**：无毛发级被毛、无多棱镜眼神光；眼睛为简笔圆眼 + 单一小高光
- [ ] 所选动物全部来自允许清单，**不含**金毛与蓝猫等清单外
- [ ] **只数 2-4**、**品种合计 2-3**，无「集邮」
- [ ] 每只均为**画中偏小只**（1/6–1/4 画面高度），无半屏巨型动物
- [ ] 萨摩耶 / 哈士奇为**幼犬小团子**，与柯基/猫体量协调
- [ ] **手绘 / 干净比例 ≈ 15 / 85**：第一眼是「干净的可爱信息图」（≈ `ref-skill-structure-workflow.png`），不是水彩速写本
- [ ] 主体线 1-1.5px、近矢量、柔和平涂；动物排线 ≤ 30%；纯黑用 `#4A4A4A` 替代
- [ ] 装饰元素轻量点缀，未铺满或压主体；至少 3 种小图标
- [ ] 默认无文字；如有，仅中文 3-5 字短标题（C 用法可中英混排引线）
- [ ] **B 用法**：标题中英混排 + 关键词淡黄/淡绿底色高亮；分区配 `LEFT ZONE / RIGHT ZONE` 徽标 + 利落细虚线分隔；编号圆圈或对话气泡承载步骤；动物贴边角当吉祥物
- [ ] **C 用法**：上下/左右双栏 + ✓/✗ 徽标；左侧 `TOP / BOTTOM` 轴标签；上栏波浪曲线 + 下栏近直线；动物在轴上互动；至少 2-3 条细引线指向特征点
- [ ] **未临摹参考图**的具体只数、姿态、分区与文字；构图按用户当前主题重排
- [ ] `--ref` 已按用法传入对应参考图，或上一轮在线 URL
