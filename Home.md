# Installer Gateway 文档

面向开源作者的**中国大陆安装包下载加速与防刷流量网关**完整文档。

当你的开源项目把二进制安装包托管在 GitHub Releases 上时，大陆用户下载往往较慢甚至中断。Installer Gateway 让你自建轻量下载节点提升大陆用户下载速度，同时防止恶意用户刷爆流量：

- **海外用户零消耗**：默认直接 `302` 跳转到 GitHub Releases 原链，不占用加速节点流量。
- **控制面与流量面分离**：总服务器运行在 Cloudflare Worker 上（免费/低成本即可承载），只负责页面、发布管理、人机验证与授权签发；实际安装包文件流量全部走自建 Go 下载节点，**不经过 Worker**。
- **多层防刷保护**：
  - 支持 Cloudflare Turnstile 与 hCaptcha 人机验证，密钥使用 HKDF-SHA-256 + AES-256-GCM 加密存于 D1。
  - Durable Objects 按来源 IP 串行签发，支持滚动限频（默认 5/分钟、20/小时、50/天）与单 IP 并发限制。
  - 每次授权生成一次性 `/d/<token>` 链接，共享**文件大小 3 倍**的累计字节额度（`HEAD` 不扣量，支持单 `Range` 断点续传），默认 900 秒领取/空闲过期。
  - 节点本地内置离线 [DB-IP Lite Country](https://db-ip.com/db/download/ip-to-country-lite) 地区校验（不信任访客伪造的 `CF-IPCountry` 或 `X-Forwarded-For`），且仅通过出站 HTTPS 与中心通信。
  - 节点从公开 GitHub Releases 自动同步安装包并校验 SHA-256，本地使用纯 Go SQLite 持久化账本，崩溃恢复后不退还已预留未确认流量（计入 `lost`），结算重试直至中心确认。
- **后台动态运维**：产品、仓库、验证码、下载策略、地域限制、节点配置均可在 `/admin` 中文后台动态调整并下发，日常修改无需重新部署 Worker。

## 架构概览

```mermaid
flowchart LR
    U["用户浏览器"] --> W["总服务器 (Cloudflare Worker)"]
    U -- "海外直链" --> GH["GitHub Releases"]
    W --> D1["D1 数据库"]
    W --> DO["Durable Object (按 IP 串行签发)"]
    W --> C["Turnstile / hCaptcha"]
    N["下载服务器 (Go 节点 + SQLite)"] -- "出站 HTTPS: 注册 / 心跳 / 认领 / 结算" --> W
    N -- "同步安装包并校验 SHA-256" --> GH
    U -- "一次性 /d/ 链接 (含地域与 3x 额度校验)" --> N
```

| 组件 | 运行环境 | 职责 |
|---|---|---|
| 总服务器（中心端） | Cloudflare Worker + D1 + Durable Objects + Cron | `/download` 用户下载页、`/admin` 中文后台、发布目录、验证码验证、授权签发与结算审计 |
| 下载服务器（节点端） | 独立 Go 单二进制 + 纯 Go SQLite（无 CGO） | 同步并校验安装包、离线地区库过滤、受限 `/d/` 文件分发、断点续传计量与持久化结算 |

## 发布包说明

从 [GitHub Releases](https://github.com/vestibule-dev/download-gateway/releases) 下载时你会得到以下文件（均附带 `SHA256SUMS` 校验清单）：

- `installer-gateway-worker.zip`：总服务器（Cloudflare Worker）部署包，包含 `src/`、`public/`、`sql/`、`scripts/` 与配置模板。
- `download-node-linux-amd64.zip`：Linux x86_64 下载节点包。
- `download-node-linux-arm64.zip`：Linux ARM64 下载节点包。
- `download-node-windows-amd64.zip`：Windows x86_64 下载节点包。

## 文档导航

1. [[部署总服务器（Cloudflare Workers）|Deploy-Worker]] — 全新部署、安全配置、本地开发与 `/admin` 初始化向导
2. [[部署下载服务器（Go 节点）|Deploy-Node]] — 二进制获取、`.env`、DB-IP 地区库、Caddy / Nginx 反向代理与结算运维规则
3. [[产品发布与管理接口|Publishing-and-API]] — 公开路由、GitHub 资产导入、`POST /api/admin/releases` 与完整管理 API
4. [[备份、升级迁移与密钥轮换|Upgrade-and-Maintenance]] — D1 / SQLite 备份核对、7 步无损升级与回退、管理员密钥轮换
5. [[上线前检查清单与安全提示|Launch-Checklist]] — 上线验收清单、安全注意事项与数据署名
