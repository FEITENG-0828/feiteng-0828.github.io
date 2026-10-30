# feiteng-0828.github.io

FEITENG 的个人知识库站点。纯静态页面，没有构建步骤，没有外部依赖。

## 仓库结构

- `index.html`：首页，卡片式分区入口
- `mcsr/index.html`：MCSR 分区占位页面
- `assets/css/site.css`：全部样式
- `assets/favicon.svg`：站点图标
- `CONTEXT.md`：领域词汇表
- `docs/research/tardis-palette.md`：TARDIS 外观配色研究
- `.nojekyll`：让 GitHub Pages 跳过 Jekyll 处理

## 本地预览

在仓库根目录执行：

```
python -m http.server 8080
```

然后打开 http://127.0.0.1:8080/ 。

## 部署

推送到 `main` 分支后，GitHub Pages 从仓库根目录直接发布静态文件。
