# 个人主页原型

这是为 IT 产品经理（赵坤）准备的响应式静态个人主页原型。

包含文件：

- `index.html` - 主页面
- `styles.css` - 基本样式

本地预览：

```bash
# 在项目根目录运行本地静态服务器（Python 3）
python -m http.server 8000
# 打开 http://localhost:8000/personal-site/
```

部署到 GitHub Pages（仓库已指定为 `zk87v5/personalpage`）：

1. 在 GitHub 仓库 `https://github.com/zk87v5/personalpage` 中将此项目推送到 `main` 分支。
2. 仓库根目录已包含 `.github/workflows/deploy.yml`，GitHub Actions 会在每次 push 到 `main` 时自动发布 `personal-site/` 文件夹到 `gh-pages` 分支。
3. 如果你希望直接使用 GitHub Pages，可以在仓库 Settings → Pages 中设置 `gh-pages` 分支作为发布源。
4. 等待几分钟后，站点将可在 `https://zk87v5.github.io/personalpage/` 访问。

使用 GitHub Actions 自动部署（已提供示例工作流）：

- 若使用 workflow 自动部署，请在仓库根目录下保留工作流文件（`.github/workflows/deploy.yml`），GH 会在 push 到 `main` 时自动部署到 `gh-pages` 分支并发布。

视觉与 SEO 优化（已应用）：

- 添加 SVG 头像与 favicon 占位。
- 为头像、按钮与项目卡片加入动画与悬停交互。
- 增加 Open Graph、Twitter Card 与 JSON-LD（结构化数据）用于提升社媒与搜索引擎展示效果。

快速命令（示例）：

```bash
git init
git add .
git commit -m "init personal site"
git branch -M main
git remote add origin git@github.com:yourname/personal-site.git
git push -u origin main
```

如需我替你把项目推到 GitHub 并配置 Pages，请授权我仓库名称与是否使用 GH Actions。
