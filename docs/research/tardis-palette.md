# TARDIS 外观配色研究

研究日期：2026-10-30

## 研究问题

本站首页是卡片式入口，配色采用 TARDIS（《Doctor Who》里的蓝色警亭）外观风格。本次研究要为这套外观确定一组可以直接写入 CSS 的颜色，并回答四个问题：

- TARDIS 外观的蓝色在官方资料中是否有指定的色号。
- 警亭各部件（窗户、标牌、顶灯、描边）的官方颜色描述是什么。
- 哪些屏幕色值可以追溯到可以核查的来源。
- 哪些颜色只能由设计推算得到，推算依据是什么。

需要的颜色类别：页面背景色、卡片主色、辅助亮蓝色、浅色文字、边框色、暖黄灯光色、深色描边色。

## 资料读取情况

本次研究完整读取了 16 个页面的正文，逐个提取事实。以下域名的页面在当前研究环境中无法读取，因此没有把它们的任何内容当作证据使用：`bbc.co.uk`、`bbc.com`、`en.wikipedia.org`、`colorxs.com`、`hextopms.com`、`mn.gov`、`tardis.wiki`。

`doctorwho.tv`、`pantone.com`、`rubbertoe.com`、`skewstudio.com`、`tardisbuilders.com`、`encycolorpedia.com` 可以正常读取。

BBC 域名不可读取这一点直接影响了结论：以 BBC 名义流传的说法在本文件中都按二手转述处理。

## 官方资料可以确认的事实

- TARDIS 的外观是一台蓝色的英国警察电话亭。Doctor Who 官方站点写的是 "Taking the form of a 1960s police box on the outside"，并在正文里称它为 "the blue police box"。来源：[What is the TARDIS?](https://www.doctorwho.tv/news-and-features/what-is-the-tardis)
- 它固定成警察亭外形，原因是变色龙电路（chameleon circuit）发生故障，官方表述为 "his chameleon circuit malfunctioned, leaving the TARDIS stuck as an old 1960s police telephone box"。来源：[What is the TARDIS?](https://www.doctorwho.tv/news-and-features/what-is-the-tardis)
- 官方角色页把 TARDIS 称为 "an impossible blue box"，并写明它 "stuck looking like a tall blue police box from 1960s England"。来源：[The TARDIS](https://www.doctorwho.tv/characters/the-TARDIS)
- Pantone 2955 C 登记在 Graphics 色彩系统、Solid Coated 色库，色彩家族归类为 Purple-Blue。来源：[PANTONE 2955 C](https://www.pantone.com/color-finder/2955-c)
- Pantone 官方页面声明网页上显示的颜色是电脑模拟，可能与 Pantone 认定的色彩标准不一致，页面本身不给出 sRGB 数值。来源：[PANTONE 2955 C](https://www.pantone.com/color-finder/2955-c)
- 剧中缩微 TARDIS 道具的制作记录由道具制作者本人给出：窗户是 3 毫米亚克力板正面贴磨砂膜，窗框用聚苯乙烯板激光切割，标牌用激光复合板蚀刻，蓝色部件用加入蓝色色浆的聚氨酯树脂浇注，成品再刷一层棕色颜料做旧。来源：[The Making of the Shrunken Tardis](https://www.rubbertoereplicas.com/making-a-shrunken-tardis)

窗框颜色、顶灯光色、标牌底色的描述见下一节的二手来源。

## 二手来源提供的近似色值

以下内容全部属于二手资料，无法由官方页面证实。

- **Pantone 2955 C 的屏幕近似值**。TARDIS Builders 的论坛帖子列出了从 Illustrator CS4 色板读取的数值：CMYK 100 / 83 / 33 / 20，RGB 0 / 58 / 105，即 `#003A69`；同一个帖子另引一个网站给出的 `#003B6F`。这些数值来自第三方色彩转换软件。来源：[Pantone 2955c 讨论帖](https://tardisbuilders.com/index.php?threads/pantone-2955c.4895/)
- **"BBC 确认过色号"这一说法的出处**。报道原文是 "the 12th Doctor's vessel was supposedly confirmed by BBC as Pantone 2955C"，措辞本身带 "supposedly"，并且没有给出 BBC 原始页面。来源：[Inverse 关于第 13 任博士 TARDIS 的报道](https://nc.inverse.com/article/38286-doctor-who-13th-doctor-tardis-season-11)
- **道具上出现过的另一个色号**。有帖子提到《Flatline》一集缩微 TARDIS 的图纸右下角标注 Pantone 654 C，图片取自道具工作室的社交页面。来源：[Capaldi Tardis paint colour](https://tardisbuilders.com/index.php?threads/capaldi-tardis-paint-colour.7368/)
- **顶部标牌的底色变化**。1963 年原始道具使用黑底白字的顶部标牌，后来的道具改为蓝底白字。来源：[Color of the "Police Public Call Box" sign](https://tardisbuilders.com/index.php?threads/color-of-the-police-public-call-box-sign.6722/)
- **真实警察亭的车身蓝**。车身蓝在 1950 年代中期为中等蓝配白色窗框，1960 年代转为极深蓝；顶部标牌底色长期保持稳定，Crich 博物馆那台的标牌最接近 Pantone 2745 C，灯座部位的色板 Pantone 653 C 接近英国标准 BS 381C 的 166 号 French Blue。来源：[Color of the "Police Public Call Box" sign](https://tardisbuilders.com/index.php?threads/color-of-the-police-public-call-box-sign.6722/)
- **顶灯的实物构成**。经典版顶灯使用带菲涅尔透镜的船用航行灯；新版顶灯是改装过的 Gardman 花园蜡烛灯。来源：[What is that lamp on the top of the TARDIS?](https://tardisbuilders.com/index.php?threads/what-is-that-lamp-on-the-top-of-the-tardis.1142/)
- **窗光的冷暖变化**。第 1 至第 4 季的窗光偏蓝白，2009 年特别篇转为琥珀色；第 13 任博士的新道具窗户为白色或浅灰色窗框，窗光为暖色。来源：[My Virtual TARDISes 第 3 页](https://tardisbuilders.com/index.php?threads/my-virtual-tardises.5723/page-3)、[JW Tardis 第 3 页](https://tardisbuilders.com/index.php?threads/jw-tardis.8151/page-3)
- **窗户的受光历史**。经典版窗户很少从内部点亮，多数时候被涂黑或保持磨砂；1996 年电影版开始点亮顶部标牌，标牌使用白炽灯背光。来源：[Were any of the classic series TARDIS-es windows lit from the inside?](https://tardisbuilders.com/index.php?threads/were-any-of-the-classic-series-tardis-es-windows-lit-from-the-inside.5470/)
- **第 13 任博士的说明牌**。门上说明牌改为白字黑底，与前几任的黑字白底相反。来源：[Inverse 关于第 13 任博士 TARDIS 的报道](https://nc.inverse.com/article/38286-doctor-who-13th-doctor-tardis-season-11)

## 最终色板

九个颜色，覆盖页面背景、卡片主色、辅助亮蓝、浅色文字、边框、暖黄灯光、深色描边。对比度按 WCAG 2.x 相对亮度公式计算；`#003A69` 搭配白色的计算结果是 11.61:1，与 encycolorpedia 公布的同一组数值一致，可以作为算法校验。

- **页面背景色** `#0B141E`。用途：全站页面底色。依据：由卡片主色的色相 207° 推得，色相移到 212°、明度降到 8%，保持整页与主色同色系。对比度：对正文文字 15.5:1。
- **卡片主色（TARDIS 蓝）** `#003A69`。用途：卡片背景、区块主色。依据：Pantone 2955 C 的屏幕近似值，来自第三方转换数值。对比度：对白色 11.61:1，对本方案正文文字 9.71:1。
- **卡片提亮色** `#0A4B80`。用途：卡片悬停、选中状态、次级区块。依据：把 `#003A69` 的明度从 21% 提到 27%，色相保持 207°。对比度：对正文文字 7.53:1。
- **冰蓝强调色** `#A0CDEE`。用途：链接、聚焦环、图标、标签描边。依据：在卡片主色的色相基础上取 205°，明度提到 78%，饱和度 70%，得到偏冷的亮蓝。对比度：在卡片上 6.89:1，在页面背景上 11:1。
- **正文文字色** `#DEEDF7`。用途：标题与正文。依据：取自标牌白色的冷调浅白，向卡片主色的色相偏移，色相 204°、明度 92%，避免纯白在深蓝底上过亮。对比度：在卡片上 9.71:1。
- **次要文字色** `#9FB6CA`。用途：说明文字、元信息、时间戳。依据：由正文文字降低明度到 71%、饱和度降到 29% 得到。对比度：在卡片上 5.54:1，满足 AA 级正文要求。
- **边框色** `#1C2E40`。用途：卡片分隔线、非交互边框。依据：色相 210°、明度 18% 的暗蓝色线条，与页面背景同族。对比度：对页面背景 1.34:1，只适合装饰性线条。
- **暖黄灯光色** `#FFB84D`。用途：顶灯高光、悬停时的指示灯、强调数字与徽标。依据：顶灯为灯笼内白炽灯光源，窗光在部分版本呈琥珀色，取色相 36°、明度 65% 的暖黄作为推算值。对比度：在卡片上 6.75:1。
- **描边黑色** `#050A10`。用途：标牌外描边、卡片外框、阴影基色。依据：色相 213°、明度 4% 的近黑色，对应标牌与门牌的黑色边框。对比度：对页面背景 1.07:1，仅作描边。

## CSS 变量清单

```css
:root {
  --tardis-bg: #0b141e;
  --tardis-blue: #003a69;
  --tardis-blue-raised: #0a4b80;
  --tardis-ice: #a0cdee;
  --tardis-text: #deedf7;
  --tardis-text-dim: #9fb6ca;
  --tardis-line: #1c2e40;
  --tardis-lamp: #ffb84d;
  --tardis-ink: #050a10;
}
```

## 无法确认的事项

- **没有公开的官方色号文件**。Doctor Who 官方站点只描述外观为蓝色警亭，没有给出任何色号或色值。Pantone 官网只登记 2955 C 的色彩系统归属，不提供 sRGB 换算，并声明网页显示为模拟。
- **"BBC 确认 TARDIS 蓝为 Pantone 2955 C"缺少原始出处**。这条说法出现在新闻报道与模型制作论坛里，措辞为 "supposedly"，没有 BBC 页面链接。本次研究无法读取 BBC 域名，无法进一步核实。
- **Pantone 2955 C 的屏幕值在第三方之间存在分歧**。可以读到的转换结果有 `#003A69`（RGB 0 / 58 / 105）与 `#003B6F`，两个数值的差别肉眼看很小。本方案采用 `#003A69`。
- **官方品牌色彩规范存在但未公开**。承接 BBC Studios 的 Doctor Who 包装设计系统的代理商在其案例页说明，他们为合作方编写了品牌指引，并强调"guidelines for partners"。这些指引没有公开下载地址。来源：[Doctor Who 设计系统案例](https://skewstudio.com/work/doctor-who-2)
- **顶灯与窗光的颜色随剧集版本变化**。经典版顶灯有蓝色旋转灯与暖白灯两种，第 1 至第 4 季窗光偏蓝白，2009 年特别篇转琥珀，第 13 任博士时期窗框为白色或浅灰色。色板里的暖黄是设计强调色，取值为推算结果。
- **本方案对应 2005 年之后的新版道具外观**。1963 年原始道具的蓝色更深，顶部标牌为黑底白字；若后续要还原经典版外观，`--tardis-blue` 与标牌配色都需要另取一组深色值。

## 来源清单

官方站点与制作方资料：

- [What is the TARDIS? — doctorwho.tv](https://www.doctorwho.tv/news-and-features/what-is-the-tardis)
- [The TARDIS — doctorwho.tv](https://www.doctorwho.tv/characters/the-TARDIS)
- [First Doctor's TARDIS materializes for Doctor Who Experience birthday — doctorwho.tv](https://www.doctorwho.tv/news-and-features/first-doctors-tardis-materializes-for-doctor-who-experience-birthday)
- [PANTONE 2955 C — pantone.com](https://www.pantone.com/color-finder/2955-c)
- [PANTONE 2955 C（亚太区页面）— pantone.com](https://www.pantone.com/hk/en-hk/color-finder/2955-c)
- [The Making of the Shrunken Tardis — rubbertoereplicas.com](https://www.rubbertoereplicas.com/making-a-shrunken-tardis)
- [Doctor Who 设计系统案例 — skewstudio.com](https://skewstudio.com/work/doctor-who-2)

二手资料：

- [New 'Doctor Who' TARDIS Has Reverted Back to an Earlier Version — Inverse](https://nc.inverse.com/article/38286-doctor-who-13th-doctor-tardis-season-11)
- [Pantone 2955c — TARDIS Builders](https://tardisbuilders.com/index.php?threads/pantone-2955c.4895/)
- [Capaldi Tardis paint colour — TARDIS Builders](https://tardisbuilders.com/index.php?threads/capaldi-tardis-paint-colour.7368/)
- [Color of the "Police Public Call Box" sign — TARDIS Builders](https://tardisbuilders.com/index.php?threads/color-of-the-police-public-call-box-sign.6722/)
- [What is that lamp on the top of the TARDIS? — TARDIS Builders](https://tardisbuilders.com/index.php?threads/what-is-that-lamp-on-the-top-of-the-tardis.1142/)
- [My Virtual TARDISes 第 3 页 — TARDIS Builders](https://tardisbuilders.com/index.php?threads/my-virtual-tardises.5723/page-3)
- [JW Tardis 第 3 页 — TARDIS Builders](https://tardisbuilders.com/index.php?threads/jw-tardis.8151/page-3)
- [Were any of the classic series TARDIS-es windows lit from the inside? — TARDIS Builders](https://tardisbuilders.com/index.php?threads/were-any-of-the-classic-series-tardis-es-windows-lit-from-the-inside.5470/)

色彩换算与对比度：

- [Hex color code #003a69 — encycolorpedia](https://encycolorpedia.com/003a69)
