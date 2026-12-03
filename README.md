# asdljl.github.io · 作品集

个人作品集，作为所有作品的统一入口。纯静态单页（`index.html`），无构建步骤、无依赖、无追踪，推到 `main` 分支由 GitHub Pages 直接托管。

- 站点：https://asdljl.github.io
- 分类：**软件类**（`data-cat="software"`）/ **网站类**（`data-cat="web"`）

## 新增一个作品

打开 `index.html`，找到 `<div class="grid" id="grid">` 里标注 `===== 作品卡片模板 =====` 的位置，复制整段 `<article class="work fade" data-cat="software">…</article>`，改掉这几处即可：

| 位置 | 改什么 |
| --- | --- |
| `data-cat` | `software` 或 `web`（决定归到哪个分类，筛选按钮的计数会自动重算） |
| `<a class="cover" href="…">` | 点封面要跳去的地址 |
| `<img src="assets/cover-xxx.png">` | 封面图，建议 16:9、宽 1200px 以内，放进 `assets/` |
| `<span class="badge">软件</span>` | 徽章文字；网站类记得同时把 class 改成 `badge badge-web` |
| `<h3>` / `.sub` / `.desc` | 名称、一句话说明、两三行介绍 |
| `.tech li` | 技术栈标签，一个 `<li>` 一个 |
| `.links` 里的 `<a>` | 下载 / 官网 / 源码 / 更新日志，按需删减 |
| `data-repo="owner/repo"` | 填对仓库名后，页面会自动读取该仓库最新 Release，把版本号填到右下角、把下载按钮指向 `.exe` 直链 |

保存后 `git commit` + `git push`，Pages 会自动重新发布（约 30 秒）。

> 只做网站类作品时，记得把分类筛选里的「网站类 0」变成真实数量 —— 不需要手动改，脚本按卡片计算。
> 某个分类下没有作品时，页面会显示一张「这里还空着」的虚线占位卡，不需要额外处理。

## 本地预览

```bash
python -m http.server 4400
# 打开 http://127.0.0.1:4400/index.html
```

直接双击 `index.html` 也能看，只是 `@font-face` 与 `fetch` 在 `file://` 下会被浏览器拦，字体与版本号可能不生效。

## 维护备注

- 字体：`assets/zpix.ttf`（Zpix 像素字体，SIL OFL），字号统一用 12 的倍数额外清晰。
- 封面图：`assets/cover-git-assistant.png` 为真实界面截图；`assets/cover-workbench.jpg` 为像素插画。
- 版本号与下载链接来自 GitHub API，有 10 分钟 localStorage 缓存，避免频繁请求被限流；取不到时按钮退回 `releases/latest`。
  - **注意**：匿名调用 `api.github.com` 的配额是每 IP 每小时 60 次，共享出口 IP（公司网络、公共代理）很容易被用光。被限流时页面显示「最新版」并让按钮跳转到 Releases 页，功能不受影响，只是拿不到 `.exe` 直链。
  - 想让下载永远是直链且不受限流影响：每次发版时给 Release 额外传一份固定文件名的副本（如 `GitAssistant-Setup.exe`），然后把按钮写死成 `https://github.com/<owner>/<repo>/releases/latest/download/GitAssistant-Setup.exe`。
- 署名、简介、联系方式都在 `index.html` 里直接改文字即可，没有外置配置文件。
