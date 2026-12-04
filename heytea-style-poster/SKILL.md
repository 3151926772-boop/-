---
name: heytea-style-poster
description: >
  用固定的一套「纸感极简手绘」视觉语言出图——暖白纸底、60% 以上留白、水粉/蜡笔质感的稚拙插画、
  手写感中文标题 + 极小字号拉宽字距的英文标签、一个可选的墨线小人物。用户要任何主题的海报、
  配图、卡片、cover，只要提到"喜茶风格 / 喜茶风 / 我那套海报风格 / 按我的风格出图 / 极简手绘海报 /
  留白海报 / 手写标题海报 / 中式禅意海报 / 小红书封面海报"，或直接说"用上次那个风格再画一张"，
  都用这个 Skill。也用于据此风格做系列图、周边、灵感小卡、菜单、活动海报。
metadata:
  category: design
---

# 喜茶风极简手绘海报

一套**不发明新东西**的风格：它的辨识度来自"舍弃了什么"——不要彩色渐变、不要阴影、不要堆积信息、不要商业模板感。剩下的只有：一张暖白的纸、一个稚拙的手绘符号、一条墨线、一行手写的字、一片空。

**先读完 `references/visual-spec.md`** 再动手（色彩 hex、构图配方、字体气质、质感关键词都在里面）。需要现成 prompt 时读 `references/prompt-library.md`。

## 一句话内核

> 把海报当成一张有呼吸的纸，而不是一张广告。
> 空 > 满；手写 > 印刷；一个符号 > 一堆元素；一个强调色 > 一套配色。

## 出图流程

### 1. 从主题里抽一个「符号」
不要画场景群像，不要画"创意概念图"。问自己：这个主题如果只能用**一个动作或一件东西**表达，是什么？

- 主题「冬夜热可可」→ 一只双手捧着的杯子，白汽是一笔弯线
- 主题「周一开会」→ 一个人仰头灌咖啡，脖子拉长
- 主题「读书会」→ 一本摊开的书，页边有人偶的一只手指着
- 主题「记账」→ 一枚硬币立在纸面上，旁边一小截铅笔

符号越简单，留白越成立。复杂主题就往"小物件 + 小人物"方向压。

### 2. 挑底色 + 配方
从 `visual-spec.md` 的底色卡里选一个（默认 `#F7F3EA` 纸白），再从五个构图配方里选一个：

| 配方 | 长相 | 适合 |
|---|---|---|
| A 静物下沉 | 标题在上三分，主体小小的坐在下三分 | 产品、单物、新品 |
| B 禅意偏置 | 主体偏一角，漂浮，无地平线，70% 空 | 情绪、季节、节气 |
| C 手账拼贴 | 胶带、撕边、便签、编号、手写批注 | 活动、清单、周边、笔记 |
| D 色场抽象 | 一大块低饱和色块当"光"，底下极小线描人物 | 节日、联名、气质图 |
| E 速涂小景 | 主体内部可饱和（食物本色），外围仍是纸白 | 食物、水果、旅行 |

### 3. 组装 prompt
图像模型对结构化英文 prompt 最稳。用这个骨架，槽位替换即可：

```
A quiet hand-drawn poster on warm off-white paper ({paper hex}), fine paper grain,
faint fiber texture, slightly uneven scanned edge.

SUBJECT: {symbol} — painted in loose gouache and crayon, imperfect hand-painted
edges, dry-brush gaps, a little visible pencil under-drawing, flat colour with
no gradient shading and no glossy highlights.

COMPOSITION: {recipe} — subject occupies about 20–30% of the canvas, floating in
vast empty paper, no horizon line, no cast shadow, wide margins on every side.

TYPE: a hand-written Chinese headline "{中文标题 2–6 字}" in thin, slightly wobbly
brush lettering placed near the {upper-left / top-centre}, generous letter spacing;
below it one tiny all-caps English line "{ENGLISH}" with very wide tracking;
no other text.

PALETTE: paper {hex} ≈ 75%, ink #211F1C, graphite grey #8B877E,
one accent {accent hex} used on less than 10% of the image.

MOOD: calm, warm, slightly naive, everyday joy.

AVOID: photorealism, 3D render, glossy highlights, gradients, drop shadows,
neon or rainbow colours, dense layout, decorative borders, heavy frames,
stock marketing-poster look, any brand logo or trademark.
```

**中文文字的处理**：图像模型写汉字容易糊。所以——
- 标题压到 2–6 个字（「热可可」「晚风」「周一见」这类），比长句成功率高一档；
- 一旦标题糊了，改用"无文字版"：出干净画面，再用 Canva/Figma/HTML 把中文打上去，字体选手写体（如「霞鹜文楷」「站酷快乐体」「阿里妈妈东方大楷」的细字重）；
- 需要多行小字说明时，一律不要交给图像模型，后期排。

### 4. 比例
竖版海报 3:4 或 4:5；方版周边/小卡 1:1；横版 banner 16:9。留白在竖版里最出效果。

### 5. 自检（出图后逐条看，不合格就改 prompt 重出）
- [ ] 留白够不够？主体周围是否有大块安静的空？主体是否**没**贴边？
- [ ] 底色是否暖白/低饱和？有没有出现刺眼的彩色底或渐变背景？
- [ ] 只有**一个**强调色吗？饱和色是否只出现在插画内部？
- [ ] 插画有手绘颗粒和干笔毛边吗？还是看起来很"矢量为完美"/"塑料感"？
- [ ] 有阴影、高光、3D 感吗？有就是错的。
- [ ] 文字层级对了吗：中文大而松、英文小而拉宽字距，英文绝不能比中文抢。
- [ ] 有没有不小心出现 "喜茶 / HEYTEA" 字样或阿喜 logo？出现就重出（这是商标，不复制）。
- [ ] 和原参考图比：有没有连构图+文案一起照搬？要做的是同一套语言，不是同一张图。

### 6. 交付与迭代
一次给 1–2 版，并说清这版用了哪个配方、哪个底色——这样用户下一句"换个底色""再空一点"就能精准调。用户通常边看边改，把每一轮的配方和底色记进项目目录，方便出系列图时保持一致。

## 何时不用
- 用户要写实产品图、电商主图、人物写真 → 这套语言会把它做"薄"。
- 用户要信息密集的信息图、海报上有大量文案 → 请先减字，或改走版式设计。
- 商用前提醒一句：这是"风格借鉴"，别把喜茶的 logo、阿喜形象、"喜茶"字样画进去。

## 参考文件
- `references/visual-spec.md` — 从真实喜茶海报里拆出来的色彩、构图、字体、质感、装饰母题的完整规格。
- `references/prompt-library.md` — 五个配方的成品 prompt、负向词、以及主题→符号的映射示例。
