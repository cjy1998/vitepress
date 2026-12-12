# DeepThinkSpace

个人技术博客，使用 Hugo + Icy 主题构建，通过 GitHub Pages 发布。文章图片存储在 Cloudflare R2，使用 `https://img.cjy.cc.cd` 分发。

博客地址：`https://cjy.cc.cd/`

## 本地预览

安装 Hugo Extended v0.158.0（与 CI 一致），在仓库根目录运行：

```bash
hugo server --source hugo
```

浏览器打开 `http://localhost:1313`。无需 Node.js、pnpm 或 npm 安装步骤。

## 构建与部署

```bash
hugo --source hugo --minify --cleanDestinationDir
```

输出目录为 `hugo/public/`。推送到 `main` 后，`.github/workflows/deploy-hugo.yml` 自动构建并发布到 GitHub Pages。

## 目录

- `hugo/content/posts/`：文章与分类页，是博客内容的唯一来源。
- `hugo/hugo.toml`：站点、菜单、作者与主题配置。
- `hugo/assets/`：头像、品牌字标和自定义样式。
- `hugo/static/`：GitHub Pages 域名配置等必要静态资源。
- `hugo/themes/icy/`：随仓库维护的主题，包含图标和 favicon。
- `hugo/REMOTE_IMAGES.md`：图片迁移记录。
- `hugo/R2_IMAGES.json`：已迁移图片的对象键、大小和 SHA-256 校验清单。

## 图片

文章直接引用 R2 公共地址，例如：

```markdown
![网格布局](https://img.cjy.cc.cd/blog/remote/27bcbe58352a.jpg)
```

存储桶为 `blog-images`。已迁移图片的本地副本不再参与构建；主题保留 R2 URL，不会重新下载并打包这些图片。上传凭据仅用于本机上传工具，不放入文章、主题或仓库。

图片采用长期缓存，更新图片时使用新文件名或新对象键。更多写作和上传说明见 [Hugo 使用说明](hugo/README.md)。

联系方式：`1404340013@qq.com`。
