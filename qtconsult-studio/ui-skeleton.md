# QtConsult Studio · 骨架层（UI / skeleton）

> **归属**：仓 `quanttide/qtconsult`，端位 `src/studio`（Flutter 看板）；取证日期 2026-12-11（实读仓内 `src/studio/lib` 与 AGENTS 的 OODA 约定）。

## 组件处置

现有：`login_screen`、`claims_screen`，看板复用 `quanttide_project` 的 BoardCard／BoardList／Board。

| 区块 | 现状 | 处置 |
|---|---|---|
| 登录页 | 一个 screen | 只留身份登录一件事，不混业务宣传 |
| 看板页 | claims 一屏 | 顶部三段计数（等我／等别人／已完成）+ 列表，列表按状态分组 |
| 卡片 | BoardCard 通用 | 卡面四样：标题、分类标签、负责人、状态；其余进详情 |
| 卡片详情 | 无独立页 | 点卡进详情：描述、上下文、扩展、历史 |
| 深链 | `/:wid/:pid` | 打开即定位到卡，返回回到看板原位 |

## 主行动的位置

- 看板页没有全局主按钮——主行动是列表里某张卡的「下一步」；
- 卡片详情的主行动贴底（推进状态 / 交付），一页只有一个。

## 验收

- 看板一屏可见 ≥ 6 张卡且能看出状态；
- 从看板到卡片详情 1 次点击；
- 一屏可点组件 ≤ 8，卡面不出现三个以上按钮。
