# 上线前检查清单与安全提示

## 1. 上线前检查清单

完成部署后，建议按以下清单独立验收（**切勿使用线上密钥运行自动化测试**）：

- [ ] 真实域名解析、HTTPS / TLS 证书、Cloudflare D1 / DO / Cron 绑定与 Access 规则
- [ ] Turnstile / hCaptcha 控制台允许域名配置，以及验证成功与失败路径
- [ ] 真实 GitHub Releases 下载与海外自动重定向
- [ ] 中国大陆与海外 IP 访问、Caddy / Nginx 反向代理与 `X-Real-IP` 校验
- [ ] `HEAD` 不扣量、单 `Range` 断点续传与 3 倍累计流量上限
- [ ] 中心断网、节点重启后的授权恢复与结算重传
- [ ] 已有生产升级前在隔离副本完成迁移与回退演练

## 2. 安全提示

- 不要将真实密钥、私有迁移输入、SQLite 数据库、备份文件、验证码结果或已签发的下载 URL 提交到仓库。
- 管理员密钥与各节点密钥严格分离，节点密钥重置或解绑后及时更新 `.env` 并清理旧文件。
- 禁止 CDN 缓存 `/admin`、`/api/` 与 `/d/`，避免在反向代理或平台日志中记录请求体、`Authorization`、`Cookie` 与 `/d/` 路径。
- 线上迁移前务必在隔离副本完整演练，切勿直接对产生新流量的数据库回滚旧快照。

## 3. 数据署名

IP 地理位置数据来源：[IP Geolocation by DB-IP](https://db-ip.com/)，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可，随包分发时请保留署名。
