# 部署总服务器（Cloudflare Workers）

以下示例使用 Node.js 24、Wrangler 4 和 POSIX shell；Windows 下可用 PowerShell 等价命令。域名解析、TLS 证书、防火墙、反向代理、NTP 和持久磁盘由运维自行维护。已有生产环境升级请先阅读 [[备份、升级迁移与密钥轮换|Upgrade-and-Maintenance]]。

## 1. 全新部署

你可以直接克隆仓库进入 `server/` 目录，或从 GitHub Releases 下载并解压 `installer-gateway-worker.zip` 后进入 `installer-gateway/` 目录。两种方式目录结构一致。

`wrangler.example.toml` 只包含基础设施绑定，**不要将任何业务参数写入 `[vars]`**。

```sh
# 仓库内执行: cd server
# Release 包解压后执行: cd installer-gateway

wrangler login
wrangler d1 create download-releases
cp wrangler.example.toml wrangler.toml
# 编辑 wrangler.toml，将 database_id 替换为上一步返回的实际 ID，并核对 Worker 名称与路由

wrangler d1 execute download-releases --remote --file=sql/releases.sql
wrangler d1 execute download-releases --remote --file=sql/management.sql
wrangler deploy --dry-run
wrangler deploy
wrangler secret put RELEASE_ADMIN_TOKEN
```

部署注意事项：

- 保留原有 `AUTHORITY` 的 SQLite 类迁移（`[[migrations]]`）、`ASSETS` 静态资源绑定和每 5 分钟 Cron（`*/5 * * * *`）。
- 使用密码管理器生成至少 32 随机字节的管理员密钥（如 `openssl rand -hex 32`），**不要与节点密钥复用**。通过 `wrangler secret put` 交互输入，不要在命令行参数中传值。设置前所有管理接口拒绝访问。
- 为 Worker 绑定自定义 HTTPS 域名；建议再用 Cloudflare Access 保护 `/admin` 管理入口，同时放行发布流水线与 `/api/node/` 节点接口。
- 禁止 CDN 缓存 API、授权 URL 和 `/admin`，避免在日志中记录请求体、`Authorization`、`Cookie` 和 `/d/` 路径。

## 2. 本地开发

仅将 `RELEASE_ADMIN_TOKEN` 写入 `server/.dev.vars`，使用 `--local` 替代 `--remote` 初始化隔离 D1，再运行 `wrangler dev`：

```sh
cd server
cp .dev.vars.example .dev.vars
# 编辑 .dev.vars 填入本地测试用密钥
wrangler d1 execute download-releases --local --file=sql/releases.sql
wrangler d1 execute download-releases --local --file=sql/management.sql
wrangler dev
```

不要与节点共享工作目录、`.env` 或生产数据库。使用 `localhost` 或本地受信 HTTPS 访问后台，确保浏览器允许 Secure Cookie。正式版 Go 下载节点始终要求 HTTPS 中心地址。

## 3. 后台初始化向导

1. **登录后台**：访问 `/admin`，使用 `RELEASE_ADMIN_TOKEN` 登录。会话 Cookie 为 `__Host-gateway`（`HttpOnly; Secure; SameSite=Strict`，绝对期限 8 小时），D1 仅保存摘要。登录按来源 IP 限制为 10 分钟内 8 次尝试，成功后清零；退出使当前会话失效；跨站写请求不接受 Cookie。
2. **创建产品**：填写产品标识（如 `client`）和公开仓库 `owner/repository`。首个启用产品会自动设为默认；停用默认产品前须先指定其他默认产品。产品标识及已登记版本来源不可改写。
3. **配置验证码**：在 Turnstile 或 hCaptcha 控制台允许中心域名，填入 Site Key、Secret Key 和不含协议及端口的验证域名。至少启用一种；均未启用时仅提供 GitHub 直链。留空 Secret Key 保持不变，清空 Site Key 暂停该方式。私钥在 D1 中以 HKDF-SHA-256 派生 AES-256-GCM 密钥加密存储（每次随机盐和 IV），管理 API 只返回是否已设置。
4. **确认下载策略**：检查 IP 滚动签发上限（默认 5/分钟、20/小时、50/天）、每 IP 并发、地域、海外跳转与有效期。地域默认 `CN`（逗号分隔，`*` 表示无限制）。节点地域与全局地域取交集，空交集一律拒绝。海外跳转与节点地域独立：若允许海外节点下载并希望展示选择页，需关闭海外自动跳转。
5. **检查系统设置**：核对默认监听地址、代理 CIDR、心跳、同步、记录间隔和超时。节点单独覆盖值优先，留空继承全局，再回退安全默认值。默认心跳 30 秒、超时 90 秒，建议超时大于两倍心跳。
6. **创建下载节点**：输入节点独立 HTTPS 源地址（不带路径），分配产品，复制或下载生成的 `.env`。**节点密钥只显示一次**，丢失需重置。所有后台写操作均携带配置版本号（`If-Match`），并发冲突返回 `409`，刷新核对后重试。

下一步：[[部署下载服务器（Go 节点）|Deploy-Node]]。
