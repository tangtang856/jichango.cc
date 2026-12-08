# jichango.cc 纯静态 HTML + CSS 站点部署与维护说明

## 1. 架构特点

- **纯 HTML5 + 原生 CSS3**：零构建器、零外部 JS 框架、零数据库依赖，全站仅 1 个样式文件 `css/style.css` 与本地 SVG 配图 `images/*.svg`。
- **严格相对路径**：全站所有 CSS、图片与站内链接均采用相对路径（如 `css/style.css`、`../css/style.css`、`recommend/index.html`、`../index.html`），无任何 `/` 开头的根绝对路径，**本地直接双击 `index.html`（`file://` 协议）与部署上线均可正常加载与跳转**。

## 2. 本地预览方式

- **直接双击预览**：在文件管理器中直接双击根目录 `index.html` 或任意子目录 `.html` 文件即可在浏览器中完整浏览与跳转。
- **本地静态服务预览（可选）**：可在根目录运行任意静态 HTTP 服务（如 `python -m http.server 8000` 或 Nginx）。

## 3. 部署到 `jichango.cc`

将整个目录上传至任意静态托管平台（Cloudflare Pages、GitHub Pages、Vercel）或自有 Nginx / Apache / Caddy 服务器站点根目录即可。

- Nginx 建议添加 `error_page 404 /404.html;`。
- 上线后向 Google Search Console 与 Bing Webmaster Tools 提交 `https://jichango.cc/sitemap.xml`。

## 4. 页面访问路径清单

| 页面 / 栏目 | 文件路径 |
| :--- | :--- |
| 首页 | `index.html` |
| 机场推荐栏目 | `recommend/index.html` |
| 机场排行栏目 | `ranking/index.html` |
| 机场测评栏目 | `review/index.html` |
| 知识库栏目 | `knowledge/index.html` |
| 使用教程栏目 | `tutorials/index.html` |
| 博客文章栏目 | `articles/index.html` |
| 关于 / 联系 / 隐私说明 | `about.html`、`contact.html`、`privacy.html` |
| 404 页面 | `404.html` |
| 站点地图 / Robots | `sitemap.xml`、`robots.txt` |
