# QtConsult Studio · 理想体验

> **归属**：仓 `quanttide/qtconsult`，端位 `src/studio`（Flutter 看板）；取证日期 2026-12-11（实读仓内 `src/studio/lib` 与 AGENTS 的 OODA 约定）。

## 一句话

打开看板就知道手上哪几张卡要动，判断、决定、行动都在这块板上完成，不用切去别处。

## 定位

厨房。咨询顾问自己的工作台：OODA 循环（观察、判断、决定、行动）跑在一个看板上，衡量标准是今天推进了几件，不是界面多完整。

## 取舍

- **复用通用看板模型，不迁就**：卡片与列表优先用 `quanttide_project` 的通用模型；OODA 特化需求压不进通用层时就定义自有模型——抽象不该成为新需求的瓶颈；
- **卡片字段分组固定**：标识（id/title/description）、分类（category/tags）、上下文（date/assignee）、扩展（custom）四组，扩展只放业务私有字段；
- **深链是入口**：`/:wid/:pid` 直接定位到某块看板的某张卡，链接能贴进对话里。

## 这个应用的四层

按 Garrett 五层切开，一篇管一层：

| 文件 | 层 | 管什么 |
|---|---|---|
| [ux-structure.md](ux-structure.md) | 结构层 | 决定序列、信息归属、三层披露、清单先行 |
| [ux-heuristics.md](ux-heuristics.md) | 可用性判据 | Nielsen 十条落到本应用 + 已知走样 |
| [ui-skeleton.md](ui-skeleton.md) | 骨架层 | 组件处置、主行动位置 |
| [ui-surface.md](ui-surface.md) | 表面层 | 对比、邻近、对齐、重复 |

## 当前形态

Flutter + go_router，深链 `/:wid/:pid`；screen 层现有登录（`login_screen.dart`）与 claims（`claims_screen.dart`）两块，看板组件走 `quanttide_project`（BoardCard、BoardList、Board、Project、Task），状态在 `ConsultCubit`，数据服务层带缓存与 provider API。
