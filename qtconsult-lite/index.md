# QtConsult Lite · 理想体验

## 一句话

按方向找到方案，看三步就知道这事能不能在自己公司照着做，想深究就点进事实源。

## 定位

餐厅。对外取货面：在研发中的咨询方案按方向、方案、步骤三层上架，读者是来挑方案的人，不是来读方法论的。

## 取舍

- **三层结构与咨询档案同构**：方向 → 方案 → 步骤，档案怎么分这边就怎么分，不另造一套分类；
- **状态必须显式**：方案带 `wip`（步骤已分解）与 `draft`（方案已形成、步骤随实施补充）两态，读者要一眼看出能不能照做；
- **方法本体不在这里**：只存定位、步骤与事实源入口（`source`），方法在域 handbook 与咨询档案。

## 这个应用的四层

按 Garrett 五层切开，一篇管一层：

| 文件 | 层 | 管什么 |
|---|---|---|
| [ux-structure.md](ux-structure.md) | 结构层 | 决定序列、信息归属、三层披露、清单先行 |
| [ux-heuristics.md](ux-heuristics.md) | 可用性判据 | Nielsen 十条落到本应用 + 已知走样 |
| [ui-skeleton.md](ui-skeleton.md) | 骨架层 | 组件处置、主行动位置 |
| [ui-surface.md](ui-surface.md) | 表面层 | 对比、邻近、对齐、重复 |

## 当前形态

Vite + React。方案数据在 `src/solutions.ts`：五个方向（devops-engineering、business-development、human-resources、product-development、vibe-working），每个方案带 `status`、`summary`、`steps`、`source`、`sourceLabel`。
