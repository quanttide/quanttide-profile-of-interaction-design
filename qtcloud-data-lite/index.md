# QtCloud Data Lite · 理想体验（量潮数据云消费面）

> **归属**：仓 `quanttide/qtcloud-data`，端位 `src/lite`；取证日期 2026-12-11（改版提交 `9aa5fd2`，发版 `site/v0.1.1`）。这是量潮数据云的轻量消费面（`/` 清单、`/shelf` 上架、`/recipes/:slug` 详情）。

## 一句话

进来就知道有什么数据能直接用：清单一眼看完，点开就是能照着做的那一份。

## 定位

餐厅。对外消费面，读者是来取货的，不是来做工的——不登录、不配置、不学习。

## 取舍

- **页签即库存侧的两件事**：看清单、看能上架什么，最多四个页签（仓内约定，`src/lite/src/routes.ts`）；
- **页内不进页签**：详情走 `/recipes/:slug`，不为了一个详情多长一个页签；
- **只读**：lite 不承担编辑与配置，写操作归 studio。

## 这个应用的四层

按 Garrett 五层切开，一篇管一层：

| 文件 | 层 | 管什么 |
|---|---|---|
| [ux-structure.md](ux-structure.md) | 结构层 | 决定序列、信息归属、三层披露、清单先行 |
| [ux-heuristics.md](ux-heuristics.md) | 可用性判据 | Nielsen 十条落到本应用 + 已知走样 |
| [ui-skeleton.md](ui-skeleton.md) | 骨架层 | 组件处置、主行动位置 |
| [ui-surface.md](ui-surface.md) | 表面层 | 对比、邻近、对齐、重复 |

## 当前形态

Vite + React。路由三个：`/`（清单 Catalog）、`/shelf`（上架 Shelf）、`/recipes/:slug`（配方详情）；页签两个：清单、上架。数据走 `api/recipes.ts` 与 `useRecipes.ts`，不写死在前端。