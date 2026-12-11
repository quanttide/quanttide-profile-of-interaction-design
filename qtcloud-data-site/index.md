# QtCloud Data Site · 理想体验（量潮数据云门户）

> **归属**：仓 `quanttide/qtcloud-data`，端位 `src/site`；取证日期 2026-12-11（改版提交 `9aa5fd2`，发版 `site/v0.1.1`）。这是量潮数据云门户（部署在 data.cloud.quanttide.com）。

## 一句话

一屏说清我们卖什么数据资产、给谁用，看完知道下一步点哪里。

## 定位

店招。它不承载业务操作，只回答三个问题：这里卖什么、我这种角色能不能用、下一步去哪（lite 消费、studio 干活、还是直接问人）。

## 取舍

- **只做一屏**：店招不铺长页，不写功能清单，不列技术栈；
- **给角色指路**：同一屏上按角色分岔（想看的去 lite、想做的去 studio），不要求读者先理解产品线；
- **不追视觉花活**：先保证第一屏三问都有答案，再谈排版。

## 这个应用的四层

按 Garrett 五层切开，一篇管一层：

| 文件 | 层 | 管什么 |
|---|---|---|
| [ux-structure.md](ux-structure.md) | 结构层 | 决定序列、每屏信息归属、三层披露、清单先行 |
| [ux-heuristics.md](ux-heuristics.md) | 可用性判据 | Nielsen 十条落到本应用 + 已知走样 |
| [ui-skeleton.md](ui-skeleton.md) | 骨架层 | 组件处置、主行动位置 |
| [ui-surface.md](ui-surface.md) | 表面层 | 对比、邻近、对齐、重复 |

## 当前形态

React 19 + Vite 单页（`src/site/src/App.tsx`）。2026-12-11 第一轮改版后（提交 `9aa5fd2`）：hero 为品牌名 + 一句结果导向的定位 + 两段解释（配方在此解释为「写清楚的加工步骤」）；下方四块能力——配方清单（lite）、工作台（studio）、按需接入（provider／cli）、代码仓库（GitHub），每块三样（名字、解决什么、谁去用）加 2–4 条能力清单，共 12 条全部展开；页尾一行指向文档站。

实测（1440×800 一屏四块全见；375×667 页高 1298px、首屏只见一块）。已知三处退步见 [ux-heuristics.md](ux-heuristics.md) 的「已知走样」。