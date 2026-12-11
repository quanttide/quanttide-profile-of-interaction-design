# QtData Studio · 骨架层（UI / skeleton）

> **归属**：仓 `quanttide/qtdata`，端位 `src/studio`，Web 入口 `studio.data.quanttide.com`（`studio/*` tag 构建发 OSS 桶 `qtdata-studio`）；取证日期 2026-12-11（实读 `src/studio/README.md` 与 `lib/` 结构）。

## 组件处置

| 区块 | 现状 | 处置 |
|---|---|---|
| `app/shell` | 外壳（导航 + 内容区） | 导航按「总览 → 项目 → 流程 → 资产」排，总览置顶 |
| `app/router` | 路由表 | 对象页各有稳定路径，深链可贴 |
| `app/views/responsive` | 断点工具 | 全站断点唯一来源，页面不自定 |
| `app/views/section_header` | 段标题 | 每段一个 `section_header`，不手写标题样式 |
| `app/views/toast` | 提示 | 只做提示，不代替状态展示 |
| `auth/screens/mine_screen` | 我的 | 账号信息与退出；未登录给登录 |
| `claim/models` | 认领 | 认领状态在对象页可见，填写入口唯一 |

## 主行动的位置

- 总览没有全局主按钮，主行动是列表里某一项的「下一步」；
- 对象页主行动固定一处，一页只有一个主按钮。

## 验收

- 总览 5 秒内能指出卡着的事；
- 从总览到对象明细 ≤ 2 次点击；
- 一屏只一个主按钮。
