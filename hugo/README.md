# Hugo + Icy 博客

本仓库仅维护 Hugo 站点。旧 VitePress 工程已移除，`content/posts/` 是文章内容的唯一来源。主题使用内置的 `hugo-theme-icy`，新增文章放在对应分类目录下。以下命令均在仓库根目录运行。

## 环境要求

- Hugo Extended v0.158.0（与 CI 一致）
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

按现有分类，在 `hugo/content/posts/` 对应子目录下创建 Markdown 文件，并填写标题。例如网关文章放在 `hugo/content/posts/server/java/springcloud/gateway.md`：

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

仓库根目录的 `.github/workflows/deploy-hugo.yml` 是唯一的博客部署流程，监听 `main` 分支并支持手动触发。提交并推送改动后，CI 构建 `hugo/`，将 `hugo/public/` 发布到 GitHub Pages。构建产物与缓存不提交。

## 图片上传与引用

文章图片使用 Cloudflare R2 的 `blog-images` 存储桶，公共域名为 `https://img.cjy.cc.cd`。已迁移原图从仓库移除；`REMOTE_IMAGES.md` 保留来源追溯，`R2_IMAGES.json` 记录对象键、字节数及 SHA-256，便于回读核验。代码块中的示例图片 URL 保持原样。

本机已授权 Wrangler 时，可以用当前已验证的 Wrangler 3 上传：

```bash
pnpm dlx wrangler@3 r2 object put blog-images/blog/新文件名.png \
  --file /本机路径/图片.png \
  --content-type image/png \
  --cache-control "public, max-age=31536000, immutable"
```

Wrangler 是可选上传工具，不是 Hugo 构建依赖。图片格式变化时同步调整 `--content-type`。长期缓存的图片更新时使用新对象键，然后在文章中引用完整地址：

```markdown
![图片说明](https://img.cjy.cc.cd/blog/新文件名.png)
```

不要把令牌或上传密钥写入仓库。Icy 的媒体解析模板会直接保留该域名的图片 URL，避免构建时将图片重新下载到站点。头像、品牌字标、favicon 和主题图标继续由 Hugo 本地提供；字体沿用主题的系统字体配置，已移除无引用的旧 VitePress 字体文件。

主题源码：`https://github.com/DejavuMoe/hugo-theme-icy`

