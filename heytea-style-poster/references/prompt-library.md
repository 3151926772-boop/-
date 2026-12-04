# Prompt 库

每个配方一条成品 prompt。槽位用 `{}` 标出，替换即可；不需要的句子可删，但**不要删 AVOID 段**。

通用尾巴（所有配方共用，附在最后）：

```
AVOID: photorealism, 3D render, glossy highlights, reflections, gradients,
drop shadows, neon or rainbow colours, dense layout, decorative borders,
rounded card UI, stock marketing-poster look, zoomed-in crop, brand logos,
"HEYTEA" wordmark, any trademark.
```

---

## A · 静物下沉（产品 / 单物）

```
A quiet hand-drawn poster on warm off-white paper #F7F3EA, fine paper grain and
faint fiber texture, slightly uneven scanned paper edge.

SUBJECT: a single {主体，如 glass of iced tea with one lemon slice} painted in
loose gouache and crayon — imperfect hand-painted edges, dry-brush gaps, a little
visible pencil under-drawing, flat colour, no gradient shading, no highlights.

COMPOSITION: vertical poster. Title block in the upper third, a long band of empty
paper in the middle, the subject sitting small in the lower third on the centre
axis, about 25% of the canvas, floating with no horizon line and no cast shadow,
wide margins all around.

TYPE: hand-written Chinese headline "{2–6 字}" in thin slightly wobbly brush
lettering, top-left, generous letter spacing; one tiny all-caps English line
"{ENGLISH}" with very wide tracking right below it.

PALETTE: paper #F7F3EA ≈ 75%, ink #211F1C, graphite grey #8B877E,
one accent {#D8562F / #E5A45C / #6F7F53 / #23485F} under 10%.

MOOD: calm, warm, everyday joy.
```

## B · 禅意偏置（情绪 / 季节）

```
A nearly empty poster: warm off-white paper #F7F3EA with visible grain, cool grey-white
#F2F1EC quarter-tone breathing across one corner.

SUBJECT: {一个极小的事物，如 a sparrow on a bare twig / a folded paper boat}, drawn
in one continuous slightly trembling ink line with a few flat gouache patches, about
15% of the canvas, placed in the {lower-right / upper-left} corner, tilted a few
degrees, floating in paper.

COMPOSITION: 70–80% of the canvas left empty. No horizon, no ground shadow, no scene.
One faint hairline rule and a small solid red stamp square (#D8562F, less than 2%) in
the opposite corner as the only ornaments.

TYPE: a hand-written Chinese line "{4–6 字，如 冬天很短}" in thin wobbly brush lettering
near the {top-left}, wide letter spacing; a tiny tracked-out all-caps English line
"{WINTER IS SHORT}" underneath.

PALETTE: paper, ink #211F1C, grey #8B877E, one accent #D8562F.
MOOD: quiet, a little lonely, warm.
```

## C · 手账拼贴（活动 / 清单 / 周边）

```
A hand-made zine-style poster on cream paper #FCF5E5 with grain and a subtle
photocopy speckle.

LAYOUT: a paper collage — {主体插画 in crayon, e.g. a hand-drawn calendar with three
circled days} taped onto the sheet with a strip of semi-transparent matte tape, one
torn paper scrap with handwriting on it, a small sticky-note square, a hand-drawn
arrow pointing at one detail, the tiny label "No.01" bottom-right.

TYPE: hand-written Chinese headline "{2–6 字}" in naive uneven brush lettering at the
top, one tiny tracked-out all-caps English line beneath, one line of very small plain
sans-serif info text at the bottom edge.

PALETTE: cream #FCF5E5 ≈ 70%, ink #211F1C, grey #8B877E, accent #D8562F under 8%.
COMPOSITION: edges deliberately unaligned by 1–2 degrees; lots of empty paper still
surrounding the collage cluster; no drop shadows — layers read as flat paper only.
MOOD: personal notebook page, playful, handmade.
```

## D · 色场抽象（节日 / 联名 / 气质图）

```
A poster built like a small abstract painting, in the spirit of a colour-field canvas.

GROUND: warm ivory paper #FBF6EC with fine grain, slightly torn deckle edge.

COLOUR FIELD: one large soft rectangle of {#E5A45C / #D8562F / #6F7F53} occupying the
upper-middle ~45% of the canvas, edges soft and slightly feathered, built from 2–3
thinly layered tones (deeper at the bottom, paler at the top), matte like gouache on
rough paper — no gloss, no vignette.

FIGURINE: at the bottom centre, one tiny ink-line figure {动作，如 a person holding a
small cup up to the sky}, under 8% of the canvas, single hairline stroke.

TYPE: one hand-written Chinese character or two "{月 / 秋}" pinned in the top-right
corner like a taped label; a tiny tracked-out all-caps English line beneath it.

PALETTE: ivory, the single colour field, ink #211F1C. Nothing else.
MOOD: contemplative, warm, restrained.
```

## E · 速涂小景（食物 / 水果 / 旅行）

```
A small loose gouache vignette floating on warm off-white paper #F7F3EA with grain.

SUBJECT: {一小块场景，如 two mangoes and a cut-open one with a spoon} painted
loosely and quickly — thick opaque strokes, colour mixed on the paper, edges rough
and unfinished, a few strokes running outside the shape; the fruit may be saturated
({#E8A33D}, {#8FB73D}) but nothing else in the image is.

COMPOSITION: the vignette takes the middle band only, roughly 40% of the width,
paper white breathing above and below; no background, no table, no shadow.

TYPE: hand-written Chinese headline "{2–6 字，如 芒果熟了}" upper-left, thin wobbly
brush lettering, wide tracking; tiny all-caps English "{MANGO SEASON}" beneath.

PALETTE: paper 65%, saturated colour only inside the vignette, ink #211F1C for the
line work.
MOOD: summer, appetising, casual.
```

---

## 主题 → 符号 映射示例

| 主题 | 符号 | 建议配方 | 底色 |
|---|---|---|---|
| 冬夜热可可 | 双手捧着的杯子，白汽一笔弯线 | A | `#FBF6EC` |
| 周一开会 | 仰头灌咖啡的人，脖子拉长 | B | `#F2F1EC` |
| 读书会 | 摊开的书 + 一只指着页边的手指 | A | `#F7F3EA` |
| 记账 / 存钱 | 立在纸上的硬币 + 一小截铅笔 | B | `#F2F1EC` |
| 春茶上市 | 三片茶叶从一小罐里飘出 | E | `#DDE7DD` |
| 中秋 | 色块当月亮 + 极小人举杯 | D | `#FBF6EC` |
| 播客更新 | 一支话筒 + 手写箭头 | C | `#FCF5E5` |
| 跑步打卡 | 一双跑鞋 + 手绘圈出的日期 | C | `#F2F1EC` |
| 海边旅行 | 一小片浪 + 一把折叠椅 | E | `#DCE3E6` |
| 生日 | 一支吹到一半的蜡烛 | B | `#F6EAE6` |

## 中文标题糊了怎么办

1. 先减字：4 字以内，最好 2 字。
2. 换模型再试一次（不同模型对汉字的字形处理差别很大）。
3. 都不行就走「无字版」：prompt 里删掉 TYPE 段，只出画面，后期用字体排版（推荐手写/稚拙字体：霞鹜文楷、站酷快乐体、阿里妈妈东方大楷细字重）。
4. 需要多行小字说明（配料、地址、日期）时**一律后期排**，不要交给图像模型。
