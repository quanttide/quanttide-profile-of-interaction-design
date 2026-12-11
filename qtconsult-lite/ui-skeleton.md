# QtConsult Lite · 骨架层（UI / skeleton）

> **归属**：仓 `quanttide/qtconsult`，端位 `src/lite`，部署 `lite.consult.quanttide.com`（OSS 桶 `qtconsult-lite`，`lite/*` tag 触发）；取证日期 2026-12-11（实读 `src/lite/README.md` 与 `src/` 结构）。与老仓 `qtcloud-consult` 的 lite（`lite.consult.cloud.quanttide.com`）不是同一端。

## 组件处置

| 区块 | 现状 | 处置 |
|---|---|---|
| 外壳 `App.tsx` | 路由 + Provider | Provider 负责取数，页面只管渲染 |
| `pages/Home` | 方案目录 | 按方向分组，每项一行：名字 + 一句话定位 |
| `pages/SolutionDetail` | 四段正文 | 需求、意图、方案、验收；验收列清单 |
| `components/SolutionsProvider` | 取数与上下文 | 加载、失败、内容三种态都在这里定，页面不各自判 |
| `services/api.ts` | 接口 | 基址来自 `QTCONSULT_API_BASE_URL` |

## 主行动的位置

- 目录页主行动是「点开一篇」，列表项本身可点；
- 方案页主行动是「读完照做」，所以正文是主体，不要在主行动位置放按钮。

## 验收

- 方案页一屏内可见标题与第一段；
- 从目录到方案 1 次点击；
- 无登录、无表单元素出现在任何页面。
