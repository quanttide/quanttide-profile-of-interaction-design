# CHANGELOG

## [Unreleased]
- `qtgame-tycoon/index.md` 重写为现实状态（UX 五条 + UI 四条 + 四层导航）：场面即信息、三层披露、组件 14 与减法定案、已知越界；理想体验与九条体验原则迁往意图仓 `qtgame-tycoon/index.md`
- 写作规范三件套：`README.md` 增「目标读者」节（写给下次接手的设计师或 AI）；新增 `CONTRIBUTING.md` 五条写作注意（先定读者、正面事实、禁令句/绝对词自查、量按一屏、交稿通读）；`AGENTS.md` 增「写作规范索引」与交稿提醒，「记现实」条改为证据分两处、index 只写设计描述
- `qtdata-site/index.md` 按新写作规范重写：UX 四条 + UI 五条，删验收清单与细部枚举，改正面陈述
- `qtdata-site/index.md` 重写为纯交互设计描述：UX（决定序列、披露三层、内容清单、主行动唯一、三度量验收）与 UI（骨架、首屏、区块顺序、层级/邻近/对齐/重复、窄屏验收）两大板块，删去全部代码细节
- `qtdata-site/index.md` 理想状态（一句话／定位／取舍）移至意图仓 `qtdata-site/index.md`，本仓只留现实状态（当前形态）＋四层导航；理想与现实分仓存放
- 归属错误全部纠正：`qtdata-site`／`qtdata-lite`／`qtdata-studio` 三组按 `quanttide/qtdata` 真身重建（site 是量潮数据展示站，部署 data.quanttide.com；lite 只留壳、内容由 provider `GET /content` 下发；studio 是观测面，Web 走 studio.data.quanttide.com）；`qtconsult-lite` 按 `quanttide/qtconsult/src/lite` 真身重写（原依据误用老仓 qtcloud-consult）；十个应用目录统一加「归属」行（含 qtgame-tycoon）（仓＋端位＋部署域＋取证日期）
- `AGENTS.md` 建设规范补三条：归属先行（不从应用名推断仓）、当前形态必须带证据（取不到证写「未取证」）、一个应用一个验收单元（不批量套模板）
- 纠正归属错误：原 `qtdata-site`／`qtdata-lite`／`qtdata-studio` 三组的实测依据取自 `quanttide/qtcloud-data`（量潮数据云门户），与 `quanttide/qtdata`（量潮数据展示站）不是同一产品，改名 `qtcloud-data-{site,lite,studio}`，并各篇首加「归属」行（仓 + 端位 + 取证日期）；`qtdata-*` 三篇待按 `quanttide/qtdata` 取证后重建
- 新增六个应用档案，均按 Garrett 五层四篇（`ux-structure`／`ux-heuristics`／`ui-skeleton`／`ui-surface`）加 `index.md`：
  - `qtdata-site`——店招，单页 React 19，一屏三问（卖什么／给谁／下一步去哪）
  - `qtdata-lite`——餐厅，`/` 清单、`/shelf` 上架、`/recipes/:slug` 详情，页签即路由且 ≤ 4
  - `qtdata-studio`——厨房，Flutter go_router 七条平级路由，导航照流水排不照对象排
  - `qtconsult-site`——店招加说明书，MyST 四组（intro／user-guide／dev-guide／api-references）按读者分岔
  - `qtconsult-lite`——餐厅，方向→方案→步骤三层，`wip`/`draft` 状态须色加字双表达
  - `qtconsult-studio`——厨房，OODA 看板，卡片四组字段，深链 `/:wid/:pid`
  已知走样据实记录：`qtdata-studio` 文档写 `lib/screens/tabs/` 而实际目录为平铺、`qtconsult-lite` 方案数据曾硬编码在 `solutions.ts`、`qtconsult-studio` 状态只存在 Cubit 与接口里
- `qtgame-tycoon/` 按 Garrett 五层重切，一篇管一层：`ux-structure.md`（structure：决定序列、三层披露、信息量三层归属、字段清单先于排版、ISO 9241-11 三度量验收）、`ux-heuristics.md`（Nielsen 十条落到本游戏 + 六种 AI 走样作反面实例 + 怎么防）、`ui-skeleton.md`（skeleton：组件 14→5 处置、主行动位置）、`ui-surface.md`（surface：对比/邻近/对齐/重复、大字与灰字）；原 `ui.md`、`ux.md` 拆入四篇后删除，`index.md` 补四层导航
- 外部试玩的六条交互问题并入既有三篇（不单独成篇）：`index.md` 结算时补「可核算优先于好看」、体验原则补三条（每样东西都要参与此刻的决定、给入口就要给结果、花钱要肉疼）；`ui.md` 三层账后补「字段清单先于排版」与手算验收；`ux.md` 偏差由四条扩为六条（新增「同名不同义」「把设计说明当玩家文案」），怎么防补两条

- 新增应用档案 `qtgame-tycoon/`：模拟经营游戏理想的交互体验（场景即数字、猜测可辨、结论大字、每页一个主动作、竖屏优先）
- `qtgame-tycoon/ui.md`：UI 精简专篇——组件 14→5 的逐项处置、信息量三层账（场面/决策/账本）、渐进式披露三层（进页就在/伸手才给/事后才给）、验收线
- `qtgame-tycoon/ux.md`：UX 专篇——AI 理解偏差四例（多给信息当体验好、功能存在当可达、补丁当解决、文档界面两套），及防法
- 新增应用档案 `qtcloud-media-studio/`：媒体云工作台理想的交互体验（列表–详情三栏、草稿清单通栏、设置沉底、预留分区）
- 通用设计语言 `quanttide/` 新增「列表–详情工作台（Master–Detail）」骨架：栏序、等高、设置沉底、列表承载管理、预留分区
- 按设计定稿修订两处记录：**无顶栏、只有侧边栏**——详情区通高，交付动作（复制/推送公众号）做列表面板底部通栏按钮
- 详情工具带定稿（取代上条的清单底部方案）：交付动作移到编辑器上方的详情工具带；记录**归属原则**——动作作用于谁就住哪一栏（应用→导航栏、集合→列表面板、当前这条→详情工具带），工具带要安静、主行动唯一；实现层设计逻辑另见 qtcloud-media 仓 `docs/dev-guide`

## 0.1.0 — 2026-08-21

- 初始化交互设计档案仓库（README、AGENTS、目录蓝图：language/ + products/）
