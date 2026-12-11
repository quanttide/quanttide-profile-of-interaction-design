# QtData Studio · 表面层（UI / surface）

> **归属**：仓 `quanttide/qtdata`，端位 `src/studio`，Web 入口 `studio.data.quanttide.com`（`studio/*` tag 构建发 OSS 桶 `qtdata-studio`）；取证日期 2026-12-11（实读 `src/studio/README.md` 与 `lib/` 结构）。

## 一、对比

- 状态色阶固定一套（进行中／等待／阻塞／完成），不逐页换色；
- 卡片标题重于字段，字段重于时间。

## 二、邻近

- 状态与其下一步动作贴紧；负责人与日期同组；
- 卡片间距大于卡内行距，边界一眼可辨。

## 三、对齐

- 状态点固定在卡片右上；计数区等宽对齐；时间与数量右对齐、等宽数字。

## 四、重复

- 全站复用 `section_header` 与同一卡片密度，不为单页特调。

## 验收

- 一屏只一个视觉焦点，落在该动的那一项；
- 状态点在所有卡同一位置；
- 窄窗（`responsive` 断点以下）卡片单列不折行。
