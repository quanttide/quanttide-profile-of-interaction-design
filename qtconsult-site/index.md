# QtConsult Site · 理想体验

> **归属**：仓 `quanttide/qtconsult`，端位 `src/site`（MyST 文档站，部署 `docs.consult.quanttide.com`，`docs/*` tag 触发）；取证日期 2026-12-11（实读 `docs/` 目录与 `myst.yml`）。

## 一句话

进来先认出自己是哪一种读者，一路点到能照做的那一页，不用在半路判断「这页是给谁写的」。

## 定位

店招加说明书。它既是咨询业务的对外门面，也是用户、开发者、集成方各自的操作手册——所以它的第一件事不是讲卖点，是按读者分流。

## 取舍

- **按读者分岔，不按功能分岔**：intro（这是什么）、user-guide（怎么用）、dev-guide（怎么部署）、api-references（接口长什么样）四组，就是四类读者的入口；
- **文档站只讲已经成立的东西**：路线图与待办不进这里，留在仓库的 ROADMAP；
- **发布即文档**：推 `docs/*` tag 自动发布，文档与代码同仓，改文档不必另开流程。

## 这个应用的四层

按 Garrett 五层切开，一篇管一层：

| 文件 | 层 | 管什么 |
|---|---|---|
| [ux-structure.md](ux-structure.md) | 结构层 | 决定序列、信息归属、三层披露、清单先行 |
| [ux-heuristics.md](ux-heuristics.md) | 可用性判据 | Nielsen 十条落到本应用 + 已知走样 |
| [ui-skeleton.md](ui-skeleton.md) | 骨架层 | 组件处置、主行动位置 |
| [ui-surface.md](ui-surface.md) | 表面层 | 对比、邻近、对齐、重复 |

## 当前形态

MyST 文档站（`https://docs.consult.quanttide.com`），源文件在仓的 `docs/`，四组目录：`intro/`、`user-guide/`、`dev-guide/`、`api-references/`。
