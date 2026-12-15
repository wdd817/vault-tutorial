# 第 15 章 存储、HA 与备份恢复

## 需求

> Vault 要上生产了，运维问了三个问题：
>
> 1. 数据存在哪？会不会像 dev 模式那样一重启就没了？
> 2. 一台机器挂了怎么办？能多节点吗？
> 3. **删错了/存坏了，怎么恢复？**

第 14 章已经证明 `file` 存储能经受进程重启，但单机磁盘损坏或误删数据是另外两件事。**高可用（HA）应对节点故障，快照用来回到过去的状态**。误删也会被复制到其他节点，不能把副本当备份。

本地实验按 **15.2 → 15.4 → 15.5** 做一次单节点恢复。15.3 是多机部署示意，15.6 是使用 `file` 时的替代方案，都不用接在本地实验中执行。

## 动手

### 15.1 存储后端怎么选

Vault 先加密业务数据，再交给存储后端。不同后端提供的复制和备份能力不同：

> **优先选"集成存储（Integrated Storage / Raft）"**——它是 HashiCorp 官方主推、与 Vault 一起演进的方案，自带 HA、快照和集群管理。

| 后端 | 类型 | HA | 快照备份 | 适用 |
| --- | --- | --- | --- | --- |
| `raft`（集成存储） | 内置 | ✅ 原生 | ✅ `operator raft snapshot` | **生产首选**，自建环境 |
| `file` | 单机文件 | ❌ | 文件级 | 单机实验、极简部署 |
| `consul` | 外部 KV | ✅ | Consul snapshot | 已有 Consul 的团队 |
| 云托管存储（DynamoDB/Spanner 等） | 云服务 | 视服务 | 云侧备份 | 已有云基础设施 |

`file` 与本教程第 14 章用的一致，适合先把 Seal/Unseal 概念跑通。

### 15.2 单节点 Raft：为快照实验准备独立实例

在终端 A 停止上一章的服务，确认第 2 章的 dev 实例也已经停止。仍在练习目录操作，但**使用全新的空数据目录**，不要指向 `file` 的数据。把下面配置保存为 `raft-single.hcl`：

```hcl
# raft-single.hcl
ui = true

storage "raft" {
  path    = "./.lab/raft-data"
  node_id = "vault-1"
}

listener "tcp" {
  address     = "127.0.0.1:8200"
  tls_disable = true               # 生产改 TLS
}

api_addr     = "http://127.0.0.1:8200"
cluster_addr = "https://127.0.0.1:8201"
disable_mlock = true
```

Raft 使用内存映射文件，启用 `mlock` 可能把大量数据锁进物理内存。使用集成存储时通常显式设置 `disable_mlock = true`，并在主机上禁用交换分区或采取等效保护。生产还要把存储路径换成绝对路径，启用 TLS。

终端 A 先建目录，再启动服务：

```bash
mkdir -p .lab/raft-data
vault server -config=raft-single.hcl
```

终端 B 把地址从 `8300` 切回 `8200`。`vault status` 应显示 `Storage Type raft`、`Initialized false`。如果不符，停止后续操作，检查进程和数据目录。

```bash
unset VAULT_TOKEN
export VAULT_ADDR=http://127.0.0.1:8200
vault status
```

和第 14 章一样，只对这个新集群初始化一次，分开保存**本次**解封份额和初始 root token：

```bash
vault operator init -key-shares=3 -key-threshold=2
```

逐条执行两次 `vault operator unseal`，按提示输入两份不同的新份额。再单独执行 `read -rs VAULT_TOKEN`，粘贴新 root token 并回车。等节点完成选举后查看成员：

```bash
export VAULT_TOKEN
vault operator raft list-peers
```

```text
Node       Address           State     Voter
----       -------           -----     -----
vault-1    127.0.0.1:8201    leader    true
```

### 15.3 部署示意：从单节点到三节点 HA

HA 的形态是"**一个 active + 多个 standby**"：所有节点都能接收请求，只有 active 会写存储；standby 会自动转发或重定向。

三个节点各有独立的数据目录、`node_id` 和可互访的地址。**只初始化第一个节点**，其余节点加入同一集群，不要分别执行 `operator init`。以第二个节点为例，下面只展示和入群有关的配置片段：

```hcl
# vault-2.hcl
storage "raft" {
  path    = "/vault/data"
  node_id = "vault-2"

  retry_join {
    leader_api_addr = "https://vault-1.internal:8200"
  }
  retry_join {
    leader_api_addr = "https://vault-3.internal:8200"
  }
}

api_addr     = "https://vault-2.internal:8200"
cluster_addr = "https://vault-2.internal:8201"
```

也可以不配置 `retry_join`，启动新节点后让 CLI 指向**待加入的节点**，把已有 leader 的地址作为参数：

```bash
vault operator raft join https://vault-1.internal:8200
```

**HA 的关键运维事实**：

- **每个节点都要解封**（除非用自动解封）——重启后逐个 `vault operator unseal`，或用 KMS 自动解封；
- **未解封的节点不会参与选举**，3 节点里挂了 2 个就失去 quorum，无法写入；
- standby 节点**只是同构副本**，不是"只读副本"——它会转发请求给 active。

### 15.4 备份：Raft 快照

回到 15.2 的本机单节点。在终端 B 写入一个容易识别的测试值，然后保存快照。用同一个变量保存文件名，后面检查和恢复都用它。

```bash
umask 077
vault secrets enable -path=drill kv-v2
vault kv put -mount=drill orders marker=before
SNAP="backup-$(date +%Y%m%d-%H%M%S).snap"
vault operator raft snapshot save "$SNAP"
vault operator raft snapshot inspect "$SNAP"
```

`save` 成功时通常没有输出。`inspect` 在本地读取快照，能看到大小、索引和记录统计，但不能证明恢复后能读到业务值。先对照下面的输出，再做 15.5 的验证：

```text
 ID           bolt-snapshot
 Size         14846
 Index        45
 Term         3
 Version      1
```

**`snapshot save` 需要 Raft 存储**。在 `file` 存储上执行会得到 404：

```text
Error taking the snapshot: Error making API request.

URL: GET http://127.0.0.1:8200/v1/sys/storage/raft/snapshot
Code: 404. Errors:

* 1 error occurred:
	* unsupported path
```

同理，`vault operator raft list-peers` 在非 Raft 存储上会输出：

```text
No raft cluster configuration found
```

（如果 Vault 处于**加封**状态，这两个命令都会先返回 `Code: 503 ... Vault is sealed`——所以看到 503 请先解封，再判断是不是存储类型的问题。）

备份策略建议：

| 项 | 建议 |
| --- | --- |
| 频率 | 至少每天一次；密钥变更频繁的环境可以每小时 |
| 保留 | 快照包含**所有**密钥密文，按最敏感数据对待；离线/异地保存 |
| 权限 | 限制读取快照的身份，不让同一身份同时取得解封材料 |
| 自动化 | 由具备 `sys/storage/raft/snapshot` 读权限的**专用身份**执行 |
| 演练 | **定期做一次真实恢复**，否则备份等于没有 |

### 15.5 恢复：用前后两个值证明快照生效

先在快照之后改一次值。对比地址、集群 ID 和节点名，确认当前目标就是 15.2 的一次性单节点：

```bash
vault kv put -mount=drill orders marker=after
vault kv get -mount=drill -field=marker orders   # after
echo "$VAULT_ADDR"
vault status
vault operator raft list-peers
```

> **警告**：`restore` 会把整个集群的存储状态替换成快照中的状态，包括策略、token 和其他业务数据，不是只恢复 `orders`。只在本次隔离的演练实例上执行。单条 KV 写错时优先用第 4 章的版本回滚。

```bash
vault operator raft snapshot restore "$SNAP"
```

等实例恢复服务，再查状态。如果已加封，按第 14 章的方法使用快照所对应的份额解封。确认节点可用后，读取标记：

```bash
vault status
vault operator raft list-peers
vault kv get -mount=drill -field=marker orders   # before
```

从 `after` 回到 `before`，才说明本次恢复确实读到了备份时的状态。记录耗时和快照时间，两者分别帮助你评估恢复需要多久、最多可能损失多少次变更。

**跨集群恢复另作演练。** 当快照和目标集群的解封材料不匹配时，常规恢复可能返回：

```text
Error installing the snapshot: Error making API request.

URL: POST http://127.0.0.1:8200/v1/sys/storage/raft/snapshot
Code: 400. Errors:

* could not verify hash file, possibly the snapshot is using a different set of unseal keys; use the snapshot-force API to bypass this check
```

先核对快照来源、解封份额或自动解封服务、恢复后的身份和网络隔离。2.1.1 的 `vault operator raft snapshot restore -help` 列出了 `-force`，它只能跳过一致性检查，不能替代原集群的解封材料。不要把它当作遇到报错时的默认重试方式。

### 15.6 file 存储的备份方式

第 14 章的 `file` 后端没有 Raft 快照 API，需要做**文件系统级备份**。下面假设由 systemd 托管且数据目录为 `/vault/data`，不是本章正在运行的 Raft 实例：

```bash
# 停服（或至少暂停写入）后打包数据目录
sudo systemctl stop vault
sudo tar czf /backup/vault-file-20260923.tar.gz -C /vault/data .
sudo systemctl start vault
```

务必同时保存：

1. **数据目录**（密文）；
2. **unseal key**（否则备份等于一堆乱码）；
3. **配置文件**（listener/storage/TLS 路径）。

这三样缺一不可，而且**不要放在同一台机器上**。

### 15.7 把恢复演练用在升级前

升级前用 `vault version-history` 记录版本历史，留好与升级前版本配套的快照、配置和解封方案。不能假设换回旧二进制就能读取升级后的存储。先在隔离环境演练恢复，明确哪些升级后的写入会丢失，再按第 16 章安排变更。

## 原理：存储后端与 HA 的边界

```text
            ┌──────────── 应用 / Agent ────────────┐
            ▼                                      ▼
      ┌──────────┐       转发写请求          ┌──────────┐
      │ standby  │ ────────────────────────▶ │  active  │
      └──────────┘                           └────┬─────┘
                                                  │ 加密后的数据
                                                  ▼
                                        ┌──────────────────┐
                                        │ storage backend  │ ← raft / file / consul
                                        └──────────────────┘
```

- **存储**负责保留加密后的业务数据。恢复时还需要原来的解封材料，或能够访问相应的自动解封服务。
- **HA** 让集群在少数节点失效时继续提供服务；**备份**让你在误删或存储损坏后找回以前的状态。

## 踩坑与检查清单

- **`file` 存储只能单机**，永远不要用它做"生产高可用"。
- **`storage "raft"` 不会自动创建 `path` 目录**（`file` 后端会自动建），目录不存在时进程直接起不来：`Error initializing storage of type raft: failed to create fsm: failed to open bolt file: open /vault/data/vault.db: no such file or directory`——先 `mkdir -p` 并把目录 `chown` 给 vault 用户。
- **备份必须与 unseal key 分开保存**：只备份数据目录是最常见的"以为备份了其实没备份"。
- **快照要定期做恢复演练**（第 16 章清单里有）。
- **Raft 集群升级后记得逐个解封**，别以为"进程起来了就是好的"。
- **升级前必须备份**（Raft 不支持降级）。
- **`api_addr` / `cluster_addr` 要显式配置**。只配 `cluster_addr`、漏掉 `api_addr` 时，日志会警告（实测原文，`api_addr` 一词是带反引号的）：
  ```text
  [WARN]  no `api_addr` value specified in config or in VAULT_API_ADDR; falling back to detection if possible, but this value should be manually set
  ```
  而在 **Raft 存储下这不止是警告——进程直接起不来**：`Error initializing core: missing API address, please set in configuration or via environment`（`file` 存储才是"只警告、照常启动"）。`cluster_addr` 同样不能漏，否则 Raft 直接拒绝启动：`Cluster address must be set when using raft storage`。
- **监控**：至少监控"节点是否解封""是否 active""Raft 是否失去 quorum""审计设备是否可用"。

下一章把所有"别忘的事"合并成一份可执行的上线清单。
