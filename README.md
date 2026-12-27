# PlayOnWindows · sbeam

> **Windows 本地游戏架、8 款免费原创小游戏，以及一张 0 元的网页商店。**

![PlayOnWindows / sbeam 主界面](docs/screenshot.png)

## 软件标题

**PlayOnWindows · sbeam**

其他可用写法：

- **中文完整标题**：`PlayOnWindows sbeam — Windows 本地游戏架、免费小游戏与商店`
- **GitHub 仓库名建议**：`playonwindows-sbeam`
- **英文标题**：`PlayOnWindows sbeam — a local Windows game shelf, eight free games, and a storefront`
- **GitHub Topics 建议**：`qt6` `cpp17` `windows` `game-launcher` `portable` `gplv3` `0bsd` `mini-games` `steam-style-store`

## 软件描述

**中文（可直接填到 GitHub 的 About / 软件简介）：**

> PlayOnWindows（小名 sbeam）是一款用 Qt 6 / C++17 编写的 Windows 本地游戏架：集中管理 .exe 与 .lnk、显示真实图标、跟踪运行状态，支持八国语言。项目还包含 8 款永久 0 元的原创小游戏、Steam 风格免费商店和历史栏目。软件与官网源代码采用 GPLv3，游戏采用 0BSD。

**English (for GitHub About):**

> PlayOnWindows (a.k.a. sbeam) is a local Windows game shelf built with Qt 6 / C++17. Collect .exe and .lnk entries with real icons and launch tracking, in eight languages. Includes Sbeam Arcade — eight original, permanently free games under 0BSD — and a Steam-style static storefront. App and website source are GPLv3.

**短描述（一句话）：** 把散落在 Windows 里的游戏，收进一张顺手的小架子。

**状态：** v1.0.0 · Windows 10 / 11 x64 · 原创项目，开发者 **debihe**。

---

## 项目里有什么

| 模块 | 一句话说明 | 入口 |
|---|---|---|
| **PlayOnWindows / sbeam 主程序** | Qt Widgets 桌面启动器，界面致敬经典 PlayOnLinux；管理本地 `.exe` / `.lnk`，不是模拟器 | [src/](src/) |
| **Sbeam Arcade** | 8 款真正可玩的原创小游戏，全部 0 元、0BSD；也可以拆成 8 个独立 GitHub 仓库 | [games/](games/) |
| **免费商店** | Steam 商店式深色首页 + 8 个游戏详情页；所有游戏 0 元、无折扣套路、无内购 | `website/store.html`、`website/store/` |
| **官网主站** | 采用 Steam 官网式深色首屏；8 张真实截图全部内联，不依赖外部图床 | `website/index.html` |
| **历史栏目** | 记录项目自述的起源：**本项目源自 2011 年 4 月 1 日 POL 社区的一个玩笑** | `website/history.html` |
| **文档与素材** | 鸣谢来源、QA 记录、真实应用截图、游戏封面、生成脚本 | [docs/](docs/)、[tools/](tools/) |

> 本 README 同时是完整项目工作区的总说明。源码压缩包包含主程序、游戏的 8 个独立目录、文档、素材和生成器；`website/`、`promo/`、`dist/` 等成品目录保存在完整工作区，上传 GitHub 时请把它们和 `dist/` 里的压缩包放进代码仓库或 **Releases**。

## 画面预览

<table>
<tr>
<td width="55%"><img src="docs/store-preview.webp" alt="Steam 商店式免费商店首页"></td>
<td width="45%"><img src="docs/games-lineup.webp" alt="8 款 Sbeam Arcade 游戏真实游戏内画面"></td>
</tr>
<tr>
<td><b>免费商店：</b>深色商店首页、8 款 0 元游戏，原创封面与真实游戏截图。</td>
<td><b>Sbeam Arcade：</b>全部为可玩的小游戏，不是空壳占位。</td>
</tr>
</table>

## 主程序：PlayOnWindows / sbeam

一个从零编写的 Qt 6 Widgets 桌面应用。视觉上参考用户提供的 PlayOnLinux 经典界面：**菜单栏、大图标工具栏、左侧 Actions 侧栏、白色游戏架、八个顶级菜单**；品牌、SVG 图标、配色、卡片和全部二级窗口均为本项目原创。

### 功能

- **安装 = 选文件**：点击「安装」或 `Ctrl+O`，多选 `.exe` / `.lnk`，或直接拖入窗口。原文件不复制、不移动、不写注册表。
- **真实图标**：读取 `.exe` 内嵌图标；`.lnk` 先解析快捷方式目标，再显示目标图标。
- **本地游戏架**：卡片网格、选中高亮、悬停反馈、右键菜单、双击启动；`.exe` 直接启动，`.lnk` 交给 Windows Shell；支持启动参数与起始目录。
- **运行状态**：运行中的卡片显示绿点，底部计数同步；「关闭」经确认后结束选中的游戏（`taskkill /T /F`）。退出 sbeam 不会关闭仍在运行的游戏。
- **条目管理**：`F2` 打开配置（显示名、目标文件、启动参数、起始目录）；`Delete` 移除条目但**不删除原始文件**；工具菜单可定位原文件、检查缺失。
- **八国语言**：English、简体中文、繁體中文、日本語、한국어、Deutsch、Français、Español；116 个文案键 × 8 个语言文件，菜单、工具栏、对话框和文件选择器一并切换。
- **完整二级窗口**：配置、设置、鸣谢、关于、快速上手、快捷键、组件、确认/提示与文件选择，全部采用同一套自绘样式。
- **绿色便携**：游戏库与设置保存在程序旁的 `data/`（`games.json` + `settings.json`）；目录不可写时自动回退到 `%LOCALAPPDATA%\debihe\sbeam`。
- **隐私**：主程序不联网、不登录、不自动更新、不加载第三方插件、不收集遥测。

### 常用操作

| 操作 | 快捷键 / 方式 |
|---|---|
| 安装（选取 `.exe` / `.lnk`） | `Ctrl+O` 或左侧「安装程序」 |
| 运行 | 双击、`Enter`、`Ctrl+Enter`，或工具栏「运行」 |
| 关闭正在运行的游戏 | `Ctrl+Shift+C`，或工具栏「关闭」 |
| 配置条目 | `F2` |
| 移除条目 | `Delete` |
| 刷新图标与状态 | `F5` |
| 设置 | `Ctrl+,` |
| 快速上手 | `F1` |

主程序命令行参数：`PlayOnWindows.exe [--lang en|zh_CN|zh_TW|ja|ko|de|fr|es] [--data-dir <目录>]`。

## Sbeam Arcade：8 款真的能玩的小游戏

8 款游戏由同一套小型 Qt 引擎编译成 8 个独立 `.exe`，各自拥有原创图标、开始/暂停/结束/重开流程、操作说明与真实 960×600 游戏内画面。所有游戏 **永久 0 元**、无内购、无广告、无需联网。

| 游戏 | 类型 | 玩法 | 操作 |
|---|---|---|---|
| [Neon Drift](games/neon-drift/README.md) | 街机 / 动作 | 三车道霓虹夜路，变道闪避，速度递增 | `← →` / `A D` 变道；`P` 暂停 |
| [Ember Quest](games/ember-quest/README.md) | 动作 / 街机 | 移动射击，守住余烬之门 45 秒 | `WASD` / 方向键移动；空格发射 |
| [Moonlit Garden](games/moonlit-garden/README.md) | 休闲 / 街机 | 提灯接住 18 枚月光花瓣，避开带刺黑莓 | 鼠标移动，或 `← →` / `A D` |
| [Tiny Tactics](games/tiny-tactics/README.md) | 策略 / 益智 | 带封堵 AI 的井字棋，记录胜/和/负 | 点击格子或 `1–9` |
| [Static Bloom](games/static-bloom/README.md) | 益智 / 节奏 | 观察四朵花亮起的顺序并重放，每轮加一朵 | 点击花朵或 `1–4` |
| [Cloudhopper](games/cloudhopper/README.md) | 休闲 / 街机 | 小云朵在紧凑云朵间自动弹跳，越跳越高 | `← →` / `A D` 左右移动 |
| [Pixel Paws](games/pixel-paws/README.md) | 休闲 / 迷宫 | 吃光 6 条小鱼，躲开两只靠近的小狗 | 方向键 / `WASD`，一步一格 |
| [Orbital Café](games/orbital-cafe/README.md) | 街机 / 休闲 | 沿行星轨道接 15 颗咖啡豆，拦截陨石保护 3 点护盾 | `← →` / `A D` 沿轨道转动 |

所有游戏通用：`Enter` / 点击屏幕开始，`P` 暂停，`Esc` 退出；结束后按 `Enter` 或 `R` 再来一局。

### 每个游戏都是独立仓库

`games/` 下按目录拆成 8 个自包含项目，均已从修复后的同一引擎生成：

```
games/neon-drift/         EmberQuest 对应 games/ember-quest/
games/moonlit-garden/     games/tiny-tactics/
games/static-bloom/       games/cloudhopper/
games/pixel-paws/         games/orbital-cafe/
```

每个目录都包含：

```
CMakeLists.txt          单游戏 CMake 工程
src/main.cpp            只选择该游戏的编译变体
src/arcade_engine.inc   共享引擎（窗口、循环、绘制辅助、输入与计时）
assets/icon.ico         原创图标，同时嵌入 exe
assets/screenshot.png   真实游戏内截图 960×600
README.md               玩法、操作与构建说明
LICENSE                 0BSD 全文
.gitignore
```

独立源码压缩包在完整工作区的 `dist/game-sources/<slug>-source.zip`；单独的可执行文件在 `dist/game-exes/<Exe>.exe`；总览见 `dist/game-sources/README.md`。`python tools/split_games.py` 可从 `games/arcade.cpp` 与最新截图重新生成全部独立项目与源码包。已实际验证：从 `static-bloom-source.zip` 解压后，可独立用 CMake + Ninja + Qt 6.8.3 构建出 `StaticBloom.exe`。

## 免费商店与历史栏目

官网是可直接上传到任意静态主机的纯静态站，页面把 CSS、JavaScript、favicon、封面与全部截图内联在 HTML 中，不依赖外部字体、CDN、图床或统计脚本。

- **主站 `website/index.html`**：Steam 官网式深色首屏——左侧品牌与“8 种语言 / 2 种格式”两项数据、蓝色渐变下载按钮、右侧斜置真实截图；下接特性、界面、语言、下载、鸣谢与 FAQ。
- **免费商店 `website/store.html`**：Steam 商店式深色首页——双层顶部导航、搜索、活动横幅、精选卡片、0BSD / GPLv3 宣传条、推荐货架和全部 8 款游戏。所有游戏永久 **0 元**，没有虚构原价或折扣；页面本身就写着“反反复复就这 8 款”。
- **8 个游戏详情页 `website/store/<slug>.html`**：原创封面、永久 0 元价格、0BSD 声明、玩法/操作、真实游戏截图和“免费获取游戏合集”。
- **历史栏目 `website/history.html`**：时间线从 2011 年愚人节开始，开头写明：**“本项目源自 2011 年 4 月 1 日 POL 社区的一个玩笑。”** 页面注明这是项目自述的起源故事，与 PlayOnLinux 官方没有隶属、合作或背书关系。

官网主站与商店的版式由用户提供的 Steam 参考截图启发；品牌、文案、封面、截图与数字均为 PlayOnWindows / sbeam 自己的内容，没有使用 Steam 的商标、图像或虚构在线人数。

## 许可证

| 范围 | 许可证 | 说明 |
|---|---|---|
| PlayOnWindows / sbeam 主程序、官网源代码与原创美术 | **GPLv3（GPL-3.0-only）** | 全文见 [LICENSE](LICENSE)；应用内「关于」、侧栏、官网页脚/FAQ/商店/历史页与宣传 PPT 均有声明 |
| 8 款 Sbeam Arcade 游戏源代码、游戏内美术、图标、封面与截图 | **0BSD（BSD Zero Clause License）** | 全文见 [games/LICENSE-0BSD.txt](games/LICENSE-0BSD.txt) 及每个独立游戏目录的 `LICENSE`；每个游戏详情页都有声明 |
| Qt 6.8.3 运行时（LGPL-3.0-only，动态链接）与 MinGW-w64 运行时 | 各自原有许可 | 详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 与绿色版 `licenses/` |

游戏与 0BSD 是独立作品；软件使用 GPLv3 不影响游戏以 0BSD 分发。项目与 PlayOnLinux 社区的关系仅是视觉致敬与鸣谢，不含其源代码、二进制或美术资源。

## 开发者与鸣谢

- **开发者：debihe** — 设计、Qt / C++ 开发、八国语言界面、8 款小游戏与官网。
- **鸣谢：PlayOnLinux 团队、贡献者与翻译者** — 包括 Quentin Pâris (Tinou)、Aymeric Petit (MulX)、Antoine Picaut、GNU_Raziel、Zoloom、Berillions、Xavier Besnard、PlayOnLinux community 及翻译者节选。名单来自 playonlinux.com 公开团队资料与 PlayOnLinux 公开 `TRANSLATORS` 文件（2026-12-27 查阅）。完整来源与说明见 [docs/CREDITS.md](docs/CREDITS.md)；应用内「支持 → 鸣谢」也列出这份名单。

PlayOnLinux 是独立项目；sbeam 只作界面视觉致敬，没有隶属或背书关系。项目设定中的起源故事是：“本项目源自 2011 年 4 月 1 日 POL 社区的一个玩笑。”

## 仓库结构

```
PlayOnWindows/
├─ README.md                 总 README（本文件）
├─ LICENSE                   GPLv3 全文
├─ THIRD_PARTY_NOTICES.md    第三方组件与许可
├─ CMakeLists.txt            主程序 Qt 6 / CMake 工程
├─ src/                      主程序源码（mainwindow、dialogs、i18n、QSS 资源加载）
├─ resources/                QSS、原创 SVG 图标、8 个 i18n JSON、app.ico/app.rc
├─ games/
│  ├─ arcade.cpp             共享的多游戏引擎源文件（总包编译用）
│  ├─ CMakeLists.txt         8 个游戏总包工程
│  ├─ icons/                 8 个原创图标
│  ├─ LICENSE-0BSD.txt       游戏许可全文
│  ├─ README.txt             游戏包使用说明
│  ├─ <slug>/                8 个可单独上传 GitHub 的独立游戏项目
│  └─ ...
├─ store_assets/             商店封面、活动横幅、8 张真实游戏截图
├─ docs/                     截图、鸣谢来源、QA 记录（QA.md / QA-STORE.md）
├─ tools/                    构建、游戏海报、商店、官网、PPT 与拆分脚本
├─ packaging/                绿色版说明与许可证原文
├─ website/                  官网、商店、8 个详情页、历史、下载与整站 zip 的构建目标
├─ promo/                    宣传 PPT 与逐页预览
└─ dist/                     绿色版、游戏合集、8 个独立源码包/独立 exe、源码总包、PPT、官网整包、SHA256SUMS.txt
```

## 从源码构建

环境：**Qt 6.8.3**（Widgets、Svg）、**MinGW-w64 13.1**、CMake ≥ 3.21、Ninja；Qt 6.5+ 的其它版本也可。

### 主程序

```powershell
cmake -S . -B .build -G Ninja -DCMAKE_BUILD_TYPE=Release `
  -DCMAKE_PREFIX_PATH=C:/Qt/6.8.3/mingw_64 `
  -DCMAKE_C_COMPILER=C:/Qt/Tools/mingw1310_64/bin/gcc.exe `
  -DCMAKE_CXX_COMPILER=C:/Qt/Tools/mingw1310_64/bin/g++.exe
cmake --build .build -j 8
```

生成绿色版（复制可执行文件、调用 `windeployqt`、收集运行时与许可证并压缩）：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools\build_portable.ps1
```

### 8 款游戏

```powershell
cmake -S games -B games/.build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=C:/Qt/6.8.3/mingw_64
cmake --build games/.build -j 8
```

然后运行 `python tools/make_store_assets.py`、`python tools/split_games.py` 生成海报与 8 个独立项目/源码包。每个独立游戏也可进入其目录直接执行 `cmake -S . -B build ... && cmake --build build`。

### 官网、商店、PPT

```powershell
python tools\make_store_assets.py
python tools\build_source_zip.py
python tools\build_promo.py
python tools\build_site.py
python tools\build_store.py
```

`build_site.py` 与 `build_store.py` 需要 `dist/` 中已有发行物，并读取 `store_assets/`；重建后请同步 `dist/SHA256SUMS.txt`。官网与商店也可以直接在浏览器打开 `website/index.html`、`website/store.html`、`website/history.html` 查看。

## 质量与已知边界

- 主程序已实际验证：空库首启、八国语言键一致性、安装选取、F2 重命名、Delete 移除且保留原文件、设置/游戏库持久化、`.exe` 与 `.lnk` 的真实启动/关闭、中文文件选择器；详见 [docs/QA.md](docs/QA.md)。
- 8 款游戏均已实际构建、启动并生成真实游戏内截图；对 Neon Drift、Tiny Tactics、Static Bloom 等还做了键盘交互检查。修复记录见 [docs/QA-STORE.md](docs/QA-STORE.md)：Cloudhopper 云朵改为紧凑可达生成，Neon Drift 障碍改为三车道洗牌袋，Static Bloom 序列状态机重写。
- 这是 Windows 本机程序的**启动器**，不是 Wine 类模拟器，不运行 Linux / macOS / DOS 程序。
- 游戏需要游戏自身已经安装并可由当前 Windows 用户运行；需要 Steam / Epic 等前置启动器的游戏，请先启动对应启动器。
- `.lnk` 由 Windows Shell 打开，因此系统自己的安全提示、UAC 或文件关联提示仍可能出现。
- 主程序内没有自动更新、云同步、外部插件加载或内置商店；免费商店是官网的静态页面。
- 绿色版与游戏包目前只提供 Windows x64 构建；界面语言共八种，未包含 Arabic、Русский 等。
- 官网为可部署的静态站，尚未公网托管；上传 `website/` 到任意静态主机即可使用。

## 发行文件

完整工作区的 `dist/` 中通常包含：

- `PlayOnWindows-portable-win64.zip` — 主程序绿色版（首次运行为空库）
- `PlayOnWindows-Games-Win64.zip` — 8 款小游戏合集（自带 Qt 运行时，解压可玩）
- `game-sources/<slug>-source.zip` — 8 个独立游戏源码包
- `game-exes/<Exe>.exe` — 8 个独立游戏可执行文件
- `PlayOnWindows-source.zip` — 主程序 + 游戏 + 官网/商店/PPT 生成器 + 素材与文档的源码总包
- `PlayOnWindows-website.zip` — 主站、免费商店、8 个详情页、历史与游戏下载的整站包
- `PlayOnWindows-promo.pptx` — 8 页 16:9 宣传 PPT（含演讲备注）
- `SHA256SUMS.txt` — 全部发行文件的 SHA-256 校验值

这些构建产物不放进源码总包，以免循环打包；在 GitHub 上请把它们放到 **Releases**，或在仓库中保留 `dist/` 目录。

## 许可证补充与致谢

完整 GPLv3 文本见 [LICENSE](LICENSE)；游戏 0BSD 全文见 [games/LICENSE-0BSD.txt](games/LICENSE-0BSD.txt)；第三方 Qt / MinGW 运行时说明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。项目历史与 QA 记录见 [docs/](docs/)。感谢 PlayOnLinux 团队、贡献者和翻译者，也感谢每一个愿意把游戏时间留给好点子的人。

— **debihe**，2026-12-27
