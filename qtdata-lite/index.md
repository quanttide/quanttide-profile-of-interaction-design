# QtData Lite · 理想体验（量潮数据消费面）

> **归属**：仓 `quanttide/qtdata`，端位 `src/lite`，部署 `lite.data.quanttide.com`（`lite/*` tag 触发）；取证日期 2026-12-11（实读 `src/lite/README.md` 与 `src/lite/src` 结构）。

## 一句话

进来就看到有哪些现成配方能直接用，点开一份读完就能照着做，不用登录也不填表。

## 定位

餐厅。轻量对外消费面：只留壳，配方内容全部由 `qtdata-provider` 的 `GET /content` 下发，本端不存任何配方数据。读者是来取货的，不是来做工的。

## 取舍

- **壳与内容分离**：上架一条配方＝把注册表导进持久层，不发版、不重启 provider、本端也不重部署；
- **只读**：认领结果只展示，填写入口归观测面（studio）；
- **失败要说人话**：装载期给骨架、失败可重试、版本不兼容给原因不猜字段；503（持久层没这份内容）说「内容暂时不可用」，不说成冷启动。

## 当前线上

两条：获取麦肯锡官网的营销案例（营销管理）、PSID 变量可用性采集（数据集档案）。

## 这个应用的四层

按 Garrett 五层切开，一篇管一层：

| 文件 | 层 | 管什么 |
|---|---|---|
| [ux-structure.md](ux-structure.md) | 结构层 | 决定序列、信息归属、三层披露、内容清单 |
| [ux-heuristics.md](ux-heuristics.md) | 可用性判据 | Nielsen 十条落到本应用 + 已知走样 |
| [ui-skeleton.md](ui-skeleton.md) | 骨架层 | 组件处置、主行动位置 |
| [ui-surface.md](ui-surface.md) | 表面层 | 对比、邻近、对齐、重复 |

## 当前形态（实读）

三页：`Home`（配方清单）、`RecipeDetail`（一份配方）、`Mine`（我的）。「我的」已接入量潮账号（`quanttide-auth`）：未登录显登录表单，已登录显账号信息与退出。路由与结构见 `src/lite/src/routes.ts`。
