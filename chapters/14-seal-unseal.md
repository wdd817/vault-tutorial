# 第 14 章 Seal 与 Unseal：Vault 的保险柜逻辑

## 需求

> 第 2 章的 dev 模式"开箱即用"，但生产不可能这样：
>
> - 服务器重启后，Vault 必须**先锁着**，等人（或云 KMS）解封才能用；
> - 解封所需的"钥匙"要**分开保管**，一个人凑不齐；
> - 数据在磁盘上必须是**静态加密**的，拿到硬盘也没用。

这一章不再用 dev 实例。我们在 `127.0.0.1:8300` 启动一个独立的单机 Vault，亲手验证两件事：**重启后数据还在，解封前却读不到它**。旧实例的挂载、token 和解封密钥都不通用。

## 动手

### 14.1 终端 A：启动一个使用文件存储的实例

在终端 A 进入练习目录，执行 `mkdir -p .lab/prod-data`，确认这是新的空目录。把下面的配置保存为 `.lab/prod.hcl`。这里为本机实验关闭了 TLS，不能直接用于生产。

```hcl
# .lab/prod.hcl
ui = true

storage "file" {
  path = "./.lab/prod-data"
}

listener "tcp" {
  address     = "127.0.0.1:8300"
  tls_disable = true          # 仅限本机实验
}

disable_mlock = true
```

`storage.path` 相对于进程启动目录解析，不是相对于配置文件。两次启动都在 `.lab/` 的上一级执行，生产环境改用绝对路径。

在 A 中启动，保持前台运行：

```bash
vault server -config=.lab/prod.hcl
```

服务端启动横幅里会打印监听地址、存储类型：

```text
              Listener 1: tcp (addr: "127.0.0.1:8300", cluster address: "127.0.0.1:8301", ...)
                 Storage: file
                 Version: Vault v2.1.1, built 2026-09-15T21:21:56Z
```

### 14.2 终端 B：区分初始化和解封

清掉 dev 环境的 token，把 CLI 切到新端口。`Initialized` 回答“这份存储是否已经初始化”，`Sealed` 回答“这个进程现在能否解密数据”。

```bash
unset VAULT_TOKEN
export VAULT_ADDR=http://127.0.0.1:8300
vault status
```

```text
Key                Value
---                -----
Seal Type          shamir
Initialized        false     ← 还没 operator init
Sealed             true      ← 保险柜是锁着的
Total Shares       0
Threshold          0
Unseal Progress    0/0
Unseal Nonce       n/a
Version            2.1.1
Build Date         2026-09-15T21:21:56Z
Storage Type       file
HA Enabled         false
```

`vault status` 在**已加封时返回退出码 2**。（刚启动的瞬间可能返回 1，因为监听还没就绪，等一两秒再查。）

### 14.3 初始化：把钥匙切开

**只有在 `Initialized=false` 且确认是新的练习实例时，才执行一次 `init`。** 记下本次实验的三份解封材料和初始 root token，重启后仍要用它们。下面的截断示例不能代替实际输出。

```bash
vault operator init -key-shares=3 -key-threshold=2 -format=json
```

```json
{
  "unseal_keys_b64": ["OAALPPDN2U...", "EgqmlmC1ic...", "sGOhNYlv7N..."],
  "unseal_keys_hex": ["...", "...", "..."],
  "unseal_shares": 3,
  "unseal_threshold": 2,
  "recovery_keys_b64": [],
  "recovery_keys_hex": [],
  "recovery_keys_shares": 0,
  "recovery_keys_threshold": 0,
  "root_token": "hvs.dBs3..."
}
```

这两类输出不能互换：

- `unseal_keys_b64` 是三份解封材料，任意两份不同的份额就能解封。`unseal_keys_hex` 只是同一组份额的另一种编码。
- `root_token` 是解封后调用管理 API 的初始身份。它不是加密数据的根密钥，也不能代替解封份额。

**把这两样东西当作最高机密处理**：

- unseal key 分给不同的人/不同的保管库（例如 1 份给运维负责人、1 份进公司保险柜、1 份离线加密存）；
- 初始 root token 在建立并验证替代管理身份后撤销，需要时用 `vault operator generate-root` 按需生成；本机实验先留到验证结束；
- `-format=json` 的输出**不要**留在磁盘上；生产上可以用 `-pgp-keys` 让每份 key 只对特定人可见。

### 14.4 有 root token，为什么仍然不能读写？

在 B 单独执行 `read -rs VAULT_TOKEN`，粘贴本次初始化的 `root_token` 并回车。再执行：

```bash
export VAULT_TOKEN
vault kv put -mount=secret hello value=world
```

```text
Error making API request.
URL: GET http://127.0.0.1:8300/v1/sys/internal/ui/mounts/secret
Code: 503. Errors:
* Vault is sealed
```

`503` 和 `Vault is sealed` 表示请求还没走到业务读写。状态查询和解封操作仍可用。这里用 `secret/` 只是为了触发请求，非 dev 实例并没有预先挂载它；14.6 会新建 `biz/`。

### 14.5 解封：依次提交两份不同的材料

在 B 中执行以下命令，按提示输入第一份 `unseal_keys_b64`，不要把秘密写进命令行历史：

```bash
vault operator unseal
```

```text
Key                Value
---                -----
Seal Type          shamir
Initialized        true
Sealed             true          ← 还锁着
Total Shares       3
Threshold          2
Unseal Progress    1/2           ← 进度 1/2
Unseal Nonce       3672f5c4-a1ac-91d0-84da-5afb18e925d4
Version            2.1.1
Build Date         2026-09-15T21:21:56Z
Storage Type       file
HA Enabled         false
```

进度为 `1/2`，还差一份。再次执行同一条命令，输入另一份：

```bash
vault operator unseal
```

```text
Key             Value
---             -----
Seal Type       shamir
Initialized     true
Sealed          false         ← 解封成功
Total Shares    3
Threshold       2
Version         2.1.1
Build Date      2026-09-15T21:21:56Z
Storage Type    file
Cluster Name    vault-cluster-adcaef5e
Cluster ID      178f190a-e3c3-76e7-8c88-da24069c7e2c
HA Enabled      false
```

要点：

- **每把 key 是独立的**，Vault 用 `Unseal Nonce` 关联同一次解封过程；
- 提供**多余的 key**（比如给第 3 把）不会出错，但也不起作用：重复提交同一把 key 会被**静默忽略**（不推进进度、不报错，`Unseal Nonce` 不变）；已解封后再提交 key 也只是回显状态表，同样不报错；
- 解封是**内存操作**：Vault 从不把 unseal key 写到磁盘。

### 14.6 重启后：数据还在，但必须重新解封（核心验证）

```bash
# 写入数据
vault secrets enable -path=biz kv-v2
vault kv put -mount=biz orders db_password=prod-secret-42
vault kv get -mount=biz orders
```

```text
======= Data =======
Key            Value
---            -----
db_password    prod-secret-42
```

回到 A，按 `Ctrl+C` 停止刚启动的 Vault。再到 B 确认服务已经停止：

```bash
vault status
```

```text
Error checking seal status: ... dial tcp 127.0.0.1:8300: connect: connection refused ...
```

在 A 重新执行 `vault server -config=.lab/prod.hcl`，不要换工作目录。等监听就绪后，在 B 查询：

```bash
vault status
```

```text
Initialized        true      ← 还记得自己已初始化
Sealed             true      ← 但锁着
Total Shares       3
Threshold          2
Unseal Progress    0/2
Unseal Nonce       n/a
Storage Type       file
```

`Initialized=true` 表明无需再执行 `init`。在 B 中按提示提交任意两份不同的原始份额：

```bash
vault operator unseal
vault operator unseal
vault status
```

```text
Sealed          false
```

**关键验证：数据还在。**

```bash
vault kv get -mount=biz orders
```

```text
= Secret Path =
biz/data/orders

======= Metadata =======
Key                Value
---                -----
created_time       2026-09-23T12:18:51.6524219Z
custom_metadata    <nil>
deletion_time      n/a
destroyed          false
version            1

======= Data =======
Key            Value
---            -----
db_password    prod-secret-42
```

```bash
vault secrets list
```

```text
Path               Type              Accessor                   Description
----               ----              --------                   -----------
agent-registry/    agent_registry    agent-registry_b456b124    agent registry
biz/               kv                kv_aa4992a7                n/a
cubbyhole/         cubbyhole         cubbyhole_1a1be6e5         per-token private secret storage
identity/          identity          identity_be436796          identity store
sys/               system            system_b3a50988            system endpoints used for control, policy and debugging
```

**这三个事实同时成立，就是 Seal/Unseal 设计的目标**：

1. 数据持久化（重启不丢）；
2. 未解封前数据不可用（磁盘被拿走也没用）；
3. 解封需要达到阈值的多把钥匙。

### 14.7 手动加封

```bash
vault operator seal
```

```text
Success! Vault is sealed.
```

现在 `vault status` 仍然能返回状态，但读写业务数据会得到 `503`。加封没有撤销 token；再次解封后，未过期、未撤销的 token 仍可使用。**如果要做 14.9，请先按 14.5 重新解封。**

### 14.8 自动解封（Auto-unseal）

以下是另一种部署方案，不是让你直接修改本章已初始化的实例。自动解封使用外部可信系统保护解封所需的密钥，已有部署切换方式需要单独规划迁移。

```hcl
# AWS KMS 自动解封（示意）
seal "awskms" {
  region     = "cn-north-1"
  kms_key_id = "abcd1234-..."
}
```

除了云 KMS，还可以用另一个 Vault 集群的 Transit 引擎保护本集群的根密钥。两边不能互相依赖，否则一起重启时谁也无法解封。使用 PKCS#11 HSM 则需要相应的企业版支持。

```hcl
# Transit 自动解封（用"上游 Vault"当保险柜）
seal "transit" {
  address         = "https://vault-upstream.example.internal:8200"
  token           = "<具有 transit/encrypt+decrypt 权限的 token>"
  disable_renewal = "false"
  key_name        = "autounseal"
  mount_path      = "transit/"
}
```

使用自动解封后：

- `vault status` 里 `Seal Type` 会显示对应的类型（如 `awskms`）；
- **不再有 unseal key**，取而代之的是 `recovery keys`（用于 `generate-root` 等恢复操作）；
- 服务重启时需要能访问对应的 KMS 或上游 Vault；恢复密钥不能代替不可用的解封服务。

### 14.9 重新切分钥匙（rekey）

这项演练会更换解封份额，只在确认可以妥善保管新份额时进行。仍用本章的 Shamir 实例，先确认 `Sealed=false`，再把 2-of-3 换成 3-of-5：

```bash
# 启动一次 rekey（需要达到当前阈值数量的现有 key）
vault operator rekey -init -key-shares=5 -key-threshold=3
```

从回显中取本次 `Nonce`，不要复用别人的示例。随后两次按提示输入不同的旧份额：

```bash
NONCE='<本次返回的 Nonce>'
vault operator rekey -nonce="$NONCE"
vault operator rekey -nonce="$NONCE"
```

达到原阈值后，立即分开保管返回的五份新材料。下次解封要用其中三份，旧份额不再适用于当前实例。

> `-nonce` 不能省：只写 `vault operator rekey '<key>'` 会直接报 `Missing nonce value: specify it via the -nonce flag`（退出码 1）。
>
> `-backup` 需与 `-pgp-keys` 同用，每份新材料对应一把公钥。备份的是**新生成的加密份额**，不能用来回滚。启用备份后可用 `-backup-retrieve` 取回，确认妥善分发后再用 `-backup-delete` 清除。

## 原理：为什么 Vault 必须"上锁启动"

```text
磁盘上                Vault 进程内存            解封后
┌──────────────┐     ┌──────────────┐        ┌──────────────┐
│ 密文数据      │ ←── │  根密钥      │ ←──── │ 2 of 3 keys  │
│ （静态加密）  │     │ （解封后加载）│        │ 或 KMS       │
└──────────────┘     └──────────────┘        └──────────────┘
        ▲                    ▲
        └──── 没有根密钥，谁都读不出来（包括拿到磁盘的人）
```

- **静态加密**：Vault 的数据在存储层已经是密文，密钥层次是"unseal key → root key → encryption key → 数据"；
- **Shamir 门限**：避免"一把钥匙丢了一切完蛋"或"一个人就能独吞全部数据"；
- **上锁启动**：Vault 不假设自己运行在可信环境，重启后必须有人/有 KMS 明确授权才能加载密钥。

## 踩坑与检查清单

- **`storage.path` 的相对路径基于进程工作目录**（实测踩坑），生产写绝对路径。
- **内存保护要结合存储后端。** 本机练习用 `disable_mlock=true`。生产使用 `file` 时可配置 `mlock` 和 `IPC_LOCK` 防止敏感内存换出；集成存储 Raft 的取舍见 15.2。
- **生产必须开 TLS**：`tls_cert_file` / `tls_key_file`，并配 `api_addr`、`cluster_addr`（日志里会有 `no api_addr value specified` 的警告）。
- **unseal key 与 root token 分开保管**，且**不要**把 `-format=json` 的 init 输出留在同一台机器上。
- **root token 用完即撤**：日常运维用受限身份；需要时 `vault operator generate-root`。
- **阈值要选得现实**：3-of-5 比 2-of-3 更适合分布式团队，但要保证"任何时刻都能凑齐"（别把 3 份放在同一个人手里）。
- **自动解封把信任转移给了 KMS**：KMS 权限、网络、密钥轮换同样要纳入安全评审。
- **定期演练**：真的重启一次、真的解封一次，确认流程和保管方式都还可用（第 16 章有演练清单）。

我们已验证重启不会丢数据，但这台机器的磁盘如果坏了怎么办？下一章启动另一套 Raft 实例，区分节点容错和快照恢复。
