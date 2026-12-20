# 备份、升级迁移与密钥轮换

## 1. 备份与只读核对

在维护窗口冻结后台与流水线写入。备份现有 Worker 代码、绑定、配置及密钥引用，记录当前部署版本与 D1 Time Travel 时间点，确认目标数据库 ID 与可恢复性。备份文件须加密、限权并置于仓库工作区之外。

```sh
umask 077
wrangler d1 export download-releases --remote --output=/secure/releases.backup.sql
wrangler d1 time-travel info download-releases
```

节点端逐台停机或使用一致性 SQLite 在线备份。停机后完整备份 `data/`（含可能存在的 `-wal`、`-shm`）、旧 `.node.env`、包目录及文件时间戳。在隔离副本中核对：

```sh
sqlite3 data/node.sqlite 'PRAGMA integrity_check;'
sqlite3 data/node.sqlite 'SELECT count(*) FROM links WHERE ack=0;'
```

不要在进程持有独占锁时单独复制主库文件。同时留存 `releases`、`download_nodes`、`download_grants` 的行数、库存数量、实例绑定及按节点/状态的 `used`/`lost` 汇总（对比时考虑维护期间真实流量变化）。

## 2. 已有生产升级与失败回退

1. 完成备份。先在隔离副本依次执行 `server/sql/releases.sql`（仅补基础表）和 `server/sql/management.sql`（均不删列、不改历史），确认后再对目标库执行；保留原 Worker D1、DO 绑定与迁移标签。
2. 从原部署取得 `wrangler.toml` 的 `[vars]` 或等价扁平 JSON/env 文件。Cloudflare 不允许读回 Secret，请从密钥管理系统在临时受控环境注入 `RELEASE_ADMIN_TOKEN`、`NODE_TOKENS` 及启用服务所需的 `TURNSTILE_SECRET` / `HCAPTCHA_SECRET`。若解析 TOML，需在工具目录安装 `wrangler@4.176.0`。不要把 Secret 写入公开配置或日志。
3. 可选第 3 个参数 `overrides.private.json` 按原节点实际值映射，例如 `{"jp-01":{"listen":"127.0.0.1:8801","proxy":"127.0.0.1/32","heartbeat":30,"sync":60,"record":1,"concurrency":8}}`（间隔单位秒，直连模式 `proxy` 为 `""`）。审查全局地域、代理与旧节点策略；原地区表非空但缺失的节点按拒绝处理。旧节点默认关联全部原产品，升级后可在后台逐个收窄。

```sh
node server/scripts/maintenance.mjs import /secure/old.toml /secure/import.private.sql /secure/overrides.private.json
wrangler d1 execute download-releases --remote --file=/secure/import.private.sql
wrangler d1 execute download-releases --remote --file=server/sql/verify.sql
```

4. 利用 D1 文件导入的事务保障，**不要拆开逐条执行**。导入仅允许配置版本 1；密钥转为 SHA-256 摘要，验证码私钥加密，不覆盖实例绑定、库存、启停状态与历史账本。核对 `missing_config`、`missing_product` 为 `0`，`PRAGMA foreign_key_check;` 无返回行。若存在不在旧配置中的退役节点，请人工核对映射，不要自动复活。确认无误后再切流。
5. 使用新模板部署同一个 Worker，保留 `RELEASE_ADMIN_TOKEN`。兼容入口 `/api/node/register` 仅对一次性导入且尚未升级的 `legacy=1` 节点开放（旧节点不理解热更新，升级前勿依赖新下发的地域限制）。逐台停机，保留原 SQLite、安装包和实例，非默认路径迁至 `data/node.sqlite` 与 `packages/`，安装地区库，改写两行 `.env` 并替换新二进制。首次成功 `bootstrap` 后永久关闭该节点的旧注册入口。验证心跳、库存、下载与结算正常后再继续下一台。
6. 再次执行 `server/sql/verify.sql`，确认所有活动节点均为 `legacy=0`。清理旧 Wrangler 业务变量、旧节点环境变量和 Worker 中已废弃的旧 Secret（**切勿删除 `RELEASE_ADMIN_TOKEN`**），并销毁临时明文文件与进程变量。
7. **失败回退**：立即暂停变更。SQL 执行失败先核查事务状态与版本，勿盲目重跑；未切流时可保留新增表继续运行旧 Worker。已切流时优先保留最新账本，恢复旧 Worker 版本及其配置，逐台回退旧二进制并保留最新 SQLite；同步新旧配置差异以防重新发布已下架包。产生真实新授权/结算后**禁止直接恢复旧快照**，须先隔离、对账并合并增量。仅当确认无新流量时才可执行经演练的 D1 Time Travel 或从备份恢复至隔离库后切换绑定。

## 3. 管理员密钥轮换

进入维护窗口，冻结管理操作和新签发，通知发布流水线同步切换；备份 D1，保留旧密钥直至验收完成。临时注入原 `RELEASE_ADMIN_TOKEN` 与不同的高强度 `NEW_ADMIN_TOKEN`（仅供工具使用，勿将后者配置为额外 Worker Secret）：

```sh
umask 077
wrangler d1 execute download-releases --remote --json --command='SELECT revision,secrets FROM gateway_config WHERE id=1' > /secure/rotation.private.json
node server/scripts/maintenance.mjs rotate /secure/rotation.private.json /secure/rotation.private.sql
wrangler d1 execute download-releases --remote --file=/secure/rotation.private.sql
wrangler secret put RELEASE_ADMIN_TOKEN
```

最后一步输入同一新密钥。工具会用旧密钥解密验证，使用新盐与 IV 重新加密，生成受版本保护的 SQL 并清空全部后台会话。SQL 与 Secret 更新之间存在短暂不可用窗口。完成后用新密钥登录、检查验证码配置与实际签发再恢复流量。如 SQL 已成功但需回滚，应导出当前密文，将新密钥作为原值、旧密钥作为目标反向生成新的轮换 SQL 并恢复旧 Secret（不要回滚旧账本）。完成后立即清理临时变量与文件。
