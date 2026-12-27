# 战锤盒 · WH40K 战术终端

单文件 HTML 小游戏：势力图鉴、军表构筑、攻击模拟器、俯视战略地图对局、战役链、失落世界征服与战团运营。打开 `index.html` 即可离线游玩，存档保存在浏览器 localStorage。

## 在线部署

仓库根目录即静态站点（`index.html`），同时兼容 GitHub Pages 与 Cloudflare。

### GitHub Pages

仓库 Settings → Pages → Source 选 **Deploy from a branch**，分支 `main`、目录 `/ (root)`。地址：https://nakemer.github.io/wh40k-tactical-terminal/

### Cloudflare（Workers 静态资源）

仓库已带 `wrangler.toml`（`[assets] directory = "."`）和 `.assetsignore`（排除 wrangler.toml、README 等非站点文件）。两种部署法：

1. **控制台自动部署**：Cloudflare 控制台 → Workers & Pages → 创建 → 连接 GitHub 仓库 `nakemer/wh40k-tactical-terminal`，构建命令留空，部署命令 `npx wrangler deploy`，之后每次 push 自动部署。
2. **本地部署**：克隆仓库后运行 `npx wrangler login` 登录，再 `npx wrangler deploy`，会得到 `*.workers.dev` 地址。

> 非官方粉丝项目，与 Games Workshop 无关。Warhammer 40,000 及相关名称为 Games Workshop 的商标；本项目中的规则与数值多为参考值，非官方 Codex 原文。
