# TEST1215

# 我的学习导航 · 阅读观影记录

个人学习与生活导航网站（纯前端、零依赖、单文件），云端同步。
在线地址：<https://cloud1215.abrdns.com>

## 版块与功能

| 版块 | 说明 |
| --- | --- |
| 💻 计算机学习导航 | 前端 / 后端 / 算法 / AI/机器学习 / 系统与网络 / 数据库 / 运维部署 / 开发工具 |
| 📈 经济学学习导航 | 入门原理 / 微观 / 宏观 / 金融投资 / 计量数据 / 商业管理 / 经济史思想史 / 资讯数据源 |
| 🎮 娱乐导航 | 视频 / 影视 / 音乐 / 游戏 / 动漫 / 社区阅读 / 体育 / 趣味 |
| 📚 阅读记录 | 书籍：作者、想读/在读/已读、1~5 星评分、标签、日期、链接、笔记 |
| 🎬 观影记录 | 电影/剧集：导演主演、想看/在看/已看、1~5 星评分、标签、日期、链接、短评 |
| 通用 | 每板块独立搜索 / 分类筛选 / 收藏置顶 / 访问计数；数据云端同步（Supabase）+ 本地缓存；导入导出 JSON、补充推荐链接、恢复默认 |

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 全部页面逻辑与样式（HTML/CSS/JS 单文件，无外部依赖） |
| `CNAME` | GitHub Pages 自定义域名：`cloud1215.abrdns.com` |

> 本地预览：双击 `index.html`，或 `python3 -m http.server 8080` 后访问 <http://localhost:8080>
> 数据迁移：已接入 Supabase 云端同步，多设备自动同步；也可用页面底部「导出 / 导入 JSON」手动备份。
> 云端表为 `public.study_state`（单行 `id = 'default'`，`links`/`records` 为 jsonb）；前端使用 publishable key。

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

## Cloudflare DNS 配置（已配置）

页面实际挂载在子域 `cloud1215.abrdns.com`，Cloudflare 里用 4 条 A 记录指向 GitHub Pages：

| 类型 | 名称 | 内容 |
| --- | --- | --- |
| A | `cloud1215` | `185.199.108.153` |
| A | `cloud1215` | `185.199.109.153` |
| A | `cloud1215` | `185.199.110.153` |
| A | `cloud1215` | `185.199.111.153` |

- 建议先用 **DNS only（灰云）**；若改橙云代理，SSL/TLS 模式必须为 **Full (strict)**。
- 根域（`@`）不能用 CNAME，只能用 A / AAAA 记录。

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
