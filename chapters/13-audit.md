# 第 13 章 审计设备：查清谁在何时读了什么

## 需求

> 回到第 1 章的泄露工单。安全同事问：“凌晨三点，有谁向 Vault 请求过生产库密码？哪些请求真的读到了值？”

第 5 章的策略只能回答“谁有权读”，第 12 章的租约清单只能告诉我们“哪些凭据还在”。要还原已经发生的请求，需要**事先**启用审计设备（audit device）。它不会补记启用前的历史，也不会替 MySQL 记录后续的数据库操作。

本章先制造一次成功和一次拒绝，按请求 ID 配对日志，再看如何保证日志持续写入。练习沿用本机 dev 实例、第 4 章的 `app/` 和第 5 章的 `app-read`。生产环境应在开放业务访问前就启用审计。

## 动手

### 13.1 打开一个文件审计设备

```bash
vault audit list
```

```text
No audit devices are enabled.
```

（注意：没有审计设备时，`vault audit list` 会打印这行并**返回退出码 2**，脚本里别把它当成致命错误。）

```bash
vault audit enable file file_path=/tmp/vault-audit.log
```

```text
Success! Enabled the file audit device at: file/
```

先确认设备路径和文件位置。`file_path` 由 **Vault 服务端进程** 打开；若启用时报 `sanity check failed ... permission denied`，检查它对目标目录的写权限，而不是给 CLI 提权。

```bash
vault audit list -detailed
```

```text
Path     Type    Description    Replication    Options
----     ----    -----------    -----------    -------
file/    file    n/a            replicated     file_path=/tmp/vault-audit.log
```

> **注意**：审计设备**按路径**管理，`vault audit enable file ...` 默认落在 `file/`。第二次在同名路径启用会失败（`path already in use`）；想挂多个设备用 `-path`：
> ```bash
> vault audit enable -path=file2 file file_path=/tmp/vault-audit2.log
> ```
> 两个文件如果都在同一块磁盘上，仍然可能同时写满。独立日志通道见 13.3。

### 13.2 对比一次成功读取和一次越权请求

先用管理员写入一条专门的测试记录，再用受限 token 访问两个路径。`app-read` 只能读取 `demo`，因此最后一条应当返回 `403`。

```bash
vault kv put -mount=app audit-demo password=topsecret
AUDIT_TEST=$(vault token create -policy=app-read -ttl=5m -display-name=audit-test -field=token)
VAULT_TOKEN="$AUDIT_TEST" vault kv get -mount=app demo
VAULT_TOKEN="$AUDIT_TEST" vault kv get -mount=app audit-demo
```

文件审计使用 JSON Lines 格式，每行一条记录。用 `jq` 只保留这两个业务路径，先不看 CLI 为识别挂载点发出的预检请求：

```bash
jq -r 'select(.request.path == "app/data/demo" or .request.path == "app/data/audit-demo")
  | [.time, .request.id, .type, .auth.display_name, .request.operation,
     .request.path, .auth.policy_results.allowed, (.response.data.data != null), .error]
  | @tsv' /tmp/vault-audit.log
```

先按时间和路径找到 `read`，再用相同的 `request.id` 配对 `request` 和 `response`。最后三列依次表示策略是否放行、响应是否有业务数据、错误信息。读 `demo` 的响应应有数据，读 `audit-demo` 的响应应显示拒绝。路径相同的 `create` 或 `update` 是管理员写入测试值的记录。

把这次实验的三条 `response` 摘出来，就能看出为什么只看“放行”还不够：

| 操作 | 路径 | 策略放行 | 响应含业务数据 | 结论 |
| --- | --- | --- | --- | --- |
| `create` | `app/data/audit-demo` | `true` | `false` | 写入成功，返回的是版本元数据 |
| `read` | `app/data/demo` | `true` | `true` | 读到了值 |
| `read` | `app/data/audit-demo` | `false` | `false` | `permission denied`，没有读到值 |

再看一条写入请求的原始结构（节选），注意哪些内容保留明文：

```json
{
  "auth": {
    "client_token": "hmac-sha256:e4733bde4a568dcaba48696419d3155cd153f5096c3c8e94839d1a70957860ba",
    "display_name": "token",
    "policies": ["root"],
    "policy_results": { "allowed": true, "granting_policies": [{"type": ""}, {"name": "root", "namespace_id": "root", "type": "acl"}] },
    "token_type": "service"
  },
  "request": {
    "client_id": "0DHqvq2D77kL2/JTPSZkTMJbkFVmUu0TzMi0jiXcFy8=",
    "client_token": "hmac-sha256:e4733bde...",
    "client_token_accessor": "hmac-sha256:7ef5a2a5...",
    "mount_point": "app/",
    "mount_type": "kv",
    "operation": "create",
    "path": "app/data/audit-demo",
    "remote_address": "127.0.0.1",
    "namespace": { "id": "root" },
    "data": { "data": { "password": "hmac-sha256:..." }, "options": {} }
  },
  "type": "request"
}
```

示例中的 `topsecret` 变成了 `hmac-sha256:...`，而路径、操作、显示名、来源地址仍可读。用下面的命令只查看写入的密码字段，确认本机结果：

```bash
jq -r 'select(.type == "request" and .request.path == "app/data/audit-demo")
  | .request.data.data.password // empty' /tmp/vault-audit.log
```

| 想回答的问题 | 看哪些字段 |
| --- | --- |
| 谁发起的？ | `auth.display_name`、`auth.entity_id`、`request.remote_address`；共享 token 很难追溯到个人 |
| 哪份策略放行？ | `auth.policy_results.allowed`、`granting_policies` 中有名称的条目；预检不一定有策略明细 |
| 哪些操作用了同一张通行证？ | 在同一审计设备里比对 `request.client_token_accessor` 的 HMAC |
| 操作真的成功了吗？ | 用 `request.id` 找对应响应，检查 `error` 和 `response.data`，不能只看 `allowed` |

默认配置会对许多敏感字符串做 HMAC，但数字、布尔值、路径和部分元数据仍可能是明文。不要把秘密写进路径名，也不要把 HMAC 当作整份日志防篡改的保证。

### 13.3 可选：再接一条独立的日志通道

可以接系统日志或远端收集器。下面是配置示意，按环境选择，不用在本机逐条执行：

```bash
vault audit enable syslog tag="vault" facility="AUTH"
vault audit enable socket address="10.0.0.9:8200" socket_type="tcp" log_raw=false
```

`socket` 在启用时先发送测试消息。出现 `audit backend failed test message` 时，先确认收集端已经监听，再检查网络和端口。

如果本机装有支持以下参数的 `nc`，可以做一次对照。**保留 `file/` 设备**，另开空闲终端启动接收端：

```bash
umask 077
nc -l 127.0.0.1 8399 > /tmp/vault-socket-audit.log
```

在终端 B 启用并发出一次读取，确认收到日志后，先关闭测试用的 `socket/` 设备，再停止接收端：

```bash
vault audit enable socket address="127.0.0.1:8399" socket_type="tcp" log_raw=false
vault kv get -mount=app audit-demo
head -c 300 /tmp/vault-socket-audit.log
vault audit disable socket
vault audit list   # 确认 file/ 仍在
```

三种设备的取舍：

| 类型 | 特点 | 适用 |
| --- | --- | --- |
| `file` | 最简单，落本地磁盘 | 单机/起步阶段 |
| `syslog` | 接入系统日志设施 | Linux 服务器统一收集 |
| `socket` | 实时推送到日志平台 | 生产推荐（ELK/Loki/Splunk） |

### 13.4 没有启用设备，和设备写不进去，有什么区别？

| 设备状态 | 普通请求的表现 | 值班时怎么做 |
| --- | --- | --- |
| 没有启用任何设备 | 请求仍可成功，但没有审计记录 | 检查设备配置和变更记录，立即恢复审计 |
| 有设备能写，另一个写入失败 | 请求仍可成功，故障设备上的记录可能缺失 | 查服务日志中的 `audit: ... underlying pipeline error(s)`，核对每个接收端 |
| 已启用的设备全部写入失败 | 需要审计的请求会失败，常见 `500 internal error` | 先恢复至少一条写入通道，例如释放磁盘空间或恢复收集器 |

**关闭设备和写入失败不是同一件事。** 在本书的 2.1.1 环境里，管理员可以用 `vault audit disable file` 关闭最后一个设备。关闭成功也不代表之前一定存在该设备。练习中保留 `file/`，不要用关闭它来模拟磁盘写满。

一条容易误判的现场记录：当 `socket/` 已失联、只有 `file/` 正常时，关闭 `file/` 的请求可能返回 `500`，但配置已经改变。失败的是**记录这次操作的响应**，而非删除配置本身。此时连 `vault audit list` 都可能失败。先恢复收集器，再核对实际设备列表，不要盲目重试变更。

所以要同时监控**设备是否启用**和**每条通道是否持续收到日志**，并限制 `sys/audit/*` 的管理权限。

### 13.5 审计日志的运维

- **轮转**：Vault 不会自动轮转 `file` 设备的日志。用 `logrotate` + **`SIGHUP`**（`kill -HUP <pid>`）让 Vault 重新打开文件句柄。实测：只把日志 `mv` 走（不发 `SIGHUP`）时 Vault 仍继续写旧 inode，`SIGHUP` 之后才会按 `file_path` 新建文件（inode 变化），而且 `SIGHUP` 不影响 token 与挂载。
- **权限**：日志文件含路径与操作元数据（虽无明文密钥），应按敏感数据管理，限制读取。Vault 以 `0600` 创建日志文件，所以生产上要先建好目录并交给 Vault 运行用户（例如 `sudo install -d -o vault -g vault /var/log/vault`），再把 `file_path` 指向目录里的文件。
- **容量**：每个请求两条 JSON（request + response），高频场景下量很大。先估算再决定 `socket` 收集还是本地落盘。
- **`log_raw`**：设为 `true` 会**记录未哈希的原始值**（包括密钥明文）。除非有强合规要求且已确保日志通道安全，否则**保持 false**。

## 回到工单：能下什么结论？

- 查到带有数据的成功响应，可以说明某个 Vault 身份在该时刻读到了值。要定位到人或任务，还需要独立身份和对应的登录记录。
- 只查到被拒绝的请求，能说明这次尝试失败，不能据此推断没有其他成功请求。
- 没查到记录，先确认时间范围、时区、设备启用时间、轮转与采集是否连续。日志有缺口时，不能把“没查到”写成“没人读过”。

生产中用独立的远端存储、访问控制和保留策略保护审计记录。本机实验到这里结束，可以停止 Agent、代理和 dev 服务。下一章换一个独立实例，验证 Vault 重启后如何保护磁盘里的数据。
