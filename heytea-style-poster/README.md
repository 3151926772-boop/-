# 喜茶风海报图片生成 Skill

- **Skill 名**：`heytea-style-poster`
- **源目录（改这里）**：`C:\Users\Lenovo\cola\outputs\heytea-style-poster`
- **已挂载到**：`C:\Users\Lenovo\.cola\accounts\0067d70b070bc341\skills\heytea-style-poster`（目录联接，改源目录即生效）

## 文件
- `SKILL.md` — 触发条件 + 出图流程 + prompt 骨架 + 自检清单
- `references/visual-spec.md` — 色彩卡（hex）、五种构图配方、字体气质、插画质感、装饰母题、正负清单
- `references/prompt-library.md` — 五个配方的成品 prompt、主题→符号映射、中文糊字的处理办法
- `demos/` — 试跑样张

## 迭代记录
1. **v1（2026-12-04）** 依据真实喜茶海报（新品海报、中秋色场海报、龙井速涂、灵感小卡）横向拆解，定出：纸白底 `#F7F3EA` 系、留白 65–80%、单一强调色 ≤10%、稚拙手写中文 + 极小拉宽英文、水粉/蜡笔颗粒质感、五种构图配方。
   - 样张：`demos/热可可-纸感手绘海报.jpg`（配方 A，底 `#FBF6EC`，强调色 `#D8562F`）
   - 已知可调项：强调色同时出现在杯口内壁与印章上时，视觉上像"两个红"；若要更纯，把印章改成墨色，或去掉印章。

## 后续想加的东西
- [ ] 配方 F：竖排长文案（适合公众号头图）
- [ ] 一组系列图的统一模板（同一底色 + 同一装饰母题，换主体）
- [ ] 无字版 + 后期排字的 HTML 模板（中文标题 100% 可控）
