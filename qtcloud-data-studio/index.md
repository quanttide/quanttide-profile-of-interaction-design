# QtCloud Data Studio · 理想体验（量潮数据云工作台）

> **归属**：仓 `quanttide/qtcloud-data`，端位 `src/studio`；取证日期 2026-12-11（改版提交 `9aa5fd2`，发版 `site/v0.1.1`）。这是量潮数据云的工作台（Flutter + go_router，七条平级路由）。

## 一句话

坐下就知道今天要做哪一餐，一步步做到交付，中途不用翻文档找入口。

## 定位

厨房。内部工作台，使用者是每天在这上面干活的交付人员，衡量标准是效率与不错漏，不是好看。

## 取舍

- **按任务流水排，不按对象清单排**：需求 → 传输 → 作业 → 流水线 → 蓝图 → 合同是一条链，导航照这条链走；
- **一屏一件事**：工作台一次只让用户专注当前那一步，其它对象的入口退到导航；
- **状态优先于内容**：进行中、等确认、失败，永远先于明细出现。

## 这个应用的四层

按 Garrett 五层切开，一篇管一层：

| 文件 | 层 | 管什么 |
|---|---|---|
| [ux-structure.md](ux-structure.md) | 结构层 | 决定序列、信息归属、三层披露、清单先行 |
| [ux-heuristics.md](ux-heuristics.md) | 可用性判据 | Nielsen 十条落到本应用 + 已知走样 |
| [ui-skeleton.md](ui-skeleton.md) | 骨架层 | 组件处置、主行动位置 |
| [ui-surface.md](ui-surface.md) | 表面层 | 对比、邻近、对齐、重复 |

## 当前形态

Flutter + go_router，`ShellRoute` 套 `AppLayout`，路由七条平级：`/`（Dashboard）、`/requirements`、`/transfer`、`/jobs`、`/pipelines`、`/blueprints`、`/contracts`；另有 `recipe_data`、`recipe_bundle_detail` 两个详情 screen。九个 screen 平铺在 `lib/screens`。