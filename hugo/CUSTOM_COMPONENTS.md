# 自定义组件与特殊语法处理记录

原始 VitePress 文章中的自定义组件和特殊语法已按 Icy 主题改写；代码块里的框架示例标签保持原样，由 Hugo 转义显示，不属于自定义组件。

## 已改写

- `posts/everyday/interview/_index.md`：18 个 `<Card>` 导航改为 Markdown 图片链接，映射到 `/posts/everyday/interview/*/`；没有对应文章的 `uniapp` 项已移除。
- `posts/everyday/skill/_index.md`：清理注释掉的卡片，只保留 `git常见问题` 入口，链接改为 `/posts/everyday/skill/git/`。
- `posts/react/nextjs/_index.md`：3 个 `<Card>` 改为 Markdown 图片链接，映射到 `/posts/react/nextjs/base/`、`/posts/react/nextjs/nextauth/`、`/posts/react/nextjs/postgresql/`。
- `posts/server/java/springboot/base.md`：3 个 `<ArticleCard>` 改为“相关阅读”Markdown 链接，含 `/posts/server/java/springboot/validation/#全局异常处理` 锚点。
- `posts/wechat/_index.md`：`./01`–`./04` 改为分类目录下的 `/posts/wechat/01/`–`/posts/wechat/04/`。
- `posts/react/nextjs/base.md`：3 个 `./note.html#...` 改为 `/posts/react/nextjs/note/#...`。
- `posts/server-node-nestjs-base.md`：`:::info` 改为 Markdown 引用；`lake-collapse` 裸 `<details>` 改为 Icy `details` shortcode；`<font>` 样式标签改为普通 Markdown 文本。
- `posts/server-database-prisma-selector.md`：`<aside>` 提示块改为 Markdown 引用。

## 保留说明

- 文章围栏代码块中的 `<script>`、`<iframe>`、`<template>`、`<div>` 等是技术示例，Hugo 会转义为 `&lt;...`，不会作为真实 HTML 执行，因此不改写。
- 原 VitePress 首页 hero、5 个 `<Card>` 快捷入口，以及 `api-examples.md`、`markdown-examples.md` 模板示例页未迁入 Hugo；Hugo 首页由 Icy 主题和 `hugo.toml` 的 `params.home` 生成。旧工程已删除，文章仅在 `hugo/content/posts/` 维护。现有 `aliases` 主要兼容 Hugo 重组前的 `/posts/...` 平铺路径，不代表所有 VitePress 旧 URL 都有重定向。
- `hugo.toml` 已关闭 `markup.goldmark.renderer.unsafe`，避免正文注入未知裸标签。
