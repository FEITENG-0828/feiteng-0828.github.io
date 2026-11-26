# Minecraft 夜间界面配色调研

研究日期：2026-10-31

## 研究问题

MCSR 分区页面在 `assets/site/site.css` 第 483 行用 `body[class*="theme-"]` 设定页面底色，并在第 487–555 行的 7 个 `body.theme-*` 主题块里覆盖 `--tardis-bg`、`--tardis-line`、`--tardis-text`、`--tardis-text-dim`、`--tardis-ice`、`--tardis-lamp` 与 `--guide-accent-soft`。受影响的页面是 MCSR 目录页、第 0–6 章与术语表。站点首页 `index.html` 与 `docs` 下的页面不带主题类，使用 `docs/research/tardis-palette.md` 确定的 TARDIS 色板，不在本次替换范围。

本次调研回答以下问题。

- 官方是否存在独立的夜间模式配色，官方深色界面由哪些元素构成。
- Java 版界面纹理中按钮、容器面板、弹窗、提示框、遮罩与快捷栏的精确色值是多少。
- minecraft.net 官网固定深色配色的变量、正文链接色与功能色有哪些。
- 官方是否存在按维度（主世界、下界、末地、深板岩等）区分的界面配色规范。
- 哪些数值只能由官方截图取样得到，取样误差是多少。
- 可以写入站点主题块的颜色清单，以及每组文字与底色的 WCAG 2.x 对比度。

需要的颜色类别：页面背景、面板、提亮面板、边框、正文文字、次要文字、强调色、暖色强调。

## 资料读取情况

无法读取或没有取得的内容：

- `launchercontent.mojang.com` 下的 `launcherPatchNotes.json`、`patchnotes.json`、`all.json` 返回 404。可以读取的 `news.json` 与 `javaPatchNotes.json` 只包含补丁说明与宣传图，没有启动器界面截图，没有当作色值证据。
- 启动器安装包内的界面资源文件没有取得，启动器界面的具体色值没有一手数值可用。
- `www.minecraft.net/en-us/download` 页面可以读取，页面内只有 1 张图片（`minecraft-creeper-face.jpg`），没有启动器界面截图。
- `@mojang/web-theme-bootstrap` 只读取了 npm 注册表的包描述，没有下载包内的 SCSS 源码。
- 第三方取色站点没有读取，本文没有采用任何取色站点的数值。

可以读取的内容：

- [Minecraft 官网样式表](https://www.minecraft.net/webui/mc-components.min.css)，1053145 字节，HTTP 200。
- [Java 版版本清单](https://piston-meta.mojang.com/mc/game/version_manifest_v2.json)、[26.3 版本描述](https://piston-meta.mojang.com/v1/packages/5df1795e16eea19d75b923d66ecca9ce183353c5/26.3.json)、[资源索引 34](https://piston-meta.mojang.com/v1/packages/917ff6d74b9f635c46bac0d28857206bbcc1ffe4/34.json) 与 [Java 版客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)，HTTP 200。
- [JSON UI 全局变量](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/jsonuireference/examples/jsonuicomponents/ui_global_variables?view=minecraft-bedrock-stable) 与 [Raw Message JSON](https://learn.microsoft.com/en-my/minecraft/creator/reference/content/rawmessagejson?view=minecraft-bedrock-experimental)，HTTP 200。
- [启动器新闻内容](https://launchercontent.mojang.com/v2/news.json) 与 [Java 版补丁说明](https://launchercontent.mojang.com/v2/javaPatchNotes.json)，HTTP 200。
- [@mojang/web-theme-bootstrap 包描述](https://registry.npmjs.org/@mojang/web-theme-bootstrap)，HTTP 200。
- [Minecraft Wiki 颜色代码页](https://minecraft.wiki/w/Formatting_codes) 与 [Minecraft Wiki 启动器 3.15.8 页](https://minecraft.wiki/w/Launcher_3.15.8)，HTTP 200，属于二手资料。
- [WCAG 2.1 对比度最小值](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html) 与 [WCAG 2.1 非文本对比度](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html)，HTTP 200。

## 官方资料可以确认的事实

- 官方没有提供可切换的夜间模式，也没有一套专门的夜间配色变量。Java 版界面由浅灰容器面板、灰色按钮与黑色半透明遮罩组合而成；minecraft.net 官网固定使用深色 core 色板，样式表内没有跟随系统的主题切换分支。
- Java 版界面没有按维度着色的纹理。唯一按分类变化的界面底纹是成就背景，共 5 张 16x16 纹理，与维度主题配色没有对应关系。
- 官网色板按产品线分组，没有按维度命名的分组。

### 客户端资源

- Java 版最新正式版本为 26.3，`releaseTime` 为 `2026-09-15T11:23:02+00:00`；客户端文件 41483720 字节，sha1 为 `e877b6a07acd633fb3bb475002175cec036e7b87`；`assetIndex` 编号为 34，索引文件 597035 字节，sha1 为 `917ff6d74b9f635c46bac0d28857206bbcc1ffe4`。索引内 5147 个对象：4961 个音频、146 个 JSON、32 个 PNG、5 个 ZIP、2 个 ICNS、1 个 mcmeta。32 个 PNG 中 10 个是启动器图标、7 张是标题背景全景图、15 张是 Realms 图片；路径含 `gui` 的 22 个 PNG 全部属于标题背景与 Realms。界面控件纹理只存在于客户端文件内（`assets/minecraft/textures/gui/` 下 563 张 PNG）。来源：[版本清单](https://piston-meta.mojang.com/mc/game/version_manifest_v2.json)、[26.3 版本描述](https://piston-meta.mojang.com/v1/packages/5df1795e16eea19d75b923d66ecca9ce183353c5/26.3.json)、[资源索引 34](https://piston-meta.mojang.com/v1/packages/917ff6d74b9f635c46bac0d28857206bbcc1ffe4/34.json)、[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 容器面板底色为 `#FFC6C6C6`（8548 像素），槽位底色为 `#FF8B8B8B`（11946 像素），描边为 `#FF000000`（4100 像素），槽位阴影为 `#FF373737`（1638 像素），高光为 `#FFFFFFFF`（2302 像素）。原文条目：`assets/minecraft/textures/gui/container/inventory.png`。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 站点指南对应的 1.16.1 客户端采用同一组容器色：`container/inventory.png` 的 `#8b8b8b` 占 34.4%、`#c6c6c6` 占 24.8%，与现代版本一致，说明容器面板在各版本都保持浅灰。来源：[1.16.1 客户端文件](https://piston-data.mojang.com/v1/objects/c9abbe8ee4fa490751ca70635340b7cf00db83ff/client.jar)。
- 按钮的常态主色为 `#FF6F6F6F`（1211 像素），描边 `#FF000000`（436 像素），相邻行像素为 `#FF6D6D6D`、`#FF707070`、`#FF6E6E6E`、`#FF717171`，起伏为每通道 1 到 2。原文条目：`assets/minecraft/textures/gui/sprites/widget/button.png`。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 按钮的悬停主色为 `#FF757575`（1211 像素），描边 `#FFFFFFFF`（436 像素）。原文条目：`assets/minecraft/textures/gui/sprites/widget/button_highlighted.png`。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 按钮的禁用主色为 `#FF2C2C2C`（1707 像素），次色 `#FF2A2A2A`（491 像素），描边 `#FF000000`（436 像素）。原文条目：`assets/minecraft/textures/gui/sprites/widget/button_disabled.png`。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 弹出面板底色为 `#FF303030`（4928 像素），高光条为 `#FF555555`（1528 像素），描边为 `#FF000000`（773 像素）。原文条目：`assets/minecraft/textures/gui/sprites/popup/background.png`。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 提示框底色为 `#F0100010`（7052 像素），即 RGB `#100010`、alpha 0.94；边框为紫色渐变，取值为 `#505000FF`（82 像素）、`#5028007F`（80 像素）、`#503300A0`、`#503800B0`、`#504100D0`，alpha 均为 0x50。原文条目：`assets/minecraft/textures/gui/sprites/tooltip/background.png` 与 `assets/minecraft/textures/gui/sprites/tooltip/frame.png`。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 全屏菜单的遮罩为纯色 `#40000000`，即黑色 25% 不透明，纹理内 256 个像素全部相同；世界内菜单使用同一数值。原文条目：`assets/minecraft/textures/gui/menu_background.png`、`assets/minecraft/textures/gui/inworld_menu_background.png`。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 列表区域的遮罩为纯色 `#70000000`，即黑色 44% 不透明；世界内列表使用同一数值。原文条目：`assets/minecraft/textures/gui/menu_list_background.png`、`assets/minecraft/textures/gui/inworld_menu_list_background.png`。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 社交界面面板底色为 `#FF373737`（3960 像素）与 `#FFC6C6C6`（2000 像素），描边为 `#FF000000`（765 像素）；深色版本 `background_dark.png` 与弹出面板数值相同。原文条目：`assets/minecraft/textures/gui/sprites/friends/background.png`、`assets/minecraft/textures/gui/sprites/social_interactions/background.png`、`assets/minecraft/textures/gui/sprites/friends/background_dark.png`。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 快捷栏底色为 `#BA272505`（1167 像素），即 RGB `#272505`、alpha 0.73；边框为 `#FF5D5D5D`（414 像素），描边为 `#FF000000`（404 像素）。原文条目：`assets/minecraft/textures/gui/sprites/hud/hotbar.png`。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 警示按钮底色与普通按钮相同，为 `#FF6F6F6F`（81 像素），描边 `#FF000000`（76 像素），警示图标为 `#FFFFDB60`（54 像素）。原文条目：`assets/minecraft/textures/gui/sprites/dialog/warning_button.png`。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 文字纹理 `ascii.png` 的字形像素为 `#FFFFFFFF`（2534 像素），其余为透明，说明文字颜色在绘制时由代码指定，纹理本身不携带文本颜色。原文条目：`assets/minecraft/textures/font/ascii.png`。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 界面资源内没有聊天背景纹理，`assets/minecraft/textures` 下唯一包含 `chat` 的条目是图标 `assets/minecraft/textures/gui/sprites/icon/chat_modified.png`（117 字节）。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 按分类变化的界面底纹只有成就背景图块，共 5 张 16x16 纹理：`stone.png` 主色 `#FF7F7F7F`（118 像素）、`nether.png` 主色 `#FF652828`（72 像素）、`end.png` 主色 `#FFD5DA94`（75 像素）、`adventure.png` 主色 `#FFE3DBB0`（112 像素）、`husbandry.png` 主色 `#FF966C4A`（95 像素）。原文条目：`assets/minecraft/textures/gui/advancements/backgrounds/`。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 界面纹理没有按维度划分目录。`assets/minecraft/textures/gui/sprites/` 下有 24 个分组目录，全部按控件功能命名：`advancements`、`boss_bar`、`container`、`dialog`、`friends`、`gamemode_switcher`、`hud`、`icon`、`notification`、`pause_menu`、`pending_invite`、`player_list`、`popup`、`realm_status`、`recipe_book`、`server_list`、`social_interactions`、`spectator`、`statistics`、`toast`、`tooltip`、`transferable_list`、`widget`、`world_list`，没有 `nether`、`end`、`overworld` 分组。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)。
- 维度描述文件提供的是世界渲染参数，不参与界面绘制。四份官方 JSON 的数值如下。来源：[客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar) 内 `data/minecraft/dimension_type/*.json`。

| 维度 | 键 | 数值 |
| --- | --- | --- |
| 主世界 | `minecraft:visual/sky_color` | `#78a7ff` |
| 主世界 | `minecraft:visual/fog_color` | `#c0d8ff` |
| 主世界 | `minecraft:visual/ambient_light_color` | `#0a0a0a` |
| 主世界 | `minecraft:visual/cloud_color` | `#ccffffff` |
| 主世界 | `ambient_light` | `0.0` |
| 下界 | `minecraft:visual/ambient_light_color` | `#302821` |
| 下界 | `minecraft:visual/sky_light_color` | `#7a7aff` |
| 下界 | `minecraft:visual/fog_start_distance` | `10.0` |
| 下界 | `minecraft:visual/fog_end_distance` | `96.0` |
| 下界 | `ambient_light` | `0.1` |
| 末地 | `minecraft:visual/fog_color` | `#181318` |
| 末地 | `minecraft:visual/ambient_light_color` | `#3f473f` |
| 末地 | `minecraft:visual/sky_light_color` | `#ac60cd` |
| 末地 | `minecraft:visual/sky_color` | `#000000` |
| 末地 | `ambient_light` | `0.25` |

### 官网样式表

- 官网样式表直接给出中性色板与功能色变量，数值如下。来源：[Minecraft 官网样式表](https://www.minecraft.net/webui/mc-components.min.css)。

| 变量 | 数值 | 用途标注 |
| --- | --- | --- |
| `--mc-core-rich-black` | `#000` | 最深黑 |
| `--mc-core-off-black` | `#171615` | 深色区块底色 |
| `--mc-core-grey-6` | `#262423` | 深灰 |
| `--mc-core-grey-5` | `#3d3938` | 次深灰 |
| `--mc-core-grey-4` | `#6b6562` | 中灰 |
| `--mc-core-grey-3` | `#aba09c` | 浅灰 |
| `--mc-core-grey-2` | `#d0c5c0` | 更浅灰 |
| `--mc-core-grey-1` | `#ede5e2` | 最浅灰 |
| `--mc-core-off-white` | `#fcf5f1` | 正文白 |
| `--mc-core-white` | `#fff` | 纯白 |
| `--mc-default-focus` | `#1157be` | 聚焦 |
| `--mc-default-caution` | `#e2b923` | 警示 |
| `--mc-default-warning` | `#ca3636` | 警告 |
| `--mc-default-warning-2` | `#ff605e` | 警告亮色 |
| `--mc-marketplace-gold-3` | `#ffc42b` | 市场金色 |
| `--mc-text-highlight-color` | `#c736ff` | 文字高亮 |

- 官网正文链接色是绿色。样式表原文为 `.MC_Theme_Vanilla a:not(.MC_Button,.MC_Link_Accent){color:var(--mc-vanilla-green-link-color,var(--mc-core-green-6));text-decoration:underline}`，其中 `--mc-vanilla-green-link-color: var(--mc-vanilla-green-3)` 等于 `#6cc349`，13 条规则使用该值；悬停色为 `--mc-core-white`。另有 `--link-color: var(--mc-core-green-1)`（`#a0e081`）用于 `MC_stripeC_options_link`。来源：[Minecraft 官网样式表](https://www.minecraft.net/webui/mc-components.min.css)。
- 官网色阶按产品线细分：`vanilla green-1` 到 `green-6` 为 `#a0e081`、`#86d562`、`#6cc349`、`#52a535`、`#3c8527`、`#2a641c`；`vanilla blue-1` 到 `blue-6` 为 `#5b9ffb`、`#3a87f4`、`#1e6eea`、`#0855db`、`#0040c8`、`#002fae`。来源：[Minecraft 官网样式表](https://www.minecraft.net/webui/mc-components.min.css)。
- `#6defff` 出现在两处作用域内：`.MC_videoBannerA_contentContainer_boxedOutline` 的 `--borderColor`（7 条规则使用该变量），以及 `[data-mc-ref=mc_tabShowcaseA].MC_Theme_Dungeons2` 内的 `--activeBackgroundColor: #175173`、`--inactiveBackgroundColor: #010d29`、`--activeBorderColor: #6defff`、`--inactiveBorderColor: #aba09c`（该作用域 22 条规则使用 `--activeBorderColor`）。两者都属于 Dungeons 2 产品线的强调样式。来源：[Minecraft 官网样式表](https://www.minecraft.net/webui/mc-components.min.css)。
- 官网用这些变量给区块上底色，样式表原文为 `.MC_Bg_Core__off-black{background-color:var(--mc-core-off-black)}` 与 `.MC_Bg_Core__Grey_6{background-color:var(--mc-core-grey-6)}`；首页 HTML 内 `MC_Bg_Core__off-black` 出现 7 次，`MC_Bg_Core__Grey_6` 出现 2 次。样式表内 `--mc-core-off-black` 出现 73 次、`--mc-core-grey-6` 出现 151 次、`--mc-core-grey-4` 出现 31 次、`--mc-core-off-white` 出现 29 次、`--mc-core-rich-black` 出现 172 次、`--mc-marketplace-gold-3` 出现 41 次。来源：[Minecraft 官网样式表](https://www.minecraft.net/webui/mc-components.min.css)、[Minecraft 官网首页](https://www.minecraft.net/en-us)。
- 官网没有跟随系统的深色切换。样式表内 `prefers-color-scheme` 出现 107 次，全部位于 `@media (forced-colors: active) and (prefers-color-scheme: dark)` 与同类 `light` 的组合查询中，用于强制颜色模式下的边框与颜色修正；`color-scheme` 同样出现 107 次，均在这些查询内。首页 HTML 内 `prefers-color-scheme`、`theme-dark`、`color-scheme` 均出现 0 次。来源：[Minecraft 官网样式表](https://www.minecraft.net/webui/mc-components.min.css)、[Minecraft 官网首页](https://www.minecraft.net/en-us)。
- 官网色板按产品线分组，组前缀为 `--mc-core-`、`--mc-vanilla-`、`--mc-marketplace-`、`--mc-dungeons2-`、`--mc-realms-`、`--mc-legends-`，没有按维度命名的分组。来源：[Minecraft 官网样式表](https://www.minecraft.net/webui/mc-components.min.css)。
- 官网主题由 Mojang 以 `@mojang/web-theme-bootstrap` 发布，包描述为 `Contains the theme used on minecraft.net based on Boostrap 4`（原文如此），说明文档写明该包包含 `SCSS files needed to generate your minecraft.net look and feel` 与 `Generic image assets used in several places, including an icon-set`。来源：[npm 包描述](https://registry.npmjs.org/@mojang/web-theme-bootstrap)。

### 官方文档

- JSON UI 的全局变量文件定义全局界面颜色，文档原文为 `The _global_variables.json file that defines global variables used across all UI screens in Minecraft.` 与 `Variable names must start with '$'. Colors are typically specified as [r, g, b] or [r, g, b, a] arrays with values between 0.0 and 1.0.`。来源：[JSON UI 全局变量](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/jsonuireference/examples/jsonuicomponents/ui_global_variables?view=minecraft-bedrock-stable)。
- 三个颜色变量给出默认值或示例：`$background_color` 默认值为 `not set`，示例为 `[0.2,0.2,0.2,0.8]`；`$button_text_color` 为 `[1,1,1]`；`$highlight_color` 为 `[1,0.84,0]`，换算为 `#FFD600`。来源：[JSON UI 全局变量](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/jsonuireference/examples/jsonuicomponents/ui_global_variables?view=minecraft-bedrock-stable)。
- 该页正文没有 AI 生成声明，页脚只有站点通用的 AI 说明链接；上述三个颜色是文档示例值，不是站点配色的直接依据，可信程度低于样式表与资源文件。来源：[JSON UI 全局变量](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/jsonuireference/examples/jsonuicomponents/ui_global_variables?view=minecraft-bedrock-stable)。
- 聊天格式代码只有名称没有数值，文档按编号列出 `§0 black` 到 `§f white` 共 16 个名称，另有 `§g gold`、`§h warm light gray`、`§i cool light gray`、`§j dark brown`。来源：[Raw Message JSON](https://learn.microsoft.com/en-my/minecraft/creator/reference/content/rawmessagejson?view=minecraft-bedrock-experimental)。
- 启动器内容接口只发布宣传资源。`news.json` 共 100 条，列表图片字段标注尺寸为 772x350，没有界面截图；`javaPatchNotes.json` 共 419 条补丁说明，图片为 540x540。来源：[启动器新闻内容](https://launchercontent.mojang.com/v2/news.json)、[Java 版补丁说明](https://launchercontent.mojang.com/v2/javaPatchNotes.json)。

### 取样方法与误差

- 取样对象为客户端文件内的 PNG 纹理。纹理为无损 PNG，解码后逐像素统计 ARGB 直方图，取出现次数最多的前若干个值；每个数值后括号内的像素数为该色在整张纹理中的计数。
- 取样点在整张纹理内，覆盖九宫格按钮的边缘与中心、容器面板的全部区域、提示框的半透明填充与边框、菜单遮罩的全部 256 个像素。按钮与面板的取样点同时包含描边像素，因此描边色与底色分别列出。
- 纹理取样的误差为 0。PNG 使用无损压缩，解码得到的每个通道值与发布值逐位相同；直方图按精确相等统计，不存在四舍五入。
- 半透明叠加后的最终颜色无法由单张纹理确定。菜单遮罩 `#40000000`、列表遮罩 `#70000000`、提示框 `#F0100010` 与快捷栏 `#BA272505` 都是叠加层，叠加结果取决于下层画面，本次没有计算叠加后的合成值。
- 官方截图取样本次没有执行。截图通常经过缩放与有损压缩，同一区域的相邻像素会有起伏，无法给出单一精确值；本文的色值全部来自无损纹理、样式表与文档。

## 二手来源提供的近似色值

以下内容全部属于二手资料，无法由官方页面证实。

- **聊天与文本颜色代码（Java 版 16 色）**：`#000000`、`#0000AA`、`#00AA00`、`#00AAAA`、`#AA0000`、`#AA00AA`、`#FFAA00`、`#AAAAAA`、`#555555`、`#5555FF`、`#55FF55`、`#55FFFF`、`#FF5555`、`#FF55FF`、`#FFFF55`、`#FFFFFF`，按 `§0` 到 `§f` 排列。来源：[Minecraft Wiki 颜色代码页](https://minecraft.wiki/w/Formatting_codes)，属于二手资料。
- **聊天与文本颜色代码（Bedrock 现行值）**：`§7` 为 `#C5C5C5`，`§9` 为 `#447FFF`，`§a` 为 `#54FF54`，`§b` 为 `#54FFFF`，`§c` 为 `#FF5454`，`§d` 为 `#FF54FF`，`§e` 为 `#FFFF54`，`§f` 为 `#FFFFFF`；另有 `§g` `#EFCE16`、`§h` `#D9CCB8`、`§i` `#A9B4B7`、`§j` `#8F727D`、`§m` `#EE222C`、`§n` `#C87363`、`§p` `#FFBF1E`、`§q` `#13A045`、`§s` `#5FECFF`、`§t` `#577BFF`、`§u` `#B66CDD`、`§v` `#FF6A00`、`§w` `#8BB3FF`。来源：[Minecraft Wiki 颜色代码页](https://minecraft.wiki/w/Formatting_codes)，属于二手资料。
- **聊天与文本颜色代码的版本变化**：该页历史段记录 `26.50 | Preview 26.50.24 | Changed the color of the blue formatting code from #5555FF to #447FFF`。来源：[Minecraft Wiki 颜色代码页](https://minecraft.wiki/w/Formatting_codes)，属于二手资料。
- **颜色代码的现状**：该页页首标注 `deprecated`，理由包含 `Ore UI does not support them`。来源：[Minecraft Wiki 颜色代码页](https://minecraft.wiki/w/Formatting_codes)，属于二手资料。
- **16 色与早期显示标准的对应关系**：该页 trivia 段说明 16 色与 1981 年 CGA 16 色顺序一致，只有 `§6` 不同，CGA 为 `#AA5500`。来源：[Minecraft Wiki 颜色代码页](https://minecraft.wiki/w/Formatting_codes)，属于二手资料。
- **启动器深色主题的梯度**：`#323233` 到 `#171714`、`#1f1f1e` 到 `#302d2d`、`#1f1f1e` 到 `#262423` 三组；页面原文为 `The launcher now has a new theme, featuring darker colors, and the color standardization has been improved.` 与 `The hexadecimal code of those colors are:`，并写明 `Currently, it is not possible to remove this theme.`。来源：[Minecraft Wiki 启动器 3.15.8 页](https://minecraft.wiki/w/Launcher_3.15.8)，属于二手资料。
- **启动器梯度与界面元素的对应关系**：该页没有标注三组梯度分别用于标题栏、侧边栏还是内容区，页面自身标注为待扩充条目。来源：[Minecraft Wiki 启动器 3.15.8 页](https://minecraft.wiki/w/Launcher_3.15.8)，属于二手资料。

## 最终色板

对比度按 WCAG 2.x 相对亮度公式计算，算法用 `#003A69` 对白色校验得到 11.61:1，与 `docs/research/tardis-palette.md` 的校验值一致。

站点采用的方案分三层：中性色板承担文字、边框与暖色强调；七个章节各配一个取自官方色板的强调色；页面底色压到接近黑色，并保留一点章节色相。

公共取值如下。

| CSS 变量 | 数值 | 依据 | 用途 |
| --- | --- | --- | --- |
| `--tardis-text` | `#fcf5f1` | 官网 `--mc-core-off-white` | 正文与标题 |
| `--tardis-text-dim` | `#aba09c` | 官网 `--mc-core-grey-3` | 说明文字与元信息 |
| `--tardis-line` | `#6b6562` | 官网 `--mc-core-grey-4` | 边框与分隔线 |
| `--tardis-lamp` | `#ffc42b` | 官网 `--mc-marketplace-gold-3` | 灯光圆点、徽标、章节状态与“译者注” |
| `--guide-accent-soft` | 各章强调色的 16% 透明度 | 由强调色派生 | 章节条目悬停底色 |

逐章取值如下，强调色全部来自官网样式表的现有变量。

| 页面 | 主题类 | 底色 | 强调色 | 强调色来源 | 强调色对底色 |
| --- | --- | --- | --- | --- | --- |
| 目录页、第 0 章、术语表 | `theme-deepslate` | `#0d1115` | `#6cc349` | `--mc-vanilla-green-3`，官网正文链接色 | 8.61:1 |
| 第 1 章 | `theme-grass` | `#0b120b` | `#86d562` | `--mc-core-green-2` | 10.59:1 |
| 第 2 章 | `theme-sky` | `#09121a` | `#5b9ffb` | `--mc-vanilla-blue-1` | 7.01:1 |
| 第 3 章 | `theme-nether` | `#170b08` | `#ff605e` | `--mc-default-warning-2` | 6.51:1 |
| 第 4 章 | `theme-blackstone` | `#140f0b` | `#e2b923` | `--mc-default-caution` | 10.15:1 |
| 第 5 章 | `theme-stronghold` | `#0c1013` | `#8089a2` | `--mc-vanilla-coldgrey-1` | 5.47:1 |
| 第 6 章 | `theme-end` | `#120c17` | `#c736ff` | `--mc-text-highlight-color` | 4.95:1 |

底色这批取值不是官方变量：数值落在官方中性黑附近，按维度加入极低饱和的色相，让相邻章节在整页上能被区分。官方没有按维度制作的界面配色，依据见「逐章差异的确定依据」一节。

### 实施后的对比度

数值按当前 `assets/site/site.css` 的主题块取值计算，覆盖 7 个主题中最差与最好的情况。

- 正文对底色：17.49:1 到 17.90:1。
- 次要文字对底色：7.40:1 到 7.57:1。
- 强调色对底色：4.95:1（末地）到 10.59:1（草地），全部高于 4.5:1。
- 暖色对底色：11.84:1 到 12.12:1。
- 边框对底色：3.29:1 到 3.37:1，达到 WCAG 1.4.11 非文本对比度的 3:1。

### 改造前主题块存在的问题

- 边框对比度：`--tardis-line` 对各自页面背景的对比度在 1.33:1（nether）到 1.72:1（stronghold）之间，低于 3:1。
- 暖色文字：nether 与 blackstone 的 `--tardis-lamp` 都是 `#a33a2b`，对背景为 2.86:1 与 2.84:1；该变量用于 `.tag`、`.chapter-state` 与“译者注”标签的短文字，低于正文所需的 4.5:1。
- 暖色角色不一致：sky 用绿色 `#7cbd6b`、stronghold 用灰色 `#8a9096`、其余五套用黄橙或砖红，同一变量在不同页面承担不同含义。

### 逐章差异的确定依据

- 官方界面资源只有一套共享控件纹理，按钮、容器、提示框、弹出面板在全部维度共用同一批文件，没有按维度分组的目录。
- 唯一按分类变化的界面底纹是 5 张成就背景图块，取值为 `#7F7F7F`、`#652828`、`#D5DA94`、`#E3DBB0`、`#966C4A`，对应的是成就分类，不构成维度界面配色。
- 维度描述文件的 `fog_color`、`sky_color`、`ambient_light_color` 属于世界渲染参数，不参与界面绘制。
- 官网色板按产品线分组为 `core`、`vanilla`、`marketplace`、`dungeons2`、`realms`、`legends`，没有按维度分组。
- 逐章差异因此只落在两处：强调色取官方色板里角色最接近的色阶，底色在主世界、草地、天空、下界、黑石、要塞、末地之间拉开一点色相，明度全部压到接近黑色。

`--tardis-ink` 在 `:root` 为 `#050a10`，主题块没有覆盖它，站点样式里也没有使用位置。

## CSS 变量清单

站点首页与 `docs` 页面不带主题类，`:root` 的 TARDIS 色板保持不变。以下取值写在 `assets/site/site.css` 第 483–555 行。

```css
body[class*="theme-"] { background: var(--tardis-bg); }

body.theme-deepslate {
  --tardis-bg: #0d1115;
  --tardis-line: #6b6562;
  --tardis-text: #fcf5f1;
  --tardis-text-dim: #aba09c;
  --tardis-ice: #6cc349;
  --tardis-lamp: #ffc42b;
  --guide-accent-soft: rgba(108, 195, 73, 0.16);
}
```

其余六个主题块把 `--tardis-bg`、`--tardis-ice`、`--guide-accent-soft` 换成上表对应取值。页面底色只取 `--tardis-bg`，顶部不叠光晕。`--tardis-blue` 与 `--tardis-blue-raised` 不出现在主题块里：MCSR 页面不使用 `.section-card`，这两个变量只由首页使用。

`assets/site/site.css` 里与换色板相关的硬编码颜色：

- 第 398 行，`.translator-note` 背景 `rgba(255, 196, 43, 0.07)`，与 `--tardis-lamp` 的 `#ffc42b` 一致。
- 第 125–126 行的 `.tag` 与第 145 行的 `.planned-card` 只用于首页，首页不带主题类，取值与 TARDIS 色板保持一致。

## 无法确认的事项

- **Java 版聊天背景的色值**：客户端资源内没有聊天背景纹理，底色由代码按设置绘制，`ascii.png` 只提供字形，没有可读取的填充色与 alpha 数值。
- **Java 版聊天颜色代码的官方数值**：官方文档只列出颜色名称，`§0` 到 `§f` 与 `§g` 到 `§j` 的十六进制值出现在 Minecraft Wiki 表格中，属于二手资料。
- **启动器深色主题的官方色值**：没有取得启动器安装包内的界面资源，官方页面与内容接口没有提供启动器界面截图；Minecraft Wiki 的三组梯度没有标注对应元素，且属于二手资料。
- **按维度区分的界面配色规范**：没有找到。官方界面资源没有维度分组，维度描述文件只包含世界渲染参数，官网色板按产品线分组。
- **官方截图取样的误差数值**：本次没有对官方截图取样。截图经过缩放与有损压缩，误差随压缩质量与缩放比例变化，缺少可用于计算的原始文件，无法给出具体误差。
- **minecraft.net 的夜间模式变量清单**：官网固定使用 core 深色色板，没有跟随系统的切换分支，不存在单独的一套夜间配色变量。

## 来源清单

官方站点与制作方资料：

- [Minecraft 官网样式表](https://www.minecraft.net/webui/mc-components.min.css)
- [Minecraft 官网首页](https://www.minecraft.net/en-us)
- [Java 版版本清单](https://piston-meta.mojang.com/mc/game/version_manifest_v2.json)
- [26.3 版本描述](https://piston-meta.mojang.com/v1/packages/5df1795e16eea19d75b923d66ecca9ce183353c5/26.3.json)
- [资源索引 34](https://piston-meta.mojang.com/v1/packages/917ff6d74b9f635c46bac0d28857206bbcc1ffe4/34.json)
- [Java 版客户端文件](https://piston-data.mojang.com/v1/objects/e877b6a07acd633fb3bb475002175cec036e7b87/client.jar)
- [1.16.1 客户端文件](https://piston-data.mojang.com/v1/objects/c9abbe8ee4fa490751ca70635340b7cf00db83ff/client.jar)
- [JSON UI 全局变量](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/jsonuireference/examples/jsonuicomponents/ui_global_variables?view=minecraft-bedrock-stable)
- [Raw Message JSON](https://learn.microsoft.com/en-my/minecraft/creator/reference/content/rawmessagejson?view=minecraft-bedrock-experimental)
- [启动器新闻内容](https://launchercontent.mojang.com/v2/news.json)
- [Java 版补丁说明](https://launchercontent.mojang.com/v2/javaPatchNotes.json)
- [@mojang/web-theme-bootstrap 包描述](https://registry.npmjs.org/@mojang/web-theme-bootstrap)

二手资料：

- [Minecraft Wiki 颜色代码页](https://minecraft.wiki/w/Formatting_codes)
- [Minecraft Wiki 启动器 3.15.8 页](https://minecraft.wiki/w/Launcher_3.15.8)

色彩换算与对比度：

- [WCAG 2.1 对比度最小值](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html)
- [WCAG 2.1 非文本对比度](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html)
