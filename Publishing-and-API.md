# 产品发布与管理接口

## 1. 公开访问与版本导入

- `/download`：默认产品下载页，支持 `?product=client&os=windows&arch=x64&version=1.0.0`。
- `/github` 与 `/api/releases`：支持相同查询参数。
- 后台「读取 GitHub」仅列出公开仓库最近 30 条非草稿 Release 的资产；遇到 API 限流时可手动登记。确认稳定三段版本号、系统、架构、文件与小写 SHA-256 后才会导入，不会自动发布。无摘要的资产仅提供 GitHub 直链。
- 限制：单包大小 1 字节至 2 GiB，单节点库存上报上限 10000 项，请合理控制本地历史包数量与 D1 容量。

## 2. CI/CD 发布接口

保留 `POST /api/admin/releases`（使用 `Authorization: Bearer <RELEASE_ADMIN_TOKEN>`），适合在你自己的项目发布流水线中自动登记版本。请在安全的 CI 密钥中注入管理员密钥并禁用命令回显：

```json
{
  "product": "client",
  "os": "windows",
  "arch": "x64",
  "version": "1.0.0",
  "url": "https://github.com/company/client/releases/download/v1.0.0/client.exe",
  "sha256": "替换为64位小写十六进制摘要"
}
```

规则说明：

- 同产品、系统、架构、版本仅允许补充缺失的摘要，不可替换原 URL 或已有摘要。
- 更换仓库不修改历史 URL，但新登记必须匹配新仓库。
- 下架不会删除历史记录或节点本地文件，也不会撤回已签发授权。
- 节点只同步关联产品中已启用、已上架且带摘要的资产。

## 3. 其他管理接口

管理接口统一使用 `/api/admin/` 前缀。写操作前先 `GET status` 获取 `revision`，并通过请求头 `If-Match: <数字>` 提交，由 D1 batch 原子校验。JSON 请求体上限 16 KiB；`DELETE` 通过请求头传版本。登录为 `POST session`（`{"token":"..."}`），检查为 `GET session`，退出为 `DELETE session`，Cookie 写操作要求同源 `Origin`。流水线 Bearer 调用旧版登记和 `POST nodes`（仅传 `{node, enabled}`）可省略版本号。

| 接口 | 方法及说明 |
|---|---|
| `settings` | `GET`；`PATCH {settings:{...}, turnstileSecret?, hcaptchaSecret?}` |
| `products`、`products/:id` | `GET` 列表；`POST` 创建、`PUT` 编辑（`product, name, repository, enabled, is_default, nodes`） |
| `products/:id/github-releases` | `GET` 读取 GitHub 资产（不自动发布） |
| `nodes`、`nodes/:id` | `GET` 列表；`POST` 创建、`PATCH` 修改、`DELETE` 软删除（`node, name, origin, products, enabled, overrides`） |
| `nodes/:id/rotate-secret`、`nodes/:id/rebind` | `POST {}`，返回一次性 `secret` |
| `releases` | `GET`；`POST` 登记；`PATCH {product, os, arch, version, enabled}` 上下架 |
| `status`、`logs` | `GET` 汇总或最近 300 条操作日志。今日下载为 UTC 当日已领取且未以 `unused` 关闭的节点授权（不含 GitHub 直链）；流量仅含已结算 `used` 字节 |
