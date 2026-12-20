# 部署下载服务器（Go 节点）

## 1. 获取或编译程序

- **方式 A（推荐）**：从 [GitHub Releases](https://github.com/vestibule-dev/download-gateway/releases) 下载对应平台压缩包并核对 `SHA256SUMS`：
  - `download-node-linux-amd64.zip`
  - `download-node-linux-arm64.zip`
  - `download-node-windows-amd64.zip`
- **方式 B（自行构建）**：需要 Go 1.27.5 及以上版本。项目采用纯 Go SQLite（`modernc.org/sqlite`），**无需安装 Node.js、CGO 或系统 SQLite**：

```sh
cd node
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -o download-node .
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -trimpath -o download-node .
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -trimpath -o download-node.exe .
```

## 2. 工作目录与 `.env`

使用独立非特权账户运行，设置固定工作目录，持久化 `data/` 和 `packages/`，并通过 systemd / NSSM 等进程守护保活。

> 升级已有节点时，**仅替换二进制文件**，不要覆盖原有的 `.env`、`data/node.sqlite` 和 `packages/`。

将后台下载的配置确认为 `.env`（部分浏览器会去掉前导点，需手工重命名），覆盖模板而非追加。`.env` 仅需两行，进程环境变量同名项优先级更高：

```dotenv
CENTER_URL=https://download.example.com
NODE_REGISTER_TOKEN=后台生成的节点专属密钥
```

## 3. 地区数据库（DB-IP Lite Country）

使用 [DB-IP Lite Country](https://db-ip.com/db/download/ip-to-country-lite) 的 CSV gzip 版（`dbip-country-lite-YYYY-MM.csv.gz`）。

- 若下载的 Release 包内已附带 `data/country.csv.gz`，请对照 Release 说明中的 SHA-256 和数据月份核对，并保留同目录的 `data/DB-IP.txt` 署名文件。
- 若未附带或需要每月更新，先从官方 HTTPS 页面取得最新文件及校验值，校验后原子安装到 `data/country.csv.gz` 并重启节点：

```sh
mkdir -p data
# COUNTRY_SOURCE 为部署机上已校验的 dbip-country-lite-YYYY-MM.csv.gz；无需传入节点进程
gzip -t "$COUNTRY_SOURCE"
install -m 600 "$COUNTRY_SOURCE" data/country.csv.gz.new
mv data/country.csv.gz.new data/country.csv.gz
chmod 600 .env
chmod +x download-node
./download-node
```

数据来源：[IP Geolocation by DB-IP](https://db-ip.com/)（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)）。随包文件为原始 gzip 重命名。节点加载时会校验 gzip、CSV 格式、目标地区的 IPv4/IPv6 范围及重叠情况；缺失或校验失败时不会启用受限下载。节点仅在配置有效时开始监听；首次无法连接中心、绑定冲突、监听失败或缺少必需地区库时每 10 秒自动重试。

## 4. 反向代理（推荐 Caddy，附 Nginx 方案）

节点默认监听 `127.0.0.1:8801`，默认信任代理 CIDR 为 `127.0.0.1/32`。由反向代理在本机终止 HTTPS 并直接面向访客，**必须覆盖而非透传访客自行提交的 `X-Real-IP`**，仅公开 `/d/`，且不要套用 CDN 缓存或开启压缩/缓冲。

### Caddy（推荐）

Caddy 默认自动申请和续期 HTTPS 证书、不启用响应压缩，配置更简洁：

```caddyfile
dl-node.example.com {
    # 默认不记录访问日志；不要为 /d/* 开启包含路径或请求头的日志
    handle /d/* {
        reverse_proxy 127.0.0.1:8801 {
            # 覆盖访客提交的 X-Real-IP，仅传递直连来源 IP
            header_up X-Real-IP {remote_host}
            # 关闭响应缓冲，保证大文件流式传输
            flush_interval -1
        }
    }

    handle {
        respond 404
    }
}
```

### Nginx（备选）

如果服务器已有 Nginx，可在 `server` 块（HTTPS 证书由运维配置）中加入以下配置：

```nginx
location /d/ {
    access_log off;
    proxy_pass http://127.0.0.1:8801;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_buffering off;
    proxy_cache off;
    gzip off;
}

location / {
    return 404;
}
```

直连模式需在后台节点配置中显式选择「不信任反向代理」。除非已完成隔离与 TLS 设计，否则不要将监听地址放宽至公网。节点本身不依赖访客提交的 `CF-IPCountry` 或 `X-Forwarded-For`。

## 5. 生命周期、热更新与结算规则

- **注册与通信**：首次启动自动创建 `data/`、`packages/`、SQLite 数据库和随机实例 ID，向 `/api/node/bootstrap` 注册。同一密钥仅允许绑定后的实例继续使用。控制面全部为节点出站 HTTPS，节点无需向中心暴露控制端口。
- **热更新与容错**：后台点击「保存并下发」后，节点在下一次心跳拉取并立即回报新版本；配置未确认前暂停新签发。修改监听地址后界面会提示「待重启生效」。参数无效时保留上次有效快照，阻断不确定策略下的新请求直至重试成功。运行中中心断网不会清空本地已激活授权与结算队列。
- **运维操作**：
  - 停用：拒绝新签发与新领取，保留已激活下载与结算。
  - 删除：须先停用并等待所有 `pending`、`active` 授权结算完成，之后软删除并吊销密钥（不删历史账本）。
  - 重置密钥：立即吊销旧密钥，更新节点 `.env` 后重启。
  - 迁机（保留实例）：先停原机，完整迁移最新 `data/`、`packages/` 和 `.env`，保持中心地址不变。
  - 空机重绑：停用、清算并停止旧实例后，在后台「更多」中解除绑定并使用新密钥。
- **额度与结算**：领取前有效期及每次有效传输后的空闲期默认 900 秒（由签发时配置决定）。单次授权共享文件大小 **3 倍** 额度；`HEAD` 不扣量，支持单 `Range` 断点续传。崩溃时已持久化但未兑现的预留额度计入 `lost`，不重复发放。结算落盘后持续重试直至中心确认；超额或冲突结算会被拒绝。Cron 仅关闭过期未领取授权（`pending` -> `unused`），不擅自结清 `active`。
- **禁止操作**：**不要克隆运行中的实例、回滚流量账本、删除 SQLite 数据库或原地替换安装包**。丢库后应停用节点并人工审计挂账，不可通过重绑清空。定期备份并按历史包、审计和授权增长规划磁盘容量。

下一步：[[产品发布与管理接口|Publishing-and-API]]。
