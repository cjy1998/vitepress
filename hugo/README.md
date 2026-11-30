# Hugo + Icy 博客

原 VitePress 站点保留在 `docs/`，Hugo 版本位于本目录。当前主题严格使用 `hugo-theme-icy`，不使用 PaperMod 兼容样式。文章内容按原 `docs/` 的目录分类迁入 `content/posts/` 对应子目录；原目录中的 Markdown 文件不会被自动同步，新增文章需放到对应分类目录下。

## 环境要求

- Hugo v0.158.0 或更高版本
- 主题 Icy（已内置在 `themes/icy`，无需子模块）

## 本地运行

```bash
hugo server --source hugo
```

浏览器访问 `http://localhost:1313`。

## 构建

```bash
hugo --source hugo --minify --cleanDestinationDir
```

静态文件生成在 `hugo/public/`。

## 新增文章

按 `docs/` 的分类，在 `hugo/content/posts/` 对应子目录下创建 Markdown 文件，并填写标题。例如网关文章放在 `content/posts/server/java/springcloud/gateway.md`：

```toml
+++
title = "文章标题"
date = 2026-11-26
original = false
copyright = false
hiddenInHomeList = false
tags = ["标签"]
+++
```

顶部菜单在 `hugo.toml` 中维护。顶部手写艺术字使用 `assets/dts-wordmark.svg`，鼠标悬停时显示与头像一致的铜色渐变；首页作者区使用 `assets/avatar.png`，昵称和座右铭在 `hugo.toml` 的 `params.home` / `params.author` 中修改。文章目录统一只显示二级标题，长标题自动换行；当前版本已按原文章目录自动生成标签，`/tags/` 为标签索引页。分类目录中的 `index.md` 若同时作为目录页和正文存在，需改名为 `_index.md`；旧平铺 URL 通过 front matter 的 `aliases` 保持可访问。原 VitePress 的 `api-examples.md`、`markdown-examples.md` 是模板示例页，旧首页 hero 与 5 个卡片导航也不再迁移；文章内自定义组件已改为 Hugo 可用的链接，详见 `CUSTOM_COMPONENTS.md`。无需登录、数据库或常驻服务器，部署继续使用 GitHub Pages。

## 部署

仓库根目录的 `.github/workflows/deploy-hugo.yml` 是正式的 Hugo 构建和 GitHub Pages 发布流程，已监听 `main` 分支；`.github/workflows/deploy.yml` 为旧 VitePress 部署配置，已停用，仅保留作历史参考。注意：`hugo/` 与两个工作流文件当前仍是本地未跟踪/已修改状态，需要由你提交并推送到 `main` 后，CI 才会看到它们。

文章外链图片已抓取到 `static/images/remote/`，正文统一改成本地 `/images/remote/...` 引用；`REMOTE_IMAGES.md` 记录原 URL 与本地文件的对应关系。代码块里的示例图片 URL 保持原样，不作为文章图片抓取。

主题源码：`https://github.com/DejavuMoe/hugo-theme-icy`

