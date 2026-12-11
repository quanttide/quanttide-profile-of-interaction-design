# QtConsult Lite · 理想体验（方案文档站）

> **归属**：仓 `quanttide/qtconsult`，端位 `src/lite`，部署 `lite.consult.quanttide.com`（OSS 桶 `qtconsult-lite`，`lite/*` tag 触发）；取证日期 2026-12-11（实读 `src/lite/README.md` 与 `src/` 结构）。与老仓 `qtcloud-consult` 的 lite（`lite.consult.cloud.quanttide.com`）不是同一端。

## 一句话

翻目录找到自己方向的方案，点开一页读完，验收标准列成清单可以当场对。

## 定位

餐厅。只读的方案文档站：首页是方案目录，方案走 `/solutions/<name>`，一页读完一篇文档。

## 取舍

- **只读、无表单、无登录**：认领、本企业接入填报、验收判定都在 Studio 做，这里一概不做；
- **正文四段渲染**：需求、意图、方案、验收；验收标准列成清单，不用勾选框——方框只表示「一条可核对的条目」；
- **正本在 provider 桶**：`<prefix>/solution/<name>.json`，形状是 `quanttide-tech-toolkit` 的 `ConsultSolution`；前端不存方案数据。


## 这个应用的四层

按 Garrett 五层切开，一篇管一层：

| 文件 | 层 | 管什么 |
|---|---|---|
| [ux-structure.md](ux-structure.md) | 结构层 | 决定序列、信息归属、三层披露、内容清单 |
| [ux-heuristics.md](ux-heuristics.md) | 可用性判据 | Nielsen 十条落到本应用 + 已知走样 |
| [ui-skeleton.md](ui-skeleton.md) | 骨架层 | 组件处置、主行动位置 |
| [ui-surface.md](ui-surface.md) | 表面层 | 对比、邻近、对齐、重复 |

## 当前形态（实读）

`src/` 结构：`App.tsx` + `routes.ts`，`components/SolutionsProvider.tsx` 与 `solutionsContext.ts` 负责取数分发，`pages/Home.tsx`（目录）与 `pages/SolutionDetail.tsx`（正文），`services/api.ts` 与 `services/solutions.ts` 走接口。正式构建必须给 `QTCONSULT_API_BASE_URL`。
