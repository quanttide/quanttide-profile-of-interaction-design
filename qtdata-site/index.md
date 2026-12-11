# QtData Site · 现实状态（量潮数据展示站）

> **归属**：仓 `quanttide/qtdata`，端位 `src/site`，部署 `data.quanttide.com`（OSS 桶 `qtdata-site`，`site/*` tag 触发）；取证日期 2026-12-11。这是**量潮数据展示站**，与 `qtcloud-data-site`（量潮数据云门户，`data.cloud.quanttide.com`）不是同一产品。

## 这个应用的四层

按 Garrett 五层切开，一篇管一层：

| 文件 | 层 | 管什么 |
|---|---|---|
| [ux-structure.md](ux-structure.md) | 结构层 | 决定序列、每屏信息归属、三层披露、内容清单 |
| [ux-heuristics.md](ux-heuristics.md) | 可用性判据 | Nielsen 十条落到本应用 + 已知走样 |
| [ui-skeleton.md](ui-skeleton.md) | 骨架层 | 组件处置、主行动位置 |
| [ui-surface.md](ui-surface.md) | 表面层 | 对比、邻近、对齐、重复 |

## 当前形态（实读 `src/site/src/App.tsx`）

hero 为 `h1` 量潮数据 + tagline「通过平台提供数据处理服务」+ intro（服务国内外高校科研团队与高新科技企业）+ 主行动「描述你的需求」；正文六段：两种交付路径（有配方那条链到 `lite.data.quanttide.com`）、我们为谁服务（科研团队、企业研发团队）、你会经历什么（五步：需求沟通→方案确认→执行与同步→交付与验收→后续支持）、交付物（数据蓝图、数据集、数据报告）、服务规模（规模、数据条目百万到数十亿、单项目 50GB 到 10TB、周期一周到三个月）、案例与 FAQ（四个问题：项目规模、周期、计价、数据安全）。
