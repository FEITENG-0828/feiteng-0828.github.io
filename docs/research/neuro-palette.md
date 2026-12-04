# Neuro 分区配色研究

研究日期：2026-11-27

## 研究问题

`assets/site/site.css` 第 540 至 567 行是 `/* Neuro 分区 */` 段，`theme-neuro` 与 `theme-neuro-evil` 两套主题当前使用一组临时颜色。本次研究依据官方视觉素材重新取色，回答以下问题：

- 官方素材中是否存在可以直接引用的品牌颜色，分别对应 Neuro-sama 与 Evil Neuro。
- 频道头像、频道横幅、MV 封面、EP 封面、官方站点、Twitch 频道各自的实际用色是什么。
- 哪些颜色可以直接取样，哪些必须由取样值派生。
- 正文、次要文字、强调链接、四个标签颜色、边框在各自页面底色上的 WCAG 2.1 对比度。
- 首页像素心形图标的主色、高光、阴影取什么颜色。

需要的颜色类别：页面底色、边框、正文文字、次要文字、强调色、暖色灯光、悬停底色、四个作者标签色、心形图标三色。

## 资料读取情况

以下地址在 2026-11-27 完整读取，返回 HTTP 200。

| 地址 | 类型 | 返回大小 | 说明 |
| --- | --- | --- | --- |
| <https://vedal.ai/> | 官方站点 | 27539 字节 | 标题 "Neuro-sama & Evil Neuro — Official Site" |
| <https://neurosama.com/> | 官方站点 | 27539 字节 | 与 `vedal.ai` 返回同一份页面 |
| <https://vedal.ai/main.css?v=20260921-concert> | 官方样式表 | 31211 字节 | 品牌变量定义位置 |
| <https://www.youtube.com/@Neurosama> | 官方频道 | 1675368 字节 | 频道 ID `UCLHmLrj4pHHg3-iBJn_CqxA` |
| <https://www.youtube.com/channel/UCqp9uwrCBDdzfj4un7T15ZQ> | 音乐主题频道 | 993492 字节 | 标题 "Evil Neuro - 主題"，自动生成 |
| <https://www.youtube.com/watch?v=lgpth5ffujo> | EP 首播页 | 1405587 字节 | 简介给出两张 EP 与两个 Spotify 艺术家地址 |
| <https://neurosama.shop/> | 官方商店 | 64312 字节 | 站点名 "Neuro-sama Official Store" |
| <https://www.twitch.tv/vedal987> | 官方直播频道 | 237978 字节 | 头像与横幅元数据 |
| <https://zh.moegirl.org.cn/Neuro-sama> | 二手资料 | 完整页面 | 角色设定字段 |
| <https://itunes.apple.com/search?term=full_code+Neuro-sama&entity=album&limit=5&country=us> | 发行元数据 | 914 字节 | 取得专辑 ID 与封面地址 |
| <https://itunes.apple.com/search?term=do_not_reboot+Evil+Neuro&entity=album&limit=5&country=us> | 发行元数据 | 927 字节 | 取得专辑 ID 与封面地址 |

七张 MV 封面由 `https://i.ytimg.com/vi/<id>/maxresdefault.jpg` 下载，全部返回 200，尺寸均为 1280x720。频道头像、频道横幅、官方字标、官方立绘、演唱会主视觉、Twitch 头像、Twitch 横幅逐张下载，尺寸在第「图片清单」一节列出。

无法读取或没有取得的内容：

- **Twitch 频道面板**。频道页 `/about` 不内嵌面板数据；使用 Twitch 网页端公开的 GraphQL 接口查询 `user.panels` 时，返回 10 个面板 ID，但 `Panel` 类型只接受 `id` 字段，`imageURL`、`linkURL`、`title`、`description` 全部返回 "Cannot query field ... on type Panel"。面板图片地址没有取得。
- **Spotify 艺术家页**。两个 ID 的页面都只返回 Web Player 外壳，文件同为 189716 字节，标题为 "Spotify – Web Player"，没有艺术家元数据。
- **Apple Music 专辑页**。`music.apple.com/us/album/...` 重定向到通用播放器页面，文件 2112033 字节，没有专辑标题与封面元数据。封面改由 iTunes Search API 返回的图床地址取得。
- **Twitch 横幅的大尺寸版本**。`profile_banner-1920.jpeg`、`-1200`、`-600` 三种尺寸返回 302 或占位图，只有 `-480` 版本有效，尺寸 724x480。
- **namu.wiki**。返回 403，页面标题为 "Just a moment..."，属于 Cloudflare 拦截。
- **Fandom**。返回 403，页面标题同为 "Just a moment..."，没有取得正文。
- **X（Twitter）**。没有读取，本文件不引用任何推文内容。
- **Evil Neuro 独立官方频道**。`@EvilNeuro` 属于一位名为 "Basil ♡" 的创作者，`@EvilNeuro_` 返回 404。官方站点只链接一个主频道 `UCLHmLrj4pHHg3-iBJn_CqxA`（Neuro-sama 官方频道）与一个剪辑频道 `@OfficialNeurosamaClips`，没有 Evil Neuro 独立频道的链接。没有找到 Evil Neuro 独立运营的 YouTube 频道。

读取日期均为 2026-11-27。

## 官方素材可以确认的事实

### 官方站点的样式变量

官方站点样式表在 `:root` 内定义了以下变量。这是本次研究中最直接的一手颜色来源。

| 变量 | 色值 | 样式表内的用途 |
| --- | --- | --- |
| `--neuro-pink` | `#F2A5B6` | 正文链接颜色、3 像素聚焦外框、标题、卡片悬停强调、渐变起点 |
| `--neuro-mauve` | `#8B4567` | 引用块左侧 3 像素边框 |
| `--evil-coral` | `#E8636B` | Evil 区块悬停边框、渐变终点、图标颜色 |
| `--evil-red` | `#C0392B` | 仅定义，样式表内没有使用位置 |
| `--bg` | `#0e0c10` | 页面底色 |
| `--surface` | `#15131a` | 卡片与区块底色 |
| `--surface-hover` | `#1e1b24` | 悬停底色 |
| `--border` | `#2a2630` | 分隔线与卡片边框 |
| `--text` | `#f0ece8` | 正文文字 |
| `--text-muted` | `#8a8490` | 次要文字 |

官方站点自身的对比度：`--text` 对 `--bg` 为 16.56:1，`--text-muted` 对 `--bg` 为 5.36:1，`--border` 对 `--bg` 为 1.31:1。边框这一项低于 3:1，本站的边框要求更严格，因此不能直接照搬 `--border`。

### 官方字标的平涂色

两张官方字标是透明背景 PNG，字标内部为平涂色，同一区域内单一颜色的占比在 57% 至 100% 之间，取样误差为 0。

- Neuro-sama 字标主字 `NEURO` 为 `#ff8ab6`，占取样区域 99.3%。
- Neuro-sama 字标内的爱心为 `#deb8f1`，占 90.6%。
- Neuro-sama 字标 `SAMA` 为 `#feecf4`，双斜线为 `#f8e0c7`，光标为 `#cdf9fc`。
- Evil Neuro 字标主字 `EVIL` 为 `#ff667c`，占 73.9%。
- Evil Neuro 字标双斜线为 `#f8b2ad`，`NEURO` 为纯 `#ffffff`，碎心花朵为 `#f8b2ad`。
- 官方商店页面的主题色也是 `#ff8ab6`，辅助色为 `#f8e0c7` 与 `#de005b`，与字标粉色互相印证。

### 频道素材

- Neuro-sama 官方频道头像为 900x900。画面为带水手领与青绿色领结的插画，背景由霓虹蓝、紫色与黄色色块组成，四周有粉色心形描边。背景蓝为 `#1e27d6`，可见虹膜为 `#1c5e99`。
- 频道横幅为 2560x424。左半是粉色底 `#f5938a`，右半是暗红底 `#804851`，中部是官方字标，左右分别是 Neuro 与 Evil 的立绘。横幅文字写明 "STREAMS ON TWITCH @ /VEDAL987"，并列出手柄 `@NEUROSAMAAI` 与 `@EVILNEUROAI`。
- 本次没有找到 Evil Neuro 独立运营的官方频道。YouTube 上存在自动生成的 "Evil Neuro - Topic" 频道 `UCqp9uwrCBDdzfj4un7T15ZQ`，头像就是 `do_not_reboot` 的封面，属于发行流程产生的频道。

### EP 封面

- 首播视频标题为 "LIVE EP PREMIERE: full_code & do_not_reboot"，时长 2960 秒。简介写明两张 EP 于 11 月 16 日上架，并给出 Neuro-sama 的 Spotify ID `7qFU02MvlE8O38L6ykvG3e` 与 Evil Neuro 的 Spotify ID `3SixZhoZPawYUPyqZSdyrh`。
- iTunes 元数据：`full_code - EP`，5 首曲目，发行日期 2026-11-16，版权 `℗ 2026 Vedal AI`；`do_not_reboot - EP`，5 首曲目，同日发行，同一版权方。
- 两张封面均为 3000x3000。`full_code` 是深蓝黑星空背景配暖色人物光，`do_not_reboot` 是深藏青背景配暖红人物光。两张封面都没有标题文字。
- 首播画面左下与右下分别叠加了 `FULL CODE` 与 `PATTERN RECOGNITION` 的白色标题，白色笔画取样为 `#e6ecf5` 与 `#e9eaf2`。

### 直播频道

- Twitch 频道 `vedal987` 的头像与 YouTube 频道头像一致，为同一张 900x900 插画的 300x300 版本。
- Twitch 横幅为 724x480，官方插画，画面是 Evil 与多只玩偶漂浮在深紫色星空背景前。

### 官方商店

- 官方商店以 `#ff8ab6` 为主色，`#f8e0c7` 为浅色，`#de005b` 为深色强调。
- 商店页面没有文字形式的品牌色说明，颜色只出现在样式表与主题配置中。

### 二手资料提供的设定

以下内容来自萌娘百科，属于二手资料。

- Neuro-sama：瞳色蓝，发色棕，Emoji 为 💜。
- Evil Neuro：瞳色红，发色棕，Emoji 为 💔。
- Evil Neuro 的 V3 模型头发更深、缎带与蝴蝶结为深红色、发卡改为碎心造型、肤色为白色。

## 图片清单

共下载 21 张官方图片，其中 15 张参与区域取样，16 张参与整图量化。全部文件位于 `_dsh_tmp/neuro-palette/`，获取日期均为 2026-11-27。

| 文件 | 来源 | 尺寸 | 字节 |
| --- | --- | --- | --- |
| `mv-life.jpg` | <https://i.ytimg.com/vi/MDc1mjrIsPM/maxresdefault.jpg> | 1280x720 | 109088 |
| `mv-boom.jpg` | <https://i.ytimg.com/vi/8Nt9YPnYyjs/maxresdefault.jpg> | 1280x720 | 104158 |
| `mv-never.jpg` | <https://i.ytimg.com/vi/CKCgoEGiUEg/maxresdefault.jpg> | 1280x720 | 181665 |
| `mv-colorful-array.jpg` | <https://i.ytimg.com/vi/FNfGw1wrKtU/maxresdefault.jpg> | 1280x720 | 149635 |
| `mv-pattern-recognition.jpg` | <https://i.ytimg.com/vi/xWDfREk0ZLs/maxresdefault.jpg> | 1280x720 | 144096 |
| `mv-neurotoxin.jpg` | <https://i.ytimg.com/vi/qF232RR-NvM/maxresdefault.jpg> | 1280x720 | 201768 |
| `mv-ep-premiere.jpg` | <https://i.ytimg.com/vi/lgpth5ffujo/maxresdefault.jpg> | 1280x720 | 123344 |
| `cover-full_code.jpg` | <https://is1-ssl.mzstatic.com/image/thumb/Music221/v4/a3/97/fd/a397fd72-9105-b764-ea1b-740a967c819f/artwork.jpg/3000x3000bb.jpg> | 3000x3000 | 1639104 |
| `cover-do_not_reboot.jpg` | <https://is1-ssl.mzstatic.com/image/thumb/Music211/v4/89/58/79/89587917-e96e-3558-6dce-32fa2f357d67/artwork.jpg/3000x3000bb.jpg> | 3000x3000 | 1572706 |
| `channel-avatar-neurosama.jpg` | <https://yt3.googleusercontent.com/VsXeCJuSsG3X0sEGzydlHe90mdK8A2-7nhDssAcdxLhMV5CLPHSj9YNnPTa2pR5EZbIciBrMEQ=s900-c-k-c0x00ffffff-no-rj> | 900x900 | 237406 |
| `banner-neurosama.jpg` | <https://yt3.googleusercontent.com/E-ToTU8Oo6EDwUzzwcdVjSjZcd-CQo93HURLWpW6eAl3RShb1HVMhABefiCbUIFmVGZNSKpB_w=w2560-fcrop64=1,00005a57ffffa5a8-k-c0xffffffff-no-nd-rj> | 2560x424 | 170811 |
| `logo-neuro-sama.png` | <https://vedal.ai/img/logo-neuro-sama/simple/PNG/full/colored.png> | 1421x569 | 49148 |
| `logo-evil-neuro.png` | <https://vedal.ai/img/logo-evil-neuro/evil-simple.png> | 1108x603 | 40210 |
| `render-neuro-smug.png` | <https://vedal.ai/img/models/neuro-smug-look-left.png> | 2560x1377 | 888960 |
| `render-evil-smug.png` | <https://vedal.ai/img/models/evil-smug-look-right.png> | 2560x1377 | 894987 |
| `render-neuro-happy.png` | <https://vedal.ai/img/models/neuro-happy-look-left.png> | 2560x1377 | 922671 |
| `render-evil-happy.png` | <https://vedal.ai/img/models/evil-happy-look-right.png> | 2560x1377 | 922014 |
| `concert-key-art.webp` | <https://vedal.ai/img/concert-key-art-1280.webp> | 1280x720 | 159834 |
| `evil-topic-avatar.jpg` | <https://yt3.googleusercontent.com/co-eGG9Sg7P2ooE5zsaBJMvQfmqTinrB7iJQ43Kvua0v-hiiQQS4Q8KJyHI5JL8mBB2B8SyC-Q=s900-c-k-c0x00ffffff-no-rj> | 900x900 | 207344 |
| `twitch-profile.png` | <https://static-cdn.jtvnw.net/jtv_user_pictures/dd956f46-3776-4dfd-8bc3-e4f74c5ede67-profile_image-300x300.png> | 300x300 | 151875 |
| `twitch-banner-480.jpg` | <https://static-cdn.jtvnw.net/jtv_user_pictures/c666a7fa-d59f-46d7-90d1-e9d4ab27593a-profile_banner-480.jpeg> | 724x480 | 118376 |

## 取样步骤

1. 用 Pillow 12.3.0 打开原图，先对整张图片做 8 色中位切分量化，记录主色与占比。
2. 对区域取样，记录区域均色、区域中位色与区域前 4 个量化色。区域坐标以原图像素为单位，白底或透明底 PNG 先合成到白底再取色。
3. 眼睛、发结、描边、标题一类面积很小的特征，改用色相掩膜取样：先按 HSV 范围筛选像素，再取命中像素的中位色，同时记录命中数量与外接矩形。这样可以避免区域中位色被皮肤、头发或背景稀释。
4. 每个区域裁出图片存到 `_dsh_tmp/neuro-palette/samples/` 与 `samples2/`，再用 `read_image` 逐格查看，确认区域画的是眼睛、发结、字标还是背景。只有画面内容与区域名称一致的取样才写入色值表。
5. 对比度按 WCAG 2.1 相对亮度公式计算，`(L1 + 0.05) / (L2 + 0.05)`，sRGB 分量先转线性。用 `#003a69` 对白色做校验，结果为 11.61:1，与 `docs/research/tardis-palette.md` 的校验值一致。

取样误差的来源：

- 七张 MV 封面是 1280x720 的 JPEG，来自视频帧，存在色度抽样与压缩噪声；同一区域不同位置的通道值起伏约 2 至 8。
- 两张 EP 封面是 3000x3000 的 JPEG，人物区域有渐变与发光，中位色偏向暗部。
- 两张字标是 PNG 平涂色，取样误差为 0。
- 官方立绘是带透明通道的 PNG，发丝与描边存在抗锯齿过渡色。
- 以上数值都不是官方公布的标准色号，只能视为官方图片在 sRGB 下的实测近似值。

### 整图主色

对 16 张图片做 8 色中位切分量化，表中列出占比最高的 3 个颜色。字标与立绘是透明背景 PNG，统计时排除 alpha ≤ 200 的像素，占比按不透明像素计算。完整数据见 `_dsh_tmp/neuro-palette/whole.json`。

| 图片 | 主色 1 | 主色 2 | 主色 3 |
| --- | --- | --- | --- |
| `banner-neurosama.jpg` | `#f5938a` 29.0% | `#6f3d46` 24.0% | `#45242c` 15.0% |
| `channel-avatar-neurosama.jpg` | `#fcf5d7` 18.4% | `#ef9895` 16.8% | `#fcd8bf` 13.7% |
| `logo-neuro-sama.png` | `#ff8ab6` 59.8% | `#feecf4` 25.9% | `#deb8f1` 6.6% |
| `logo-evil-neuro.png` | `#ffffff` 40.7% | `#ff667c` 37.6% | `#f8b2ad` 19.2% |
| `cover-full_code.jpg` | `#fef2e6` 15.8% | `#654451` 14.7% | `#6b6888` 14.1% |
| `cover-do_not_reboot.jpg` | `#a6625f` 21.6% | `#191b27` 13.2% | `#443946` 13.0% |
| `mv-life.jpg` | `#eef3f3` 19.7% | `#ca9e88` 18.9% | `#71bcf0` 14.6% |
| `mv-boom.jpg` | `#260104` 18.0% | `#000000` 15.7% | `#5f1a1a` 15.1% |
| `mv-never.jpg` | `#657e8b` 18.6% | `#39444b` 13.2% | `#566775` 12.3% |
| `mv-colorful-array.jpg` | `#deb693` 22.4% | `#fbe9cf` 20.2% | `#cdb07e` 15.2% |
| `mv-pattern-recognition.jpg` | `#c5b8ce` 23.0% | `#aba0c5` 15.8% | `#c13243` 13.7% |
| `mv-neurotoxin.jpg` | `#876468` 14.4% | `#432f37` 13.1% | `#361118` 12.7% |
| `mv-ep-premiere.jpg` | `#433649` 13.6% | `#151825` 13.5% | `#241c2b` 13.4% |
| `render-neuro-smug.png` | `#d3b29b` 25.2% | `#fce7d0` 18.9% | `#fbe2cd` 16.2% |
| `render-evil-smug.png` | `#a77f75` 25.4% | `#3d3b3a` 19.8% | `#9c756c` 11.9% |
| `concert-key-art.webp` | `#a986a4` 15.5% | `#492958` 14.9% | `#301f39` 13.8% |

## 取样色值

「掩膜」表示按色相筛选后统计的像素集合，坐标栏给出外接矩形。

| 图片 | 取样区域 | 坐标（原图像素） | 区域尺寸（掩膜为命中像素数） | 色值 | 用途 |
| --- | --- | --- | --- | --- | --- |
| `logo-neuro-sama.png` | 主字 NEURO 粉色笔画 | (80,90)-(220,230) | 140x140 | `#ff8ab6` | `--neuro-pink`、心形主色 |
| `logo-neuro-sama.png` | 紫色爱心 | (40,390)-(190,530) | 150x140 | `#deb8f1` | `--neuro-violet` |
| `logo-neuro-sama.png` | SAMA 米白笔画 | (690,390)-(830,520) | 140x130 | `#feecf4` | 正文颜色的取样依据 |
| `logo-neuro-sama.png` | 双斜线沙色 | (300,390)-(470,530) | 170x140 | `#f8e0c7` | `--tardis-lamp` |
| `logo-evil-neuro.png` | EVIL 珊瑚红笔画 | (340,60)-(500,210) | 160x150 | `#ff667c` | `--neuro-crimson` |
| `logo-evil-neuro.png` | 双斜线浅珊瑚 | (25,70)-(130,220) | 105x150 | `#f8b2ad` | 浅色参照 |
| `logo-evil-neuro.png` | NEURO 白色笔画 | (600,390)-(760,520) | 160x130 | `#ffffff` | 正文颜色的取样依据 |
| `banner-neurosama.jpg` | 左半粉色底 | (60,300)-(300,405) | 240x105 | `#f5938a` | 页面底色色相参照 |
| `banner-neurosama.jpg` | 右半暗红底 | (2330,300)-(2540,410) | 210x110 | `#804851` | Evil 页面底色色相参照 |
| `channel-avatar-neurosama.jpg` | 蓝色背景（掩膜） | (0,0)-(250,300) | 命中 11102 像素 | `#1e27d6` | 高饱和背景参照 |
| `channel-avatar-neurosama.jpg` | 虹膜（掩膜） | (317,298)-(399,389) | 命中 3670 像素 | `#1c5e99` | Neuro 蓝瞳参照 |
| `cover-full_code.jpg` | 右上深色底（掩膜） | (2800,1550)-(2990,1820) | 命中 50558 像素 | `#273042` | 深色底色参照 |
| `cover-full_code.jpg` | 蓝色虹膜（掩膜） | (1591,1077)-(1712,1223) | 命中 4784 像素 | `#515e87` | 蓝瞳参照 |
| `cover-full_code.jpg` | 发结与暗部区域（掩膜） | (700,600)-(1100,1000) | 命中 101574 像素 | `#5e2635` | 暗红参照 |
| `cover-full_code.jpg` | 米白外套 | (650,1900)-(780,2050) | 130x150 | `#fcd5dc` | 浅色参照 |
| `cover-do_not_reboot.jpg` | 右上深色底 | (2700,100)-(2950,320) | 250x220 | `#0f1420` | 深色底色参照 |
| `cover-do_not_reboot.jpg` | 红色虹膜（掩膜） | (1250,1250)-(1549,1483) | 命中 4088 像素 | `#633136` | Evil 红瞳参照 |
| `mv-life.jpg` | 左上天空 | (30,30)-(130,130) | 100x100 | `#5db6fb` | 未采用 |
| `mv-life.jpg` | 头发高光 | (560,190)-(660,270) | 100x80 | `#dfa48e` | 发色高光参照 |
| `mv-life.jpg` | 发结（掩膜） | (250,80)-(420,280) | 命中 7851 像素 | `#b4294f` | 红色参照 |
| `mv-life.jpg` | 蓝色虹膜（掩膜） | (430,250)-(620,380) | 命中 904 像素 | `#5a7f96` | 蓝瞳参照 |
| `mv-life.jpg` | 绿色玩偶（掩膜） | (280,470)-(620,720) | 命中 54317 像素 | `#54905d` | `--neuro-green` 的派生源 |
| `mv-boom.jpg` | 深红背景 | (40,600)-(170,700) | 130x100 | `#000000` | 深色参照 |
| `mv-boom.jpg` | 红色虹膜亮部（掩膜） | (480,180)-(650,320) | 命中 1278 像素 | `#c61820` | Evil 红色参照 |
| `mv-boom.jpg` | 标题笔画 | (45,150)-(120,300) | 75x150 | `#dd8c6c` | 暖色参照 |
| `mv-boom.jpg` | 头发 | (300,80)-(450,180) | 150x100 | `#5f0910` | 暗红发色参照 |
| `mv-colorful-array.jpg` | 领结（掩膜） | (500,500)-(750,680) | 命中 19916 像素 | `#a3f0e0` | 薄荷绿参照 |
| `mv-pattern-recognition.jpg` | 右上天空 | (1100,60)-(1250,170) | 150x110 | `#bea5c6` | 紫色参照 |
| `mv-pattern-recognition.jpg` | 标题笔画（掩膜） | (440,420)-(1150,660) | 命中 28984 像素 | `#fff88b` | 黄色参照 |
| `mv-pattern-recognition.jpg` | 发结（掩膜） | (230,150)-(340,290) | 命中 4084 像素 | `#ff0030` | 高饱和红参照 |
| `mv-neurotoxin.jpg` | 背景 | (30,600)-(150,700) | 120x100 | `#35090d` | Evil 底色参照 |
| `mv-neurotoxin.jpg` | 虹膜（掩膜） | (400,280)-(560,400) | 命中 10708 像素 | `#792541` | 洋红参照 |
| `mv-ep-premiere.jpg` | 中部背景 | (600,40)-(700,140) | 100x100 | `#171d2d` | 深色参照 |
| `mv-ep-premiere.jpg` | 青色能量（掩膜） | (0,0)-(520,400) | 命中 24316 像素 | `#80f7f6` | 青色参照 |
| `mv-ep-premiere.jpg` | 标题笔画（掩膜） | (40,590)-(290,675) | 命中 3057 像素 | `#e6ecf5` | 标题白参照 |
| `render-neuro-smug.png` | 头发 | (1250,300)-(1450,450) | 200x150 | `#d2b29a` | 发色参照 |
| `render-neuro-smug.png` | 发结 | (1500,430)-(1560,500) | 60x70 | `#bf315f` | 心形阴影 |
| `render-evil-smug.png` | 虹膜（掩膜） | (1100,550)-(1350,730) | 命中 1453 像素 | `#4b0a18` | Evil 红瞳参照 |
| `render-evil-smug.png` | 外套（掩膜） | (1150,1000)-(1500,1250) | 命中 68844 像素 | `#3d3c3b` | 炭灰参照 |
| `concert-key-art.webp` | 舞台紫色（掩膜） | (0,0)-(320,260) | 命中 44224 像素 | `#583371` | 紫色底参照 |
| `concert-key-art.webp` | NEURO 标题粉 | (560,80)-(640,140) | 80x60 | `#eeb9ba` | 粉色参照 |

## 对比度计算

目标值：正文 ≥ 7:1，次要文字与强调链接 ≥ 4.5:1，边框与焦点 ≥ 3:1。

| 前景 | 背景 | 对比度 | 目标 | 结果 |
| --- | --- | --- | --- | --- |
| `#f8eef6` 正文（Neuro） | `#140e18` | 16.78:1 | ≥ 7 | 达标 |
| `#ad9ab4` 次要文字（Neuro） | `#140e18` | 7.29:1 | ≥ 4.5 | 达标 |
| `#ff8ab6` 链接（Neuro） | `#140e18` | 8.65:1 | ≥ 4.5 | 达标 |
| `#7a5c84` 边框（Neuro） | `#140e18` | 3.34:1 | ≥ 3 | 达标 |
| `#ff8ab6` 焦点环（Neuro） | `#140e18` | 8.65:1 | ≥ 3 | 达标 |
| `#f8eef6` 正文（Neuro） | `#351f2e` 悬停底色 | 13.38:1 | ≥ 7 | 达标 |
| `#ad9ab4` 次要文字（Neuro） | `#351f2e` 悬停底色 | 5.81:1 | ≥ 4.5 | 达标 |
| `#f7eceb` 正文（Evil） | `#150c10` | 16.62:1 | ≥ 7 | 达标 |
| `#b49ba0` 次要文字（Evil） | `#150c10` | 7.45:1 | ≥ 4.5 | 达标 |
| `#ff667c` 链接（Evil） | `#150c10` | 6.82:1 | ≥ 4.5 | 达标 |
| `#8a555f` 边框（Evil） | `#150c10` | 3.25:1 | ≥ 3 | 达标 |
| `#ff667c` 焦点环（Evil） | `#150c10` | 6.82:1 | ≥ 3 | 达标 |
| `#f7eceb` 正文（Evil） | `#36191f` 悬停底色 | 13.80:1 | ≥ 7 | 达标 |
| `#b49ba0` 次要文字（Evil） | `#36191f` 悬停底色 | 6.18:1 | ≥ 4.5 | 达标 |
| `#ff8ab6` 粉色标签 | `#140e18` | 8.65:1 | ≥ 4.5 | 达标 |
| `#ff8ab6` 粉色标签 | `#150c10` | 8.76:1 | ≥ 4.5 | 达标 |
| `#ff667c` 绯红标签 | `#140e18` | 6.73:1 | ≥ 4.5 | 达标 |
| `#ff667c` 绯红标签 | `#150c10` | 6.82:1 | ≥ 4.5 | 达标 |
| `#deb8f1` 紫色标签 | `#140e18` | 11.06:1 | ≥ 4.5 | 达标 |
| `#deb8f1` 紫色标签 | `#150c10` | 11.20:1 | ≥ 4.5 | 达标 |
| `#86d49a` 绿色标签 | `#140e18` | 10.76:1 | ≥ 4.5 | 达标 |
| `#86d49a` 绿色标签 | `#150c10` | 10.90:1 | ≥ 4.5 | 达标 |
| `#ffd1e2` 心形高光 | `#ff8ab6` 心形主色 | 1.62:1 | 不适用 | 装饰性明暗 |
| `#bf315f` 心形阴影 | `#ff8ab6` 心形主色 | 2.50:1 | 不适用 | 装饰性明暗 |
| `#003a69` 校验色 | `#ffffff` | 11.61:1 | 校验 | 与既有文档一致 |

心形内部的高光与阴影用于表现像素体积，不承担文字或控件识别功能，不适用 1.4.11 的 3:1 要求。

## 建议变量

### theme-neuro

| 变量 | 建议值 | 来源 | 用途 | 对底色 |
| --- | --- | --- | --- | --- |
| `--tardis-bg` | `#140e18` | 以官方 `--bg #0e0c10` 的明度为基准，加入低饱和紫色相，得到色相 276°、明度 7.5% | 页面底色 | — |
| `--tardis-line` | `#7a5c84` | 色相 285°、明度 43.9% 的提亮线条 | 边框、分隔线 | 3.34:1 |
| `--tardis-text` | `#f8eef6` | 由字标米白 `#feecf4` 降低饱和度到 41.7%，色相向 312° 偏移，明度 95.3% | 正文与标题 | 16.78:1 |
| `--tardis-text-dim` | `#ad9ab4` | 由正文颜色降低明度到 65.5%，色相 284° | 说明文字与元信息 | 7.29:1 |
| `--tardis-ice` | `#ff8ab6` | 字标主字取样值，未调整 | 链接、聚焦环、强调 | 8.65:1 |
| `--tardis-lamp` | `#f8e0c7` | 字标双斜线取样值，未调整 | 顶灯圆点、标签、暖色强调 | 14.90:1 |
| `--guide-accent-soft` | `rgba(255, 138, 182, 0.14)` | 由 `--tardis-ice` 加 14% 透明度 | 歌曲条目悬停底色、注释底色 | 合成后 `#351f2e` |

### theme-neuro-evil

| 变量 | 建议值 | 来源 | 用途 | 对底色 |
| --- | --- | --- | --- | --- |
| `--tardis-bg` | `#150c10` | 取 `Neurotoxin` 封面底色 `#35090d`，明度压到 6.5%，饱和度降到 27.3%，色相 333° | 页面底色 | — |
| `--tardis-line` | `#8a555f` | 色相 349°、明度 43.7% 的提亮线条 | 边框、分隔线 | 3.25:1 |
| `--tardis-text` | `#f7eceb` | 由字标白色与官方 `--text #f0ece8` 调向暖白，色相 5°、明度 94.5% | 正文与标题 | 16.62:1 |
| `--tardis-text-dim` | `#b49ba0` | 由正文颜色降低明度到 65.7%，色相 348° | 说明文字与元信息 | 7.45:1 |
| `--tardis-ice` | `#ff667c` | 字标主字取样值，未调整 | 链接、聚焦环、强调 | 6.82:1 |
| `--tardis-lamp` | `#f8e0c7` | 两张字标共有的沙色取样值 | 顶灯圆点、标签、暖色强调 | 15.09:1 |
| `--guide-accent-soft` | `rgba(255, 102, 124, 0.14)` | 由 `--tardis-ice` 加 14% 透明度 | 歌曲条目悬停底色、注释底色 | 合成后 `#36191f` |

### 作者标签色

四个标签色由两套主题共用，变量定义在 `body.theme-neuro, body.theme-neuro-evil` 块内。

| 变量 | 建议值 | 来源 | 对 `#140e18` | 对 `#150c10` |
| --- | --- | --- | --- | --- |
| `--neuro-pink` | `#ff8ab6` | Neuro-sama 字标主字取样值 | 8.65:1 | 8.76:1 |
| `--neuro-crimson` | `#ff667c` | Evil Neuro 字标主字取样值 | 6.73:1 | 6.82:1 |
| `--neuro-violet` | `#deb8f1` | Neuro-sama 字标爱心取样值 | 11.06:1 | 11.20:1 |
| `--neuro-green` | `#86d49a` | 由 `LIFE` 封面绿色玩偶 `#54905d` 派生：色相 129° 移到 136°，明度 44.7% 提到 67.3%，饱和度 26.3% 提到 47.1% | 10.76:1 | 10.90:1 |

`--neuro-green` 是唯一没有直接品牌来源的标签色。本次读取的官方素材里，绿色只出现在 `LIFE` 封面的玩偶、`Colorful Array` 封面的草地与领结、以及 Neuro 衣服上的乌龟胸针，其中玩偶与乌龟胸针同 Vedal 的乌龟形象相关，草地与领结只是画面配色。派生时保留绿色相，提高明度与饱和度，使深色页面上的小号标签文字达到 4.5:1。

### 首页心形图标

| 位置 | 建议值 | 来源 |
| --- | --- | --- |
| 主色 | `#ff8ab6` | Neuro-sama 字标主字取样值 |
| 高光 | `#ffd1e2` | 字标粉色笔画边缘的浅色像素，占该区域 0.2%；与主色同色相，明度 91% |
| 阴影 | `#bf315f` | 官方立绘发结取样值，明度 47.1% |

### 可以写入样式表的取值

```css
body.theme-neuro {
  --tardis-bg: #140e18;
  --tardis-line: #7a5c84;
  --tardis-text: #f8eef6;
  --tardis-text-dim: #ad9ab4;
  --tardis-ice: #ff8ab6;
  --tardis-lamp: #f8e0c7;
  --guide-accent-soft: rgba(255, 138, 182, 0.14);
}

body.theme-neuro-evil {
  --tardis-bg: #150c10;
  --tardis-line: #8a555f;
  --tardis-text: #f7eceb;
  --tardis-text-dim: #b49ba0;
  --tardis-ice: #ff667c;
  --tardis-lamp: #f8e0c7;
  --guide-accent-soft: rgba(255, 102, 124, 0.14);
}

body.theme-neuro,
body.theme-neuro-evil {
  --neuro-pink: #ff8ab6;
  --neuro-crimson: #ff667c;
  --neuro-violet: #deb8f1;
  --neuro-green: #86d49a;
}
```

`--tardis-blue` 与 `--tardis-blue-raised` 不出现在主题块里，Neuro 页面不使用 `.section-card`，这两个变量只由首页使用。`--tardis-ink` 保持 `:root` 取值，样式表内没有使用位置。

### 需要同步修改的硬编码颜色

以下位置没有引用变量，修改标签色与心形图标时必须一并处理。

- `assets/site/site.css` 第 675 行 `rgba(255, 143, 216, 0.5)`、第 680 行 `rgba(255, 92, 122, 0.5)`、第 685 行 `rgba(199, 164, 255, 0.5)`、第 690 行 `rgba(127, 216, 176, 0.5)`，分别是四个作者标签的描边色，需要换成 `rgba(255, 138, 182, 0.5)`、`rgba(255, 102, 124, 0.5)`、`rgba(222, 184, 241, 0.5)`、`rgba(134, 212, 154, 0.5)`。
- `index.html` 第 23 至 30 行的心形图标使用 `fill="#ff8fd8"`、`fill="#ffd6f2"`、`fill="#c2479f"`，需要换成 `#ff8ab6`、`#ffd1e2`、`#bf315f`。

## 当前配色的差异

按 WCAG 计算，当前两套主题的正文、次要文字、强调色与四个标签色都达到目标；未达标的是边框，Neuro 为 1.59:1，Evil 为 1.56:1，低于 3:1。本次更换颜色的主要依据是品牌一致性，边框提亮是唯一由可访问性要求直接推动的改动。

| 项目 | 当前 | 建议 | 说明 |
| --- | --- | --- | --- |
| Neuro 页面底色 | `#120a1a` | `#140e18` | 当前紫色偏重，向官方中性深色靠近，保留少量紫 |
| Evil 页面底色 | `#120a10` | `#150c10` | 当前偏紫红，改为 `Neurotoxin` 封面的深红色相 |
| Neuro 边框 | `#432c52` | `#7a5c84` | 对比度从 1.59:1 提到 3.34:1 |
| Evil 边框 | `#4a2a36` | `#8a555f` | 对比度从 1.56:1 提到 3.25:1 |
| Neuro 正文 | `#fdf1fb` | `#f8eef6` | 由偏洋红的近白色改为字标米白 |
| Evil 正文 | `#fdf1f4` | `#f7eceb` | 改为偏暖的近白色 |
| Neuro 次要文字 | `#b9a3c8` | `#ad9ab4` | 明度略降，保持 7.29:1 |
| Evil 次要文字 | `#c0a3ad` | `#b49ba0` | 明度略降，保持 7.45:1 |
| Neuro 强调色 | `#ff8fd8` | `#ff8ab6` | 洋红改为官方字标粉色 |
| Evil 强调色 | `#ff5c7a` | `#ff667c` | 与官方字标珊瑚红一致 |
| 暖色 | `#ffd166` | `#f8e0c7` | 官方字标沙色，饱和度下降，明度提高 |
| 粉色标签 | `#ff8fd8` | `#ff8ab6` | 同上 |
| 绯红标签 | `#ff5c7a` | `#ff667c` | 同上 |
| 紫色标签 | `#c7a4ff` | `#deb8f1` | 采用字标爱心颜色，饱和度降低 |
| 绿色标签 | `#7fd8b0` | `#86d49a` | 减少青色调，回到绿色相 |
| 心形主色 | `#ff8fd8` | `#ff8ab6` | 同上 |
| 心形高光 | `#ffd6f2` | `#ffd1e2` | 跟随主色调整 |
| 心形阴影 | `#c2479f` | `#bf315f` | 由紫红阴影改为发结的绯红阴影 |

边框提亮后视觉上会比当前更明显，这是达到 3:1 的代价。

## 存疑事项

- **本次没有找到公开的品牌规范文件**。已读取的官方页面与样式表里没有色号文档，样式表与图片是唯一可以核查的一手来源。本文所有颜色都来自图片取样或样式表变量，没有引用任何第三方色库。
- **粉色存在三个官方来源**。字标 `#ff8ab6`、站点变量 `#F2A5B6`、横幅左半 `#f5938a` 的色相与饱和度都不同。本文选择字标色，理由是字标本体使用平涂色，且官方商店的主题色与之完全一致；横幅左半是带渐变的背景，受插画光照影响，不作为品牌色。
- **Evil 红色存在五个官方来源**。字标 `#ff667c`、站点变量 `#E8636B`、横幅右半 `#804851`、`do_not_reboot` 封面右上底色 `#0f1420`、`Neurotoxin` 封面左下底色 `#35090d`。本文选择字标色作为强调色，选择 `Neurotoxin` 封面底色作为页面底色的色相来源；站点变量 `#E8636B` 更暗，适合作为悬停或描边的备选。
- **边框颜色必须偏离官方取值**。官方 `--border #2a2630` 对 `--bg` 只有 1.31:1，`--neuro-mauve #8B4567` 对 `--bg` 只有 2.92:1，两者都低于 3:1。建议的边框颜色是按目标对比度反推的派生值，色相来自页面底色，明度显著高于官方取值。
- **Evil 没有独立官方频道**。官方站点首页只链接 Neuro-sama 主频道与剪辑频道，`@EvilNeuro` 属于其他创作者，`@EvilNeuro_` 不存在。"Evil Neuro - Topic" 是自动生成的音乐频道，本次只把它当作 EP 封面的另一个出处，没有当作官方运营账号。
- **Twitch 面板没有取得**。GraphQL 接口只返回面板 ID，当前 `Panel` 类型不暴露图片、标题、链接与描述字段，频道页也不内嵌面板数据。面板的视觉样式无法核实。
- **EP 封面没有标题文字**。两张封面都是纯插画，`full_code` 与 `do_not_reboot` 的字样只出现在首播画面的叠加层与发行平台文字中。标题白色取样自首播画面，不能代表封面设计本身有标题色。
- **绿色标签没有直接品牌来源**。官方字标与已读取的样式表都没有绿色变量，本次读取的官方素材里，绿色只出现在与 Vedal 乌龟形象相关的物件上，建议值是由玩偶绿色派生的结果。
- **瞳色在不同作品里不一致**。Neuro 的虹膜在频道头像里是 `#1c5e99`，在 `LIFE` 封面里是 `#5a7f96`，在 `full_code` 封面里是 `#515e87`；Evil 的虹膜在 `BOOM` 亮部是 `#c61820`，在 `Neurotoxin` 里偏洋红 `#792541`，在官方立绘里暗到 `#4b0a18`。这些差异来自光照与后期，本文只把瞳色当作色相参照，没有把它们用作界面颜色。
- **取样误差无法完全消除**。MV 封面是 1280x720 的有损 JPEG，EP 封面是 3000x3000 的有损 JPEG，人物区域存在渐变、发光与压缩噪声；字标是 PNG 平涂色，误差为 0。所有数值应视为近似值。
- **Spotify 与 Apple Music 页面没有读到正文**。两个 Spotify 艺术家页只返回播放器外壳，Apple Music 专辑页重定向到通用播放器。封面与发行信息来自 iTunes Search API 返回的元数据与图床文件，发行日期与版权字段可以核查，页面文案没有读到。

## 来源清单

官方站点与官方素材：

- [Neuro-sama & Evil Neuro — 官方站点](https://vedal.ai/)
- [官方站点样式表](https://vedal.ai/main.css?v=20260921-concert)
- [Neuro-sama 官方 YouTube 频道](https://www.youtube.com/@Neurosama)
- [LIVE EP PREMIERE: full_code & do_not_reboot](https://www.youtube.com/watch?v=lgpth5ffujo)
- [Evil Neuro - Topic 频道](https://www.youtube.com/channel/UCqp9uwrCBDdzfj4un7T15ZQ)
- [官方商店](https://neurosama.shop/)
- [官方 Twitch 频道](https://www.twitch.tv/vedal987)
- [Neuro-sama 频道头像](https://yt3.googleusercontent.com/VsXeCJuSsG3X0sEGzydlHe90mdK8A2-7nhDssAcdxLhMV5CLPHSj9YNnPTa2pR5EZbIciBrMEQ=s900-c-k-c0x00ffffff-no-rj)
- [Neuro-sama 频道横幅](https://yt3.googleusercontent.com/E-ToTU8Oo6EDwUzzwcdVjSjZcd-CQo93HURLWpW6eAl3RShb1HVMhABefiCbUIFmVGZNSKpB_w=w2560-fcrop64=1,00005a57ffffa5a8-k-c0xffffffff-no-nd-rj)
- [Neuro-sama 官方字标](https://vedal.ai/img/logo-neuro-sama/simple/PNG/full/colored.png)
- [Evil Neuro 官方字标](https://vedal.ai/img/logo-evil-neuro/evil-simple.png)
- [Neuro-sama 官方立绘](https://vedal.ai/img/models/neuro-smug-look-left.png)
- [Evil Neuro 官方立绘](https://vedal.ai/img/models/evil-smug-look-right.png)
- [演唱会主视觉](https://vedal.ai/img/concert-key-art-1280.webp)
- [Twitch 头像](https://static-cdn.jtvnw.net/jtv_user_pictures/dd956f46-3776-4dfd-8bc3-e4f74c5ede67-profile_image-300x300.png)
- [Twitch 横幅](https://static-cdn.jtvnw.net/jtv_user_pictures/c666a7fa-d59f-46d7-90d1-e9d4ab27593a-profile_banner-480.jpeg)

官方 MV 封面：

- [LIFE](https://i.ytimg.com/vi/MDc1mjrIsPM/maxresdefault.jpg)
- [BOOM](https://i.ytimg.com/vi/8Nt9YPnYyjs/maxresdefault.jpg)
- [NEVER](https://i.ytimg.com/vi/CKCgoEGiUEg/maxresdefault.jpg)
- [Colorful Array](https://i.ytimg.com/vi/FNfGw1wrKtU/maxresdefault.jpg)
- [Pattern Recognition](https://i.ytimg.com/vi/xWDfREk0ZLs/maxresdefault.jpg)
- [Neurotoxin](https://i.ytimg.com/vi/qF232RR-NvM/maxresdefault.jpg)
- [EP 首播画面](https://i.ytimg.com/vi/lgpth5ffujo/maxresdefault.jpg)

EP 封面：

- [full_code 封面原图](https://is1-ssl.mzstatic.com/image/thumb/Music221/v4/a3/97/fd/a397fd72-9105-b764-ea1b-740a967c819f/artwork.jpg/3000x3000bb.jpg)
- [do_not_reboot 封面原图](https://is1-ssl.mzstatic.com/image/thumb/Music211/v4/89/58/79/89587917-e96e-3558-6dce-32fa2f357d67/artwork.jpg/3000x3000bb.jpg)
- [full_code 发行元数据](https://itunes.apple.com/search?term=full_code+Neuro-sama&entity=album&limit=5&country=us)
- [do_not_reboot 发行元数据](https://itunes.apple.com/search?term=do_not_reboot+Evil+Neuro&entity=album&limit=5&country=us)

二手资料：

- [Neuro-sama — 萌娘百科](https://zh.moegirl.org.cn/Neuro-sama)

对比度与规范：

- [WCAG 2.1 对比度最小值](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html)
- [WCAG 2.1 非文本对比度](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html)
