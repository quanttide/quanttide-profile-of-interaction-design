# QtData Studio · 骨架层（UI / skeleton）

> **归属**：仓 `quanttide/qtcloud-data`，端位 `src/studio`；取证日期 2026-12-11（改版提交 `9aa5fd2`，发版 `site/v0.1.1`）。这是量潮数据云的工作台（Flutter + go_router，七条平级路由）。

## 组件处置

现有：`AppLayout`（`ShellRoute` 外壳）+ 九个 screen（dashboard、requirements、transfer、jobs、pipelines、blueprints、contracts、recipe_data、recipe_bundle_detail）。

| 区块 | 现状 | 处置 |
|---|---|---|
| AppLayout 导航 | 七条平级 | 按流水线先后重排（需求→传输→作业→流水线→蓝图→合同）+ 首页置顶 |
| Dashboard | 一个 screen | 三段：进行中、等我处理、卡住的；每项一行带动作 |
| 对象页 | contracts、blueprints 等各一屏 | 统一骨架：顶部状态与主行动、中部明细、底部历史 |
| 详情页 | recipe_data、recipe_bundle_detail | 详情只走详情页，不弹窗，不覆盖对象页 |
| 快捷入口 | 无 | 首页每项的「下一步」直接进对应步骤，不经对象页 |

## 主行动的位置

- 每个对象页的主行动固定在顶部右，一页只有一个主按钮；
- 首页不设主按钮——它的主行动是列表里的「下一步」。

## 验收

- 首页 5 秒内能指出下一步；
- 从首页到任一步骤 ≤ 2 次点击；
- 一屏可点组件 ≤ 8（工作台可略多，但同屏只一个主按钮）。