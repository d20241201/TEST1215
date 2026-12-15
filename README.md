# TEST1215

# cloud1215 Demo

一个纯前端单页演示（零依赖、单文件），用于验证 **GitHub Pages + Cloudflare 自定义域名** 链路是否打通。
目标访问地址：<https://cloud1215.abrdns.com>

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 演示页面全部内容（HTML/CSS/JS 单文件，无外部依赖）：粒子网络背景、深浅主题、打字机标题、滚动动画、实时信息面板、交互实验室（粒子参数 + 渐变生成器） |
| `CNAME` | GitHub Pages 自定义域名，内容为 `cloud1215.abrdns.com` |

> 本地预览：双击 `index.html`，或 `python3 -m http.server 8080` 后访问 <http://localhost:8080>

## 部署到 GitHub Pages

1. 在 GitHub 新建一个**公开**仓库，例如 `cloud1215-demo`（私有仓库用 Pages 需要付费）。
2. 把本目录推上去：

   ```bash
   cd cloud1215-demo
   git init
   git add index.html CNAME
   git commit -m "feat: cloud1215 demo page"
   git branch -M main
   git remote add origin git@github.com:<你的用户名>/cloud1215-demo.git
   git push -u origin main
   ```

3. 仓库 **Settings → Pages**：
   - Source 选 `Deploy from a branch`
   - Branch 选 `main`，目录选 `/ (root)`，保存
4. 等 1~2 分钟，先确认默认地址可用：
   `https://<你的用户名>.github.io/cloud1215-demo/`
5. 在 **Settings → Pages → Custom domain** 填入 `cloud1215.abrdns.com` 并保存
   （仓库根目录已有 `CNAME` 文件，通常会自动带出来）。
6. 勾选 **Enforce HTTPS**（DNS 生效后才能勾上）。

## Cloudflare DNS 配置

你已经创建了 `cloud1215`，在 Cloudflare 的 DNS 里加一条记录：

| 类型 | 名称 | 内容 | 代理状态 |
| --- | --- | --- | --- |
| CNAME | `cloud1215` | `<你的用户名>.github.io` | 建议先 **DNS only（灰云）** |

- **灰云（DNS only）**：GitHub 自己签发证书，最省事，先验证通。
- **橙云（Proxied）**：Cloudflare 走代理，需把 SSL/TLS 模式设为 **Full (strict)**，
  否则容易 `重定向次数过多` 或 `526`。

> 注意：用 `CNAME` 指向 `xxx.github.io` 时，不要同时再指向 `username.github.io/仓库名`，只填主机名。

## 验证

```bash
# 解析
dig +short cloud1215.abrdns.com
# 证书与响应
curl -I https://cloud1215.abrdns.com
```

打开 <https://cloud1215.abrdns.com>，页面顶部出现 `ONLINE` 徽标、域名显示为
`cloud1215.abrdns.com`，即代表部署 + 解析全部成功。

## 常见问题

- **404**：仓库别名为 `main` 且 `/root` 未选对；或 Pages 还在构建。
- **证书报错 / 重定向循环**：Cloudflare SSL/TLS 改成 `Full (strict)`，或代理先切灰云。
- **改了内容没更新**：Pages 构建有延迟；强刷 `Ctrl/Cmd + Shift + R`。
