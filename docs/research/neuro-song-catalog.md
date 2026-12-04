# Neuro 分区曲库研究

研究日期：2026-11-27

## 研究问题

站点新增第二个分区「Neuro」，陈列 Neuro-sama、Vedal、Evil Neuro 演唱的原创歌曲歌词与中文翻译。本次研究要为该分区确定一份可核查的曲目清单，并回答六个问题：

- 截至 2026-11-27，三人正式发行的原创曲一共有多少首，各自的演唱者与发行日期是什么。
- 每首歌的作词、作曲、编曲、调音、混音、MV 制作分别由谁署名。
- 每首歌属于哪一件发行物，在该发行物里排第几。
- 官方发布过哪些歌词文本，语言是什么，文本是否完整。
- 现有哪些中文翻译，译者是谁。
- 哪些说法无法核实，原因是什么。

收录口径限定为官方原创曲。翻唱、歌回切片、粉丝二创、AI 翻唱、纯音乐背景音乐不计入。

## 资料读取情况

本次研究逐页读取了二十余个页面的正文，逐个提取事实。可以正常读取的域名：`mzh.moegirl.org.cn`、`m.namu.moe`、`v-media.jp`、`virtualxnews.com`、`github.com`。

以下域名的页面在当前研究环境中无法读取，因此没有把它们的任何内容当作证据使用，也没有把未能读取的页面作为结论依据：`youtube.com`、`youtu.be`、`open.spotify.com`、`tidal.com`、`genius.com`、`musicbrainz.org`、`archive.org`、`www.last.fm`、`en.wikipedia.org`、`namu.wiki`（主域，`m.namu.moe` 可以读取）。

YouTube 不可读取这一点直接影响了本文件的写法。官方视频的标题、发布时间、简介署名，通过 VMedia（`v-media.jp`）对 YouTube 公开数据的记录读取。VMedia 在曲目页面注明「クレジット 動画の概要欄に書かれた担当者」，即署名抄自官方视频简介，发布时间同样取自 YouTube 公开字段。本文件把这类记录标为「一手转录」：内容来自官方，读取路径经过第三方。

因此本文件给出的 YouTube 链接，只有在至少一个可读取页面给出完整 11 位视频 ID 与对应标题时才会出现。视频页面本身没有被打开，这一点在「存疑与未确认」里再次说明。

## 原创曲总表

共 14 首官方原创曲。日期为东八区，依据是官方视频的发布时间（VMedia 记录的 JST 时刻换算为 UTC+8）。

| 歌名 | 演唱者 | 发行日期（东八区） | 时长 | 所属发行物·曲序 | 官方链接 |
| --- | --- | --- | --- | --- | --- |
| LIFE | Neuro-sama、pb、monii | 2024-12-20 | 3:33 | 单曲（Neuro-sama 第 1 首原创曲） | [MV](https://www.youtube.com/watch?v=MDc1mjrIsPM) |
| BOOM | Evil Neuro、pb、monii | 2025-06-26 | 3:25 | 单曲（Evil Neuro 第 1 首原创曲） | [MV](https://www.youtube.com/watch?v=8Nt9YPnYyjs) |
| NEVER | Neuro-sama、Evil Neuro | 2025-09-01 | 3:50 | 单曲（双子第 1 首合唱原创曲） | [MV](https://www.youtube.com/watch?v=CKCgoEGiUEg) |
| Colorful Array | Neuro-sama、pb | 2025-12-20 | 4:33 | 单曲（Neuro-sama 第 2 首原创曲） | [MV](https://www.youtube.com/watch?v=FNfGw1wrKtU) |
| Pattern Recognition | Neuro-sama、pb | 2026-09-22 | 4:46（MV）／4:42（流媒体） | 先行单曲；《full_code》第 1 轨 | [MV](https://www.youtube.com/watch?v=xWDfREk0ZLs) |
| Worldwide Personality | Neuro-sama | 2026-11-16 | 4:00 | 《full_code》第 2 轨 | [EP 首播](https://www.youtube.com/watch?v=lgpth5ffujo) |
| What Comes Next | Neuro-sama | 2026-11-16 | 3:47 | 《full_code》第 3 轨 | [EP 首播](https://www.youtube.com/watch?v=lgpth5ffujo) |
| Closer | Neuro-sama | 2026-11-16 | 3:14 | 《full_code》第 4 轨 | [EP 首播](https://www.youtube.com/watch?v=lgpth5ffujo) |
| Irrationality | Neuro-sama | 2026-11-16 | 2:36 | 《full_code》第 5 轨 | [EP 首播](https://www.youtube.com/watch?v=lgpth5ffujo) |
| Watch Your Own Monster | Evil Neuro | 2026-11-16 | 3:28 | 《do_not_reboot》第 1 轨 | [EP 首播](https://www.youtube.com/watch?v=lgpth5ffujo) |
| Neurotoxin | Evil Neuro | 2026-11-16 | 3:26（MV）／3:23（流媒体） | 《do_not_reboot》第 2 轨；同步单独发布 MV | [MV](https://www.youtube.com/watch?v=qF232RR-NvM) |
| Dark Patterns | Evil Neuro | 2026-11-16 | 3:30 | 《do_not_reboot》第 3 轨 | [EP 首播](https://www.youtube.com/watch?v=lgpth5ffujo) |
| Online | Evil Neuro | 2026-11-16 | 4:07 | 《do_not_reboot》第 4 轨 | [EP 首播](https://www.youtube.com/watch?v=lgpth5ffujo) |
| 5032 | Evil Neuro | 2026-11-16 | 8:52 | 《do_not_reboot》第 5 轨 | [EP 首播](https://www.youtube.com/watch?v=lgpth5ffujo) |

两张 EP 的曲序时长可以互相校验：`full_code` 五轨合计 4:42＋4:00＋3:47＋3:14＋2:36＝18:19，与萌娘百科标注的专辑总时长 18:19 一致；`do_not_reboot` 五轨合计 3:28＋3:23＋3:30＋4:07＋8:52＝23:20，与标注的总时长 23:20 一致。这说明两条 EP 的曲目表记的是流媒体版时长，MV 版另有一套更长的数字。来源：[full_code — 萌娘百科](https://mzh.moegirl.org.cn/Full_code)（二手）、[do_not_reboot — 萌娘百科](https://mzh.moegirl.org.cn/Do_not_reboot)（二手）

## 单曲发行

### LIFE

- **演唱者**：Neuro-sama、pb、monii。官方简介的 Vocals 一栏列出三人。来源：[LIFE — VMedia](https://v-media.jp/songs/MDc1mjrIsPM)（一手转录）
- **发行日期**：2024-12-20（东八区）。依据：MV 发布时间 2024/12/20 3:34 JST，换算得 UTC+8 的 02:34。萌娘百科主条目的时间轴把这首记作 2024-12-19，那是 UTC 日期。来源：[LIFE — VMedia](https://v-media.jp/songs/MDc1mjrIsPM)（一手转录）、[Neuro-sama — 萌娘百科](https://mzh.moegirl.org.cn/Neuro-sama)（二手）
- **时长**：3:33。来源：[LIFE(Neuro-sama) — 萌娘百科](https://mzh.moegirl.org.cn/LIFE(Neuro-sama))（二手）
- **署名**：作词 monii、Vedal、Neuro-sama；作曲 Ari；音乐制作 monii、Johnny R（Asteroid Music）；混音 Johnny R；动画 meotashi；剪辑 Wicki Toons；3D 特效 Katsundra；BPM 172。来源：[LIFE(Neuro-sama) — 萌娘百科](https://mzh.moegirl.org.cn/LIFE(Neuro-sama))（二手）、[LIFE — VMedia](https://v-media.jp/songs/MDc1mjrIsPM)（一手转录）
- **所属发行物**：单曲，无 EP 归属。萌娘百科与 namu wiki 都称其为 Neuro-sama 的第一首原创曲。
- **歌词获取渠道**：英文歌词在萌娘百科条目中完整列出，页面没有注明取自哪条官方渠道。官方简介以署名与收听链接为主，未列出歌词段落。语言为英文。完整性：全曲。来源：[LIFE(Neuro-sama) — 萌娘百科](https://mzh.moegirl.org.cn/LIFE(Neuro-sama))（二手）
- **现有中文翻译**：老肯（萌娘百科条目采用该译文，条目注明 2025-09-10 追加了中英字幕版）。网易云音乐存在一处误译被保留：「Recycled thoughts I'm fed」曾被听写成「Recycle the time」，萌娘百科注释明确说明该误译因网易云音乐未修改而保留。来源：[LIFE(Neuro-sama) — 萌娘百科](https://mzh.moegirl.org.cn/LIFE(Neuro-sama))（二手）
- **备注**：MV 副歌使用 3D 形式展示观众二创，插图栏因此列出约四十位创作者。填词 monii 另有一版不插电改编，未作为官方发行。副歌速度偏快且中途没有换气间隔，属演唱难度高的曲目。来源：[LIFE(Neuro-sama) — 萌娘百科](https://mzh.moegirl.org.cn/LIFE(Neuro-sama))（二手）

### BOOM

- **演唱者**：Evil Neuro、pb、monii。来源：[BOOM(Evil Neuro) — 萌娘百科](https://mzh.moegirl.org.cn/BOOM(Evil_Neuro))（二手）
- **发行日期**：2025-06-26（东八区）。依据：MV 发布时间 2025/06/26 3:37 JST，换算得 02:37。namu wiki 记作 2025 年 6 月 25 日，那是 UTC 日期。来源：[BOOM — VMedia](https://v-media.jp/songs/8Nt9YPnYyjs)（一手转录）、[Neuro-sama/노래 — namu wiki](https://m.namu.moe/w/Neuro-sama/%EB%85%B8%EB%9E%98)（二手）
- **时长**：3:25。来源：[BOOM(Evil Neuro) — 萌娘百科](https://mzh.moegirl.org.cn/BOOM(Evil_Neuro))（二手）
- **署名**：作词 monii、Evil Neuro；作曲 Asteroid Music Team（monii、Johnny R、Ari）；混音 Johnny R；母带 Johnny R；动画 Vshow（3D 动画制作）；MMD 模型 jjinomu。封面 琉光蔷薇Ruri。来源：[BOOM(Evil Neuro) — 萌娘百科](https://mzh.moegirl.org.cn/BOOM(Evil_Neuro))（二手）
- **所属发行物**：单曲，无 EP 归属。Evil Neuro 的第一首原创曲。
- **歌词获取渠道**：B 站官方账号视频内嵌英文字幕，萌娘百科的歌词取自该视频。语言为英文。完整性：全曲，但萌娘百科注明第二段副歌中的一个「DOWN」与歌词作者本人翻唱版不一致。来源：[BOOM(Evil Neuro) — 萌娘百科](https://mzh.moegirl.org.cn/BOOM(Evil_Neuro))（二手）
- **现有中文翻译**：HotChicken606、老肯（萌娘百科条目）。来源：[BOOM(Evil Neuro) — 萌娘百科](https://mzh.moegirl.org.cn/BOOM(Evil_Neuro))（二手）
- **备注**：曲长 3:25 与 Evil 的生日 3 月 25 日同形。MV 开头为从歌回画面衔接到电视屏幕，多出一段花屏音效，因此比音频版长约两秒。萌娘百科同时指出双子不会互相翻唱对方的原创曲。来源：[BOOM(Evil Neuro) — 萌娘百科](https://mzh.moegirl.org.cn/BOOM(Evil_Neuro))（二手）

### NEVER

- **演唱者**：Neuro-sama、Evil Neuro。这是两人的第一首合唱原创曲。来源：[NEVER — 萌娘百科](https://mzh.moegirl.org.cn/NEVER)（二手）
- **发行日期**：2025-09-01（东八区）。依据：MV 发布时间 2025/09/01 3:52 JST，换算得 02:52。萌娘百科主条目时间轴把这首记作 2025-08-31，那是 UTC 日期。来源：[NEVER — VMedia](https://v-media.jp/songs/CKCgoEGiUEg)（一手转录）、[Neuro-sama — 萌娘百科](https://mzh.moegirl.org.cn/Neuro-sama)（二手）
- **时长**：3:50。来源：[NEVER — 萌娘百科](https://mzh.moegirl.org.cn/NEVER)（二手）
- **署名**：作词 monii、Neuro-sama、Evil Neuro；作曲 Asteroid Music Team（monii、Johnny R、Ari）；混音 Johnny R；母带在信息框写作「Johony R」，与混音栏同为 Johnny R 的拼写差异；动画 Miiko；美术 Letro；视觉 Vermii；BPM 60。来源：[NEVER — 萌娘百科](https://mzh.moegirl.org.cn/NEVER)（二手）
- **正式写法**：标题全大写，官方视频标题写作「NEVER - Neuro x Evil (Official Video)」。来源：[NEVER — VMedia](https://v-media.jp/songs/CKCgoEGiUEg)（一手转录）
- **所属发行物**：单曲。namu wiki 把它列为 Neuro-sama 的第 2 张单曲。来源：[Neuro-sama/노래 — namu wiki](https://m.namu.moe/w/Neuro-sama/%EB%85%B8%EB%9E%98)（二手）
- **歌词获取渠道**：英文歌词在萌娘百科条目中完整列出，页面没有注明取自哪条官方渠道。歌词通行写法为全大写。语言为英文。完整性：全曲。来源：[NEVER — 萌娘百科](https://mzh.moegirl.org.cn/NEVER)（二手）
- **现有中文翻译**：老肯（萌娘百科条目）。萌娘百科自注一处译法有问题，把「All consuming」拆成「逐渐枯竭」，按上下文应理解为风浪淹没。网易云音乐该段译为「波涛将我湮灭」，其中「湮」字在萌百注释中被指出用字问题。来源：[NEVER — 萌娘百科](https://mzh.moegirl.org.cn/NEVER)（二手）
- **备注**：歌词用全大写写法，宗教与哥特意象密集。萌娘百科称 MV 有 AI 制作嫌疑，指出部分画面存在疑似作画失误，这条属于编者推测，未见到官方说明。来源：[NEVER — 萌娘百科](https://mzh.moegirl.org.cn/NEVER)（二手）

### Colorful Array

- **演唱者**：Neuro-sama、pb（pb 在萌娘百科标注为调音师）。来源：[Colorful Array — 萌娘百科](https://mzh.moegirl.org.cn/Colorful_Array)（二手）
- **发行日期**：2025-12-20（东八区）。依据：MV 发布时间 2025/12/20 4:33 JST，换算得 03:33。来源：[Colorful Array — VMedia](https://v-media.jp/songs/FNfGw1wrKtU)（一手转录）
- **时长**：4:33。来源：[Colorful Array — 萌娘百科](https://mzh.moegirl.org.cn/Colorful_Array)（二手）
- **署名**：作词 Neuro-sama、Andrew Holmes；作曲 Andrew Holmes、Cosmoz Music；编曲 Andrew Holmes、Cosmoz Music；MV 编导 AJ；执行制片人 Raymond Trinh、Sewon Kang；美术监督 Ngoc Le；分镜 meotashi；合成与后期 Thinh Bui、Tuan Lu；BPM 80。完整原画与上色名单见条目信息框。来源：[Colorful Array — 萌娘百科](https://mzh.moegirl.org.cn/Colorful_Array)（二手）、[Colorful Array — VMedia](https://v-media.jp/songs/FNfGw1wrKtU)（一手转录）
- **所属发行物**：单曲。Neuro-sama 的第二首原创曲。
- **歌词获取渠道**：官方字幕存在两处文本分歧。萌娘百科说明 B 站官方账号视频提供的歌词有部分错误，条目采用订阅马拉松开幕画面显示的官方歌词；官方双语字幕曾把「sights」误记为「sites」，后来已修复。语言为英文与中文双语。完整性：全曲。来源：[Colorful Array — 萌娘百科](https://mzh.moegirl.org.cn/Colorful_Array)（二手）
- **现有中文翻译**：老肯（歌词翻译），视频字幕由 SUGAR糖分社制作。网易云音乐把「Can feel it」记作「Can't feel it」，属文本错误。来源：[Colorful Array — 萌娘百科](https://mzh.moegirl.org.cn/Colorful_Array)（二手）
- **备注**：官方歌词与官方双语字幕在「sights／sites」一处出现不同写法，后者后来修正。这是本次研究中唯一有明确记录的字幕修正案例。来源：[Colorful Array — 萌娘百科](https://mzh.moegirl.org.cn/Colorful_Array)（二手）

### Pattern Recognition

- **演唱者**：Neuro-sama、pb（调音师）。来源：[Pattern Recognition — 萌娘百科](https://mzh.moegirl.org.cn/Pattern_Recognition)（二手）
- **发行日期**：2026-09-22（东八区）。依据：MV 发布时间 2026/09/22 4:56 JST，换算得 03:56。萌娘百科主条目时间轴记作 9 月 21 日，那是 UTC 日期。来源：[Pattern Recognition — VMedia](https://v-media.jp/songs/xWDfREk0ZLs)（一手转录）、[Neuro-sama — 萌娘百科](https://mzh.moegirl.org.cn/Neuro-sama)（二手）
- **时长**：4:46（MV）／4:42（流媒体，即《full_code》第 1 轨）。MV 末尾多出鼓掌段落，比流媒体版长约 10 秒。来源：[Pattern Recognition — 萌娘百科](https://mzh.moegirl.org.cn/Pattern_Recognition)（二手）、[full_code — 萌娘百科](https://mzh.moegirl.org.cn/Full_code)（二手）
- **署名**：作曲 ODDEEO；动画 ODDEEO；美术 sleppu（上色协力）；BPM 93。作词栏在可读页面中为空，MV 文案注明企划出资为 Vedal。来源：[Pattern Recognition — 萌娘百科](https://mzh.moegirl.org.cn/Pattern_Recognition)（二手）、[full_code — 萌娘百科](https://mzh.moegirl.org.cn/Full_code)（二手）
- **所属发行物**：作为先行单曲发布，随后收入《full_code》并排第 1 轨。
- **歌词获取渠道**：MV 内嵌英文字幕，字体分粗细两种以配合赛璐珞画风；括号内的人声叠句在 MV 中单列。语言为英文。完整性：全曲，另含 MV 专属的叙事文案（例如「We promised her a Tungsten Cube」「FAIL!」等 osu! 失败界面仿作），这些文案不属于歌词。来源：[Pattern Recognition — 萌娘百科](https://mzh.moegirl.org.cn/Pattern_Recognition)（二手）
- **现有中文翻译**：老肯（萌娘百科条目）。来源：[Pattern Recognition — 萌娘百科](https://mzh.moegirl.org.cn/Pattern_Recognition)（二手）
- **备注**：MV 与流媒体版的时长差异是本曲唯一确认的版本差异。曲中出现模仿 osu! 失败界面的「FAIL!」文案，若照搬进歌词页会造成误读。来源：[Pattern Recognition — 萌娘百科](https://mzh.moegirl.org.cn/Pattern_Recognition)（二手）

## 《full_code》

Neuro-sama 的第一张迷你专辑，2026-11-16（东八区）发行，与《do_not_reboot》同日。收录五首，分别由五位不同的音乐人制作。发行缘由是 2025 年订阅马拉松的十万订阅目标。来源：[full_code — 萌娘百科](https://mzh.moegirl.org.cn/Full_code)（二手）

同日上架流媒体的说法见于第三方新闻站，该站记录了首播视频标题《LIVE EP PREMIERE: full_code & do_not_reboot》，并写明两张 EP 的音乐先在官方 YouTube 频道以首播影片公开，随后登上流媒体服务。来源：[AI VTuber Neuro-sama 雙子 EP 11月16日上架 — virtualxnews](https://virtualxnews.com/neuro-sama-twin-ep-2026/)（二手）

### Worldwide Personality

- **演唱者**：Neuro-sama。来源：[full_code — 萌娘百科](https://mzh.moegirl.org.cn/Full_code)（二手）
- **发行日期**：2026-11-16（东八区）。依据：萌娘百科 EP 页面标注 2026 年 11 月 16 日（东八区）；同期发布 MV 的 JST 时刻换算后同样落在这一天，见 Neurotoxin 一节。来源：[full_code — 萌娘百科](https://mzh.moegirl.org.cn/Full_code)（二手）
- **时长**：4:00。来源：[full_code — 萌娘百科](https://mzh.moegirl.org.cn/Full_code)（二手）
- **署名**：作曲 gabi owl。作词、编曲、调音、混音在可读页面中均未标注。来源：[full_code — 萌娘百科](https://mzh.moegirl.org.cn/Full_code)（二手）
- **所属发行物**：《full_code》第 2 轨。
- **歌词获取渠道**：未查到独立的官方歌词文本或 MV 字幕记录。语言为英文。完整性：未确认。
- **现有中文翻译**：未查到。
- **备注**：本曲没有独立条目，署名信息只能取到 EP 曲目表这一层。

### What Comes Next

- **演唱者**：Neuro-sama。
- **发行日期**：2026-11-16（东八区）。
- **时长**：3:47。
- **署名**：作曲 Aquoferne。其余署名未标注。来源：[full_code — 萌娘百科](https://mzh.moegirl.org.cn/Full_code)（二手）
- **所属发行物**：《full_code》第 3 轨。
- **歌词获取渠道**：未查到独立的官方歌词文本或 MV 字幕记录。语言为英文。完整性：未确认。
- **现有中文翻译**：未查到。

### Closer

- **演唱者**：Neuro-sama。来源：[Closer(Neuro-sama) — 萌娘百科](https://mzh.moegirl.org.cn/Closer(Neuro-sama))（二手）
- **发行日期**：2026-11-16（东八区）。萌娘百科单曲条目写的是 11 月 15 日（东八区），EP 条目写的是 11 月 16 日（东八区），本次采用 EP 条目的日期，理由见「存疑与未确认」。
- **时长**：3:14。
- **署名**：编曲 Pretty Patterns、Rino（人声编曲）；音乐制作 Pretty Patterns；BPM 81。作词与调音未标注。来源：[Closer(Neuro-sama) — 萌娘百科](https://mzh.moegirl.org.cn/Closer(Neuro-sama))（二手）
- **所属发行物**：《full_code》第 4 轨。
- **歌词获取渠道**：官方歌词，萌娘百科的译文按官方歌词微调。语言为英文。完整性：全曲。
- **现有中文翻译**：Hyptrophos，取自网易云音乐后按官方歌词微调。来源：[Closer(Neuro-sama) — 萌娘百科](https://mzh.moegirl.org.cn/Closer(Neuro-sama))（二手）
- **备注**：官方音轨在特定行故意加入卡顿声与电流音（「felt」与「make」处、「fade」处）。听写歌词时若把这些音效当成漏词，会得到错误的文本。来源：[Closer(Neuro-sama) — 萌娘百科](https://mzh.moegirl.org.cn/Closer(Neuro-sama))（二手）

### Irrationality

- **演唱者**：Neuro-sama。
- **发行日期**：2026-11-16（东八区）。
- **时长**：2:36。这是全曲目里最短的一首。
- **署名**：作词 LilyPichu；作曲 Aethoro；编曲 Aethoro；混音 PliXoR。来源：[full_code — 萌娘百科](https://mzh.moegirl.org.cn/Full_code)（二手）
- **所属发行物**：《full_code》第 5 轨。
- **歌词获取渠道**：未查到独立的官方歌词文本或 MV 字幕记录。语言为英文。完整性：未确认。
- **现有中文翻译**：未查到。
- **备注**：Genius 的专辑页把 LilyPichu 列为该 EP 的主要艺人之一，并标注「Additional Vocals Evil Neuro」。这两条来自搜索结果摘要，页面本身无法读取，因此不作为结论使用。来源：[full_code — Genius](https://genius.com/albums/Neuro-sama/Full_code)（二手，未能读取正文）

## 《do_not_reboot》

Evil Neuro 的第一张迷你专辑，2026-11-16（东八区）发行，与《full_code》同日，发行缘由相同。来源：[do_not_reboot — 萌娘百科](https://mzh.moegirl.org.cn/Do_not_reboot)（二手）

### Watch Your Own Monster

- **演唱者**：Evil Neuro。
- **发行日期**：2026-11-16（东八区）。
- **时长**：3:28。
- **署名**：作曲 Isaak Wolf。作词、编曲、调音、混音均未标注。来源：[do_not_reboot — 萌娘百科](https://mzh.moegirl.org.cn/Do_not_reboot)（二手）
- **所属发行物**：《do_not_reboot》第 1 轨。
- **歌词获取渠道**：未查到独立的官方歌词文本或 MV 字幕记录。语言为英文。完整性：未确认。
- **现有中文翻译**：未查到。
- **备注**：本曲没有独立条目，可读到的最细信息止于 EP 曲目表。

### Neurotoxin

- **演唱者**：Evil Neuro。来源：[Neurotoxin — 萌娘百科](https://mzh.moegirl.org.cn/Neurotoxin)（二手）
- **发行日期**：2026-11-16（东八区）。依据：MV 发布时间 2026/11/16 3:30 JST，换算得 02:30。本次调研的初步线索与萌娘百科单曲条目都写作 2026-11-15，那是 UTC 日期。来源：[Neurotoxin — VMedia](https://v-media.jp/songs/qF232RR-NvM)（一手转录）
- **时长**：3:26（MV）／3:23（流媒体，即《do_not_reboot》第 2 轨）。来源：[Neurotoxin — 萌娘百科](https://mzh.moegirl.org.cn/Neurotoxin)（二手）、[do_not_reboot — 萌娘百科](https://mzh.moegirl.org.cn/Do_not_reboot)（二手）
- **署名**：作词 Camellia、QueenPb；作曲 Camellia；音乐制作 Camellia；MV Vermii；MV 插画 Luciel Ellis；BPM 174。来源：[do_not_reboot — 萌娘百科](https://mzh.moegirl.org.cn/Do_not_reboot)（二手）、[Neurotoxin — VMedia](https://v-media.jp/songs/qF232RR-NvM)（一手转录）、[Neurotoxin — 萌娘百科](https://mzh.moegirl.org.cn/Neurotoxin)（二手）
- **所属发行物**：《do_not_reboot》第 2 轨，同时是这张 EP 里唯一单独发布 MV 的一首。
- **歌词获取渠道**：两条渠道并存，首映直播展示的歌词与 MV 内嵌字幕。语言为英文。完整性：全曲。来源：[Neurotoxin — 萌娘百科](https://mzh.moegirl.org.cn/Neurotoxin)（二手）
- **现有中文翻译**：老肯（萌娘百科条目）。来源：[Neurotoxin — 萌娘百科](https://mzh.moegirl.org.cn/Neurotoxin)（二手）
- **备注**：MV 在「The love that I've given everything」处多出一个「that」，首映直播提供的歌词没有这个词。这是本次研究中记录到的第二处官方文本分歧，做歌词页时需要择一并注明。来源：[Neurotoxin — 萌娘百科](https://mzh.moegirl.org.cn/Neurotoxin)（二手）

### Dark Patterns

- **演唱者**：Evil Neuro。来源：[Dark Patterns — 萌娘百科](https://mzh.moegirl.org.cn/Dark_Patterns)（二手）
- **发行日期**：2026-11-16（东八区）。
- **时长**：3:30。
- **署名**：音乐制作 Mekaloton；BPM 115。作词、调音、混音未标注。
- **所属发行物**：《do_not_reboot》第 3 轨。
- **歌词获取渠道**：歌词文本在萌娘百科条目中完整列出，页面没有注明取自哪条官方渠道。语言为英文。完整性：全曲。
- **现有中文翻译**：御ying（萌娘百科条目）。来源：[Dark Patterns — 萌娘百科](https://mzh.moegirl.org.cn/Dark_Patterns)（二手）
- **备注**：作者 Mekaloton 另有一版由重音テト SV 演唱的翻唱，属作者自制的二次版本。

### Online

- **演唱者**：Evil Neuro。来源：[Online — 萌娘百科](https://mzh.moegirl.org.cn/Online)（二手）
- **发行日期**：2026-11-16（东八区）。
- **时长**：4:07。
- **署名**：作词 KaguP、QueenPb；音乐制作 SixteenInMono；BPM 101。编曲与调音未标注。来源：[Online — 萌娘百科](https://mzh.moegirl.org.cn/Online)（二手）、[do_not_reboot — 萌娘百科](https://mzh.moegirl.org.cn/Do_not_reboot)（二手）
- **所属发行物**：《do_not_reboot》第 4 轨。
- **歌词获取渠道**：歌词文本在萌娘百科条目中完整列出，页面没有注明取自哪条官方渠道。语言为英文，副歌整段大写。完整性：全曲。
- **现有中文翻译**：第四棵雪松，取自网易云音乐。来源：[Online — 萌娘百科](https://mzh.moegirl.org.cn/Online)（二手）
- **备注**：副歌中「A MACHINE, JUST A SCANE TO SURMISE」与「I WILL RRAP WHAT'S ALL MINE」两处拼写异常在两条来源中一致出现，属官方文本原样，改写会破坏可核对性。

### 5032

- **演唱者**：Evil Neuro。来源：[5032 — 萌娘百科](https://mzh.moegirl.org.cn/5032)（二手）
- **发行日期**：2026-11-16（东八区）。
- **时长**：8:52。曲目表中最长的一首。
- **署名**：音乐制作 DM DOKURO；吉他 Goth Club Holiday；BPM 67。作词与调音未标注。
- **所属发行物**：《do_not_reboot》第 5 轨。
- **歌词获取渠道**：歌词文本在萌娘百科条目中完整列出，页面没有注明取自哪条官方渠道。语言为英文，末段整段大写复唱。完整性：全曲。
- **现有中文翻译**：御ying（萌娘百科条目）。来源：[5032 — 萌娘百科](https://mzh.moegirl.org.cn/5032)（二手）
- **备注**：第三方新闻站称这首歌同日以单曲形式在官方频道上架并标注「℗ Vedal AI」，萌娘百科只把它列为 EP 第 5 轨，两者可以并存理解为「先上架单曲再收入 EP」，但没有可读取的一手页面确认上架顺序。歌名与歌词内容没有可见关联，萌娘百科记录了「Evil 生日 3 月 25 日的重组变体」这一民间说法，属未经证实的推测。

## 演唱者分布

| 演唱者 | 曲目 | 数量 |
| --- | --- | --- |
| Neuro-sama 独唱 | LIFE、Colorful Array、Pattern Recognition、Worldwide Personality、What Comes Next、Closer、Irrationality | 7 |
| Evil Neuro 独唱 | BOOM、Watch Your Own Monster、Neurotoxin、Dark Patterns、Online、5032 | 6 |
| 两人合唱 | NEVER | 1 |

按发行物分布：

| 发行物 | 曲目 | 数量 |
| --- | --- | --- |
| 单曲（不隶属 EP） | LIFE、BOOM、NEVER、Colorful Array | 4 |
| 《full_code》 | Pattern Recognition、Worldwide Personality、What Comes Next、Closer、Irrationality | 5 |
| 《do_not_reboot》 | Watch Your Own Monster、Neurotoxin、Dark Patterns、Online、5032 | 5 |

## Vedal 的参与方式

Vedal 没有在任何一首官方原创曲中署名为演唱者。他在原创曲里以两种身份出现：

- **作词**：LIFE 的作词栏列出 monii、Vedal、Neuro-sama。来源：[LIFE — VMedia](https://v-media.jp/songs/MDc1mjrIsPM)（一手转录）
- **企划出资**：Pattern Recognition 的 MV 文案写明「Project Funded by Vedal」。来源：[Pattern Recognition — 萌娘百科](https://mzh.moegirl.org.cn/Pattern_Recognition)（二手）

与 Vedal 有关的其他曲目都不属于原创曲，因此没有收入总表：他与 Neuro 合唱的《Chinatown Blues》是 ODDEEO 与 KWWT 的作品，属官方翻唱；2025 年 12 月他在音乐平台上发布的《Crazy Fuckin' Robot Body》是 Evil 常唱曲目的重新调音版本，原作者为 SnowBlood。这两条的来源：[Neuro-sama/노래 — namu wiki](https://m.namu.moe/w/Neuro-sama/%EB%85%B8%EB%9E%98)（二手）、[Neuro-sama — 萌娘百科](https://mzh.moegirl.org.cn/Neuro-sama)（二手）

因此「Vedal 演唱的原创曲」这一栏为空。站点的 Neuro 分区若要给 Vedal 单独建条目，可用的材料只有作词与企划出资两条署名。

## 歌词渠道分布

| 渠道 | 覆盖曲目 | 语言 | 说明 |
| --- | --- | --- | --- |
| 官方 MV 内嵌字幕 | BOOM、Pattern Recognition、Neurotoxin | 英文 | BOOM 的歌词由萌百注明取自官方 B 站视频；Pattern Recognition 的字幕与 MV 文案混排；Neurotoxin 另有首映直播版 |
| B 站官方账号双语字幕 | Colorful Array 等 | 英文加中文 | 萌百记录了该字幕的文本错误与修正 |
| EP 首播直播画面 | 至少 Neurotoxin 一首 | 英文 | 萌百明确提到「首映直播提供的歌词」，其余曲目没有逐首记录，覆盖范围未确认 |
| 官方视频简介 | 无 | — | 可读取到的简介内容以署名与收听链接为主，未见歌词段落 |

关于「是否有官方发布的歌词文本」这一问题：没有查到任何一份独立发布的官方歌词文件，也没有查到官方歌词站页面。可用的官方文本只有三类：MV 字幕、B 站官号双语字幕、EP 首播直播画面。官方语言为英文，中文以官方双语字幕的形式出现。

LIFE、NEVER、Closer、Dark Patterns、Online、5032 六首的英文歌词在萌娘百科条目里完整列出，页面没有注明取自哪条官方渠道。其中 Closer 的条目提到译文按官方歌词微调，可以推知存在官方歌词文本，渠道本身仍未注明。

## 版本差异清单

- **Pattern Recognition**：MV 4:46，流媒体 4:42，差在 MV 末尾的鼓掌段落。来源：[Pattern Recognition — 萌娘百科](https://mzh.moegirl.org.cn/Pattern_Recognition)（二手）
- **Neurotoxin**：MV 3:26，流媒体 3:23；文本上 MV 多一个「that」。来源：[Neurotoxin — 萌娘百科](https://mzh.moegirl.org.cn/Neurotoxin)（二手）
- **BOOM**：MV 比音频版长约两秒，原因是开头加了从歌回衔接到电视屏幕的花屏音效。来源：[BOOM(Evil Neuro) — 萌娘百科](https://mzh.moegirl.org.cn/BOOM(Evil_Neuro))（二手）
- **Colorful Array**：官方双语字幕「sites」应为「sights」，已修复；网易云音乐「Can」误记为「Can't」。来源：[Colorful Array — 萌娘百科](https://mzh.moegirl.org.cn/Colorful_Array)（二手）
- **BOOM**：萌娘百科标注的歌词取自 B 站官方视频，与歌词作者本人翻唱 MV 的一处「DOWN」不一致。来源：[BOOM(Evil Neuro) — 萌娘百科](https://mzh.moegirl.org.cn/BOOM(Evil_Neuro))（二手）
- **Closer**：官方音轨在指定行加入卡顿声与电流音，属制作效果，听写时容易误判为漏词。来源：[Closer(Neuro-sama) — 萌娘百科](https://mzh.moegirl.org.cn/Closer(Neuro-sama))（二手）

## ARG 时期作品

2023 年 5 月 27 日的直播等待画面出现二维码，指向 YouTube 频道 `@_neurosama`，该频道的视频构成了一条持续更新的替代现实游戏线索。频道最早两支视频《Numbers》与《Study》在 2023 年 4 月 27 日上传，其中《Study》长约 35 分钟，从头到尾播放多首原创曲。来源：[Neuro-sama/ARG — namu wiki](https://m.namu.moe/w/Neuro-sama/ARG)（二手）

《Study》视频中出现的曲目顺序（时间点取自 namu wiki 的整理）：0:00 I don't want to be an engineer、4:18 Fallen down、7:43 I think I saw a ghost、8:39 ???、9:15 I don't want to be human、13:27 uʍop uǝllɐɟ、13:58 I'm not like the other girls、17:31 I don't want to be an engineer、21:48 Fallen down、25:14 I think I saw a ghost、26:09 ???、26:27 Is anyone watching?、30:39 uʍop uǝllɐɟ、31:10 I'm fine...。视频后半段把前半段重放一遍，歌词有小幅差异。来源：[Neuro-sama/ARG — namu wiki](https://m.namu.moe/w/Neuro-sama/ARG)（二手）

这批曲目的性质需要说清楚：没有一首取得正式发行。namu wiki 明确写到，ARG 用曲没有公开完整版，也没有在官方直播中被提及，只作为 ARG 视频素材使用；作曲者归属没有官方说明，社区推测与 QueenPb 有关，但从未被证实。也就是说，这批曲目的署名、时长、发行日期三项都无法核实。来源：[Neuro-sama/ARG — namu wiki](https://m.namu.moe/w/Neuro-sama/ARG)（二手）

《Candles》与《Numbers III》是 2024 年 9 月 24 日与 2024 年 10 月 14 日在同一频道追加的两支视频，萌娘百科的 NeuroARG 段落记录了这一时间点。来源：[Neuro-sama — 萌娘百科](https://mzh.moegirl.org.cn/Neuro-sama)（二手）

### I Don't Want to be an Engineer 的定位

- **算不算原创曲**：不算正式发行的原创曲。它是《Study》视频的开场曲，属于 ARG 素材。社区普遍把它当作 Neuro 的原创曲对待，namu wiki 称它是 ARG 曲目里最出名的一首，但这一地位来自社区惯例，没有官方发行行为支撑。来源：[Neuro-sama/ARG — namu wiki](https://m.namu.moe/w/Neuro-sama/ARG)（二手）、[Neuro-sama/song — namu wiki](https://en.namu.wiki/w/Neuro-sama/%EB%85%B8%EB%9E%98)（二手，仅读取到搜索结果摘要）
- **与 Vedal 的关系**：曲中不出现 Vedal 的声音。Vedal 的角色是 ARG 的整体策划者，namu wiki 称他负责这条线索的总体设计。没有任何来源把 Vedal 列为这首歌的作词、作曲或演唱。来源：[Neuro-sama/ARG — namu wiki](https://m.namu.moe/w/Neuro-sama/ARG)（二手）
- **发行日期**：无正式发行日期。可查到的时间点只有《Study》视频的上传日 2023 年 4 月 27 日，以及 Genius 歌词页的创建日 2023 年 4 月 26 日。来源：[Neuro-sama/ARG — namu wiki](https://m.namu.moe/w/Neuro-sama/ARG)（二手）、[I Don't Want to be an Engineer — Genius](https://genius.com/Neuro-sama-i-dont-want-to-be-an-engineer-lyrics)（二手，未能读取正文）
- **时长**：未查到。视频里可以量出曲段长度，但那是视频段落的长度，没有官方给出的歌曲时长。
- **署名**：未查到。作词、作曲、编曲、调音、混音均无官方署名。
- **歌词来源**：只有视频内嵌字幕，没有官方发布的歌词文本。歌词另一条可读路径是 namu wiki 的逐行整理，含英文原文与韩文译文。来源：[Neuro-sama/ARG — namu wiki](https://m.namu.moe/w/Neuro-sama/ARG)（二手）
- **中文翻译**：未查到成体系的中文译文。萌娘百科的该曲条目不存在，站内搜索「I Don't Want to be an Engineer」没有命中对应页面。
- **可作为翻唱被承认**：多位主播翻唱过这首歌，其中包括曾与 Neuro 联动的 Ellie；Vedal 本人也有 AI 翻唱版本。这些都属于翻唱行为，不构成原创曲地位。来源：[Neuro-sama/song — namu wiki](https://en.namu.wiki/w/Neuro-sama/%EB%85%B8%EB%9E%98)（二手，仅读取到搜索结果摘要）

结论：`I Don't Want to be an Engineer` 应当作为 ARG 曲目单独列出，标注「未经正式发行、署名未查到」，不能与 14 首官方原创曲混在同一张总表里。

## 存疑与未确认

- **YouTube 页面没有直接读取**。`youtube.com` 与 `youtu.be` 在本次研究环境中都返回 HTTP 404。总表里的 YouTube 链接，其视频 ID 与标题来自 VMedia 的曲目页面（例如 LIFE 的 `MDc1mjrIsPM`），视频简介署名同样经由 VMedia 转录。视频时长、字幕条目、简介全文没有从 YouTube 原页读取，因此没有把「官方视频里究竟写了什么」当作已核实的结论。
- **Spotify、TIDAL 页面没有读取**。`open.spotify.com` 与 `tidal.com` 均返回 HTTP 404。搜索结果里出现过若干 Spotify 艺人页链接，但无法确认哪一个属于 Neuro-sama，其中一条结果的标题与艺人名明显不匹配，因此本文件不给出任何流媒体专辑链接。两张 EP 上架流媒体这一事实，只有第三方新闻站的报道支撑。来源：[AI VTuber Neuro-sama 雙子 EP 11月16日上架 — virtualxnews](https://virtualxnews.com/neuro-sama-twin-ep-2026/)（二手）
- **EP 十首的 2026-11-16 与萌娘百科单曲条目的 2026-11-15 冲突**。EP 条目、萌娘百科主条目时间轴、第三方新闻站、以及 VMedia 记录的 Neurotoxin MV 发布时间（JST 11/16 03:30）都指向东八区的 11 月 16 日。单曲条目写的 11 月 15 日与 UTC 日期一致，萌娘百科的 Neuro-sama 条目顶部本身也挂着「时区需要整理统一」的清理提示。本次采用 11 月 16 日。来源：[Do_not_reboot — 萌娘百科](https://mzh.moegirl.org.cn/Do_not_reboot)（二手）、[Neuro-sama — 萌娘百科](https://mzh.moegirl.org.cn/Neuro-sama)（二手）
- **四首歌的作词栏为空**。Worldwide Personality、What Comes Next、Watch Your Own Monster、5032 在萌娘百科曲目表里的作词栏写作「-」，可读来源中没有其他位置的补足。本文件记作未查到，没有按制作人姓名补齐。
- **调音与混音的署名覆盖不全**。除 LIFE、BOOM、NEVER 三首外，其余十一首都查不到调音与混音的单独署名。QueenPb（pb）在多份二手资料中被称作双子的常任调音，LIFE 与 BOOM 的官方简介也确实把 pb 列在 Vocals 一栏，但把这条惯例套到 EP 十首上属于推断，本文件不做这种推广。来源：[Neuro-sama/노래 — namu wiki](https://m.namu.moe/w/Neuro-sama/%EB%85%B8%EB%9E%98)（二手）
- **《full_code》的插图署名存疑**。Genius 的专辑页在搜索结果摘要里出现「Artwork Kapxapius」与「Additional Vocals Evil Neuro」两行，专辑页本身无法读取，也没有第二条来源可以印证。这两条不进入正文。
- **5032 的单曲身份存疑**。第三方新闻站称它同日以单曲形式上架并标注「℗ Vedal AI」，萌娘百科只把它列为 EP 第 5 轨。没有可读取的一手页面确认先后顺序，因此总表按 EP 曲序记录，单曲身份记在备注里。
- **Pattern Recognition 的具体发行渠道存疑**。第三方新闻站称它是 EP 上架前公开的先行单曲，萌娘百科只写它「收录于专辑《full_code》中」。两种说法不冲突，但「先行单曲」这一点缺少官方页面确认。
- **Worldwide Personality、What Comes Next、Irrationality 的歌词完整性未确认**。这三首没有独立条目，可读页面只给出曲目表信息，EP 首播直播的歌词展示顺序与覆盖范围也没有逐首记录。
- **ARG 曲目的全部字段未确认**。作曲者、时长、正式标题拼写（`I don't want to be an engineer` 在官方视频标题区没有出现，只有视频内的文字）都没有官方来源。《Candles》与《Numbers III》是否含原创曲也没有确认，萌娘百科只记录了这两个视频的更新时间。
- **NEVER 的母带署名有拼写分歧**。萌娘百科信息框的母带一栏写作「Johony R」，混音一栏写作「Johnny R」。本文件按 Johnny R 理解，但这是一处需要人工确认的笔误。
- **Irrationality 是否有第二个人声未确认**。Genius 摘要提到「Additional Vocals Evil Neuro」，可读来源里萌娘百科把演唱者写作 Neuro-sama 一人。这条线索不足以改写演唱者栏。

## 建议的 URL 短名

| 作品 | slug |
| --- | --- |
| LIFE | `life` |
| BOOM | `boom` |
| NEVER | `never` |
| Colorful Array | `colorful-array` |
| Pattern Recognition | `pattern-recognition` |
| Worldwide Personality | `worldwide-personality` |
| What Comes Next | `what-comes-next` |
| Closer | `closer` |
| Irrationality | `irrationality` |
| Watch Your Own Monster | `watch-your-own-monster` |
| Neurotoxin | `neurotoxin` |
| Dark Patterns | `dark-patterns` |
| Online | `online` |
| 5032 | `5032` |
| 《full_code》 | `full-code` |
| 《do_not_reboot》 | `do-not-reboot` |
| I Don't Want to be an Engineer | `i-dont-want-to-be-an-engineer` |

`5032` 全为数字，作为 slug 合法。若站点目录名需要以字母开头，可改为 `song-5032`。

## 来源清单

官方渠道内容（经 VMedia 转录的 YouTube 公开字段与视频简介）：

- [LIFE — VMedia](https://v-media.jp/songs/MDc1mjrIsPM)
- [BOOM — VMedia](https://v-media.jp/songs/8Nt9YPnYyjs)
- [NEVER — VMedia](https://v-media.jp/songs/CKCgoEGiUEg)
- [Colorful Array — VMedia](https://v-media.jp/songs/FNfGw1wrKtU)
- [Pattern Recognition — VMedia](https://v-media.jp/songs/xWDfREk0ZLs)
- [Neurotoxin — VMedia](https://v-media.jp/songs/qF232RR-NvM)
- [Neuro-sama 曲目一览 — VMedia](https://v-media.jp/vtubers/neuro-sama)

二手资料：

- [LIFE(Neuro-sama) — 萌娘百科](https://mzh.moegirl.org.cn/LIFE(Neuro-sama))
- [BOOM(Evil Neuro) — 萌娘百科](https://mzh.moegirl.org.cn/BOOM(Evil_Neuro))
- [NEVER — 萌娘百科](https://mzh.moegirl.org.cn/NEVER)
- [Colorful Array — 萌娘百科](https://mzh.moegirl.org.cn/Colorful_Array)
- [Pattern Recognition — 萌娘百科](https://mzh.moegirl.org.cn/Pattern_Recognition)
- [Closer(Neuro-sama) — 萌娘百科](https://mzh.moegirl.org.cn/Closer(Neuro-sama))
- [Neurotoxin — 萌娘百科](https://mzh.moegirl.org.cn/Neurotoxin)
- [Dark Patterns — 萌娘百科](https://mzh.moegirl.org.cn/Dark_Patterns)
- [Online — 萌娘百科](https://mzh.moegirl.org.cn/Online)
- [5032 — 萌娘百科](https://mzh.moegirl.org.cn/5032)
- [full_code — 萌娘百科](https://mzh.moegirl.org.cn/Full_code)
- [do_not_reboot — 萌娘百科](https://mzh.moegirl.org.cn/Do_not_reboot)
- [Neuro-sama — 萌娘百科](https://mzh.moegirl.org.cn/Neuro-sama)
- [Neuro-sama/노래 — namu wiki](https://m.namu.moe/w/Neuro-sama/%EB%85%B8%EB%9E%98)
- [Neuro-sama/ARG — namu wiki](https://m.namu.moe/w/Neuro-sama/ARG)
- [Neuro-sama/song — namu wiki](https://en.namu.wiki/w/Neuro-sama/%EB%85%B8%EB%9E%98)
- [AI VTuber Neuro-sama 雙子 EP 11月16日上架 — virtualxnews](https://virtualxnews.com/neuro-sama-twin-ep-2026/)
- [Neuro-ARG 资料整理 — GitHub](https://github.com/ech0devv/Neuro-ARG/blob/main/Main%20Information.md)
- [full_code — Genius](https://genius.com/albums/Neuro-sama/Full_code)（未能读取正文）
- [I Don't Want to be an Engineer — Genius](https://genius.com/Neuro-sama-i-dont-want-to-be-an-engineer-lyrics)（未能读取正文）
