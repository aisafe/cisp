# CISPBOOK

面向网络安全认证学习者的中文学习与模拟考试平台。当前发布版本为 **0.7.3**。

## GitHub Pages 部署

Pages 静态站点已解压到仓库根目录：

```text
/
├── index.html
├── 404.html
├── manifest.webmanifest
├── sw.js
├── .nojekyll
├── .github/workflows/pages.yml
└── releases/
    └── CISPBOOK-0.7.3-Secure-Server-Publish.tar.gz
```

`.github/workflows/pages.yml` 会在推送到 `main` 后校验根目录发布文件，并只将站点文件打包部署，不会将服务器镜像发布到 Pages。

在仓库 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。自定义域名配置为 `www.cispbook.com`，并由 `CNAME` 文件保留；DNS 指向 GitHub Pages 且证书就绪后，可通过 HTTPS 访问：

<https://www.cispbook.com/>

## 能力与安全边界

- Pages 是纯静态前端；学习数据默认保存在浏览器。
- Supabase 如需配置，只使用公开的 Publishable/anon Key；严禁将 `service_role`、Secret Key、数据库密码或 AI 密钥放进仓库。
- 需要 FastAPI 服务端时，使用 `releases/CISPBOOK-0.7.3-Secure-Server-Publish.tar.gz` 中的 Docker 镜像和 Compose 部署配置。
- 服务器密钥必须在目标主机创建并通过 Secret 文件挂载，不能放入此公开仓库。
- 正式部署需要 HTTPS 反向代理。Pages 不提供服务端 API，也不会运行 Docker 镜像。
