# feiteng-0828.github.io

FEITENG 的个人知识库站点。纯静态页面，没有构建步骤，没有外部依赖。

MCSR 分区收录《Ultimate Minecraft Speedrun Guide》的中文翻译，共 7 章，已全部完成。

Neuro 分区收录 Neuro-sama 与 Evil Neuro 原创歌曲的歌词与中文翻译，全部 14 首。

## 仓库结构

- `index.html`：首页，卡片式分区入口
- `mcsr/index.html`：MCSR 指南目录页面
- `mcsr/chapter-0/index.html`：指南第 0 章译文
- `mcsr/chapter-1/index.html`：指南第 1 章译文
- `mcsr/chapter-2/index.html`：指南第 2 章译文
- `mcsr/chapter-3/index.html`：指南第 3 章译文
- `mcsr/chapter-4/index.html`：指南第 4 章译文
- `mcsr/chapter-5/index.html`：指南第 5 章译文
- `mcsr/chapter-6/index.html`：指南第 6 章译文
- `mcsr/glossary/index.html`：指南术语表
- `neuro/index.html`：Neuro 分区曲库索引
- `neuro/<slug>/index.html`：Neuro 歌曲页面，共 14 首（life、boom、never、colorful-array、pattern-recognition、worldwide-personality、what-comes-next、closer、irrationality、watch-your-own-monster、neurotoxin、dark-patterns、online、5032）
- `assets/site/site.css`：全部样式
- `assets/site/favicon.svg`：站点图标
- `assets/mcsr/`：指南使用的本地媒体文件，按章节分目录，图片为 WebP，视频为 MP4
- `CONTEXT.md`：领域词汇表
- `docs/research/tardis-palette.md`：TARDIS 外观配色研究
- `docs/research/minecraft-dark-palette.md`：Minecraft 深色界面配色研究
- `docs/research/neuro-song-catalog.md`：Neuro 原创曲库研究
- `docs/research/neuro-palette.md`：Neuro 分区配色研究
- `.nojekyll`：让 GitHub Pages 跳过 Jekyll 处理

## 页面配色

首页与分区入口使用 TARDIS 外观配色。MCSR 指南页面使用 Minecraft 深色主题，章节页面按对应维度更换背景与强调色：序章用深板岩，环境准备章用草绿，主世界章用天空蓝，下界两章分别用下界岩与黑石，要塞章用要塞灰，末地章用紫珀色。Neuro 分区使用粉紫主题，Evil Neuro 的歌曲页面改用猩红强调色。

## 本地预览

在仓库根目录执行：

```
python -m http.server 8080
```

然后打开 http://127.0.0.1:8080/ 。

## 部署

推送到 `main` 分支后，GitHub Pages 从仓库根目录直接发布静态文件。
