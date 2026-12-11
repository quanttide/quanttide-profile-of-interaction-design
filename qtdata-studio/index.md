# QtData Studio · 理想体验（量潮数据观测面）

> **归属**：仓 `quanttide/qtdata`，端位 `src/studio`，Web 入口 `studio.data.quanttide.com`（`studio/*` tag 构建发 OSS 桶 `qtdata-studio`）；取证日期 2026-12-11（实读 `src/studio/README.md` 与 `lib/` 结构）。

## 一句话

打开就看见项目到哪一步、数据怎么流、交付资产攒了哪些——它是被人看的，不是让人填的。

## 定位

厨房里的那面墙（观测面）。平台的正确视角是观测整个系统，而不是让人顺着流程思考。使用者是内部交付人员与要盯进度的负责人。

## 取舍

- **观测优先于录入**：页面先回答「现在什么样」，录入是副产品；
- **平台矩阵如实**：Web 是产品形态；Linux 桌面是本地开发形态；Android／iOS／macOS／Windows 脚手架在仓但 0.1.0 从未构建验证，不支持——界面上不承诺做不到的平台；
- **认领与填报归这里**：lite 只读认领结果，填写入口在这里。


## 这个应用的四层

按 Garrett 五层切开，一篇管一层：

| 文件 | 层 | 管什么 |
|---|---|---|
| [ux-structure.md](ux-structure.md) | 结构层 | 决定序列、信息归属、三层披露、内容清单 |
| [ux-heuristics.md](ux-heuristics.md) | 可用性判据 | Nielsen 十条落到本应用 + 已知走样 |
| [ui-skeleton.md](ui-skeleton.md) | 骨架层 | 组件处置、主行动位置 |
| [ui-surface.md](ui-surface.md) | 表面层 | 对比、邻近、对齐、重复 |

## 当前形态（实读）

`lib/` 分域：`app/`（config、router、shell、views：responsive、section_header、toast）、`auth/`（models/user、screens/mine_screen、services/auth_client、session）、`claim/`（models 等）。Web 由 `studio/*` tag 触发 CI 构建发 OSS 桶 `qtdata-studio`。
