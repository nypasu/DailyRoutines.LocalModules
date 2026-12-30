# DailyRoutines Local Modules

> 个人自用的 DailyRoutines (DR) 本地模块集合，按插件内的原生分类整理。
> 预编译 `.dll` 位于 `dist/` 目录，源码位于 `src/` 目录。

## 界面与交互 (Interface)

### “跨界传送”大区分组 · `WorldTravelGroup`

在原生“跨界传送”界面按国服原四大区（陆行鸟、莫古力、猫小胖、豆豆柴）四列分组显示服务器（仅国服）。

<p align="center">
  <img src="images/wtg_icon.png" alt="“跨界传送”大区分组模块信息" width="600" />
</p>
<p align="center">
  <img src="images/wtg_preview.png" alt="“跨界传送”大区分组界面效果" width="600" />
</p>

### 天书连线概率 · `WondrousTailsPredictor`

在库洛的奇谈书（天书奇谈）界面实时计算 1 / 2 / 3 条连线概率并按阈值配色提示，辅助“重新贴”决策。

<p align="center">
  <img src="images/wt_icon.png" alt="天书连线概率模块信息" width="600" />
</p>
<p align="center">
  <img src="images/wt_preview.png" alt="天书连线概率界面效果" width="600" />
</p>

## 生产与采集 (Craft & Gather)

### 捕鱼人动画跳过 · `FisherAnimationSkipper`

跳过大部分钓鱼动画（保留咬钩提示）；切职捕鱼人时弹出悬浮开关，切出自动还原，附带官方 `AutoCountPlayers` 快捷开关。

<p align="center">
  <img src="images/fas_icon.png" alt="捕鱼人动画跳过模块信息" width="600" />
</p>

## 系统与综合 (System)

### 九宫幻卡自动化 · `AutoTripleTriad`

点击“挑战”后自动与 NPC 连续进行九宫幻卡对战，支持按指定次数或集齐掉落卡后停止、自动选用推荐卡组，并在悬浮窗显示掉落与收集状态。

> [!WARNING]
> 仅负责交互控制，须配合并开启外部插件 **TriadBuddy** 使用。

<p align="center">
  <img src="images/att_icon.png" alt="九宫幻卡自动化模块信息" width="600" />
</p>
<p align="center">
  <img src="images/att_preview.png" alt="九宫幻卡自动化面板预览" width="420" />
</p>

### 金碟机遇临门辅助 · `GoldSaucerGATEsHelper`

部分功能移植自 Saucy：

- **喷风中的幸存者**：标示吹飞概率最低的站位，以红/绿点区分是否就位（并非绝对安全）。
- **必中一闪快刀斩魔**：提前绘制竹子的直线、双向与圆形攻击范围。
- **空军装甲驾驶员**：自动射击高分靶标，避开扣分炸弹。

<p align="center">
  <img src="images/gsgh_icon.png" alt="金碟机遇临门辅助模块信息" width="600" />
</p>
<p align="center">
  <img src="images/gsgh_preview_wind.png" alt="喷风中的幸存者推荐站位提示" width="326" />
  <img src="images/gsgh_preview_slice.png" alt="必中一闪快刀斩魔范围绘制" width="269" />
</p>

### 自动每周仙人仙彩(改) · `AutoJumboCactpotCustom`

基于官方 `AutoJumboCactpot` 修改，自动选号并购买每周仙人仙彩；新增“一号多买”模式（首张随机，15 秒内后续购买沿用同号）。

> [!NOTE]
> 已声明与官方原版互斥，启用时请关闭官方原版。

<p align="center">
  <img src="images/ajc_icon.png" alt="自动每周仙人仙彩(改)模块信息" width="600" />
</p>

### 自动任务说话 · `AutoQuestSay`

点击需发言的任务目标时，自动解析任务文本并在说话频道（`/say`）发送台词，支持中、日、英、德、法客户端。

<p align="center">
  <img src="images/aqs_icon.png" alt="自动任务说话模块信息" width="600" />
</p>
<p align="center">
  <img src="images/aqs_preview.png" alt="自动任务说话聊天框效果" width="600" />
</p>

### 雇员自动跳过对话 · `RetainerAutoTalkSkip`

使用传唤铃与雇员交互期间临时启用官方 `AutoTalkSkip`，离开后自动还原，不干涉常驻开启。

<p align="center">
  <img src="images/rats_icon.png" alt="雇员自动跳过对话模块信息" width="600" />
</p>

## 使用方法 (Usage)

1. 从 `dist/` 目录按需下载对应的 `.dll` 模块文件。
2. 在 DailyRoutines 设置 → **本地模块** 中点击 **+ 添加**，填入路径并开启加载。
3. 在对应分类标签页中启用模块。

<p align="center">
  <img src="images/local_modules_list.png" alt="DailyRoutines 本地模块加载设置" width="600" />
</p>
