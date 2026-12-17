# WitchGO

WitchGO 是在 Windows 上使用的 Fate/Grand Order（FGO）自动出击程序：连接模拟器或 ADB 设备，按队伍设置前往关卡、选择助战并自动战斗。

本仓库发布 Windows 打包版。当前版本是 [0.3.9beta](https://github.com/witchAlice930/WitchGO-releases/releases/tag/v0.3.9beta)（只发布更新包）；完整包为 [0.3.0](https://github.com/witchAlice930/WitchGO-releases/releases/tag/v0.3.0)。

作者：[b站_witchAlice930](https://space.bilibili.com/47663666)

## 功能介绍

- **出击**：按游戏队伍画面布置编队（六张卡和御主），在同一处选择关卡、助战并查看实时画面。可从任意画面导航到关卡（也支持录制路线），出击前可把阵容写入游戏的队伍预设。助战可选从者或礼装（含冠位助战）。顶栏可「导入 BBC」（从 BBC / BBchannel·Witch 的队伍文件生成新队伍）或「导入 Chaldea」（读取 Laplace 分享）。开始后按次数或 AP 自动出击，可用苹果回复 AP；茶壶和风暴罐按页面开关使用。
- **战斗**：编辑每个回合的技能、换人、宝具和出卡策略；同一回合可按手牌走不同分支。战斗模拟会估算伤害、击杀和 NP 回复；自动规划可先参考同阵容的分享打法，再自行搜索。
- **组队**：按关卡查找能通过的队伍，并优先参考玩家现有的从者、礼装能凑出的分享。
- **羁绊**：满羁绊识别、喂梦火，以及按御主 COST 上限为队伍配礼装。
- **用户数据**：导入登录数据后查看账号的从者、礼装和抽卡概率，可切换账号。
- **连接**：查找并连接设备，查看实时画面和截图。目前支持 Windows 上的 MuMu 12、MuMu 5、LDPlayer 9，以及 ADB 设备。
- **画面库**：保存和查看识别用的画面。
- **设置**：主题（深色 / 浅色 / 跟随系统）、语言（简体中文、繁体中文、英语）、启动时自动连接、提示音等。
- **版本更新**：查看更新日志，检查 GitHub 上的新版本，下载更新包后一键安装并重启；也可以选择或拖入本地更新包再安装。

窗口为无边框：顶部可拖动（双击最大化），右上角有最小化、最大化、关闭，四边和四角可以拉伸，最大化时不会盖住任务栏。程序使用月亮图标。

## 使用教程

1. 从 [发布页](https://github.com/witchAlice930/WitchGO-releases/releases) 下载完整包 `WitchGO-0.3.0-win64.zip`（见 [v0.3.0](https://github.com/witchAlice930/WitchGO-releases/releases/tag/v0.3.0)），解压到任意目录。
2. 打开解压出的 `WitchGO` 文件夹，运行 `WitchGO.exe`。设置和日志在程序旁边的 `config\`，队伍在 `teams\`（首次启动会生成示例），截图在 `captures\`，出击记录在 `runs\`。
3. 启动模拟器后，在侧栏「连接」中点击查找设备，或使用「查找模拟器并连接」。启动时会自动连接上次使用的设备，可在「设置」里关闭。
4. 打开「出击」页，选择或新建队伍，设置关卡和助战，再点「出击」。若已有 BBC（BBchannel·Witch）的队伍文件，可用顶栏「导入 BBC」导入；若有 Chaldea Laplace 分享链接，可用「导入 Chaldea」导入。导入 BBC 时关卡需在出击页另行选择。
5. 之后可在「版本更新」页检查并安装新版本。GitHub 下载慢或打不开时，从发布页下载 `WitchGO-版本-update-win64.zip`（最好连同同名的 `.sha256`），在该页点「选择更新包」或拖到虚线框，识别成功后再点「安装并重启」。不要选带 `assets` 的完整安装包。也可以把更新包放进 `config\update` 后刷新。更新不会改动 `config`、`teams`、`captures`、`runs` 和 `assets`；失败时会退回原来的版本；安装成功后更新包会被删除。
