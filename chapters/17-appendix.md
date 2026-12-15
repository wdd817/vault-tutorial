# 第 17 章 附录：速查表与延伸学习

忘了命令写法，查 A、B；策略一直返回 `403`，对照 C 的真实 API 路径；手头已经有错误信息，直接查 D。想检验自己能否独立处理第 1 章的工单，试试 F 的四组练习。

> **注意**：这里按用途列出命令，**不是一段从上到下运行的脚本**。先确认 `VAULT_ADDR`、当前身份和目标路径。`<...>` 是占位符，删除、撤销、恢复等操作只在确认影响范围后执行。解析 JSON 的例子需要 `jq`。

## A. 环境变量速查

| 变量 | 作用 | 示例 |
| --- | --- | --- |
| `VAULT_ADDR` | 服务端地址（默认 `https://127.0.0.1:8200`） | `http://127.0.0.1:8200` |
| `VAULT_TOKEN` | 请求携带的 token | `hvs.xxxx` |
| `VAULT_FORMAT` | 默认输出格式 | `json` |
| `VAULT_CACERT` | 校验服务端证书的 CA | `/etc/vault/ca.pem` |
| `VAULT_CLIENT_CERT` / `VAULT_CLIENT_KEY` | 客户端证书（mTLS） | — |
| `VAULT_NAMESPACE` | 企业版命名空间 | `team-a` |
| `VAULT_SKIP_VERIFY` | 跳过 TLS 校验（**生产禁用**） | `false` |
| `VAULT_DEV_ROOT_TOKEN_ID` | dev 模式 root token | `root` |
| `VAULT_DEV_LISTEN_ADDRESS` | dev 模式监听地址 | `127.0.0.1:8400` |

## B. 命令速查（按主题）

### 服务与状态

```bash
vault status                       # 解封状态（sealed 时退出码 2）
vault --version                    # CLI 版本
vault version-history              # 集群安装过的版本（Vault 1.10+；版本追踪自 1.9.0）
vault server -dev -dev-no-store-token  # 开发模式，另开终端执行客户端命令
vault server -config=.lab/prod.hcl     # 第 14 章的单机实验，不是生产配置
vault monitor -log-level=debug     # 流式日志（排障）
vault debug -duration=2m           # 生成诊断包
```

> **注意**：`vault monitor` 只在服务端**确实产生日志**时才有输出——dev 模式默认 info 级别、也不逐请求记录，所以即使你在读写 secret，它也可能一直静默。要它出内容，先调服务端 `log_level` 或挂审计设备（第 13 章）。

### Seal / Unseal

```bash
vault operator init -key-shares=5 -key-threshold=3
vault operator unseal              # 按提示输入一份解封材料
vault operator seal
vault operator rekey -init -key-shares=5 -key-threshold=3
vault operator generate-root -init
```

### 存储与备份

除本地查看快照的 `inspect` 外，下列操作需要 Raft 集成存储（第 15 章）。在非 Raft 存储（`file`、dev 模式的 inmem）下，各命令的实测表现并不一样：
`raft list-peers` 报 `No raft cluster configuration found`（退出码仍是 0）；`raft join` 报 500 `* raft backend not in use`；
`raft snapshot save` / `restore` 则报 404 `* unsupported path`。

```bash
vault operator raft list-peers
vault operator raft join https://vault-1:8200
vault operator raft snapshot save backup.snap
vault operator raft snapshot inspect backup.snap
# 恢复会覆盖整个目标集群的状态，先按 15.5 核对实例
# vault operator raft snapshot restore backup.snap
```

### KV v2

```bash
vault secrets enable -path=app kv-v2
vault kv put   -mount=app demo username=demo password=s3cr3t
vault kv patch -mount=app demo username=new
vault kv get   -mount=app -version=2 demo
vault kv list  -mount=app
vault kv delete   -mount=app demo
vault kv undelete -mount=app -versions=2 demo
vault kv destroy  -mount=app -versions=1 demo
vault kv rollback -mount=app -version=2 demo
vault kv metadata get -mount=app demo
vault kv metadata put -mount=app -max-versions=3 -cas-required=true demo
vault kv get -mount=app -output-policy demo      # 生成所需策略
# vault kv metadata delete -mount=app demo       # 不可逆：删除全部版本和元数据
```

### 策略

```bash
vault policy list
vault policy write app-read app-read.hcl
vault policy read app-read
vault policy fmt app-read.hcl
# vault policy delete app-read                   # 后续章节仍需该策略，练习时保留
vault token capabilities '<token>' app/data/demo    # 查能力
vault token capabilities app/data/demo            # 查自己
```

### Token

```bash
vault token create -policy=app-read -ttl=20m -display-name=svc
vault token create -type=batch -policy=app-read -ttl=5m   # 必须带 -policy：不带会报 batch tokens cannot be root tokens
vault token create -period=24h -policy=default
vault token create -use-limit=1 -policy=app-read -ttl=10m
vault token lookup '<token>'
vault token lookup -accessor '<accessor>'
vault token renew '<token>'
vault token renew -increment=1h '<token>'
vault token revoke '<token>'
vault token revoke -accessor '<accessor>'          # accessor 只能用 -accessor 传；当位置参数会静默不生效
vault token revoke -mode=orphan '<token>'
vault list auth/token/accessors
```

### 认证方法

```bash
vault auth enable approle
vault write auth/approle/role/ci-runner token_policies=app-read token_ttl=20m token_max_ttl=1h secret_id_ttl=10m secret_id_num_uses=1
vault read -field=role_id auth/approle/role/ci-runner/role-id
vault write -f -field=secret_id auth/approle/role/ci-runner/secret-id
vault write -field=token auth/approle/login role_id='<id>' secret_id='<id>'
vault write -wrap-ttl=120s -f auth/approle/role/ci-runner/secret-id
vault unwrap '<wrapping_token>'
vault write auth/approle/role/ci-runner/secret-id-accessor/destroy secret_id_accessor='<acc>'
vault auth enable kubernetes
vault write auth/kubernetes/config kubernetes_host=... token_reviewer_jwt=... kubernetes_ca_cert=...
vault auth enable jwt
vault write auth/jwt/config oidc_discovery_url=... bound_issuer=...
vault auth enable userpass
vault list auth/userpass/users
vault write auth/userpass/users/alice password=... policies=app-read
vault login -no-store -method=userpass -field=token username=alice password=alice-pw
```

### 动态密钥与租约

```bash
vault secrets enable database
vault write database/config/mysql-app plugin_name=mysql-database-plugin connection_url=... allowed_roles=...
vault write database/roles/app-readonly db_name=mysql-app creation_statements="..." default_ttl=1h max_ttl=24h
vault read database/creds/app-readonly
vault write database/static-roles/legacy-report db_name=mysql-app username=report_user rotation_period=24h
vault read database/static-creds/legacy-report
vault lease lookup '<lease_id>'
vault lease renew -increment=1h '<lease_id>'
vault lease revoke '<lease_id>'
vault list sys/leases/lookup/database/creds/app-readonly
vault write sys/leases/lookup lease_id='<lease_id>'
# vault lease revoke -prefix database/creds/app-readonly  # 整个角色，先看 12.4
# vault write -f database/rotate-root/mysql-app           # 更换建号用的管理员密码，先看 6.9
```

> **注意**：静态角色名（`legacy-report`）也要出现在连接的 `allowed_roles` 里（第 6 章 6.7 有实测说明）。

> **注意**：`lease` 命令适用于**动态密钥/认证方法**签发的租约；token 自己的租约要用 `vault token renew`——对 `auth/token/create/...` 走 `lease renew` 会报 `tokens cannot be renewed through this endpoint`。

### Transit

```bash
vault secrets enable transit
vault write -f transit/keys/payments
vault write -field=ciphertext transit/encrypt/payments plaintext='<base64>'
vault write -field=plaintext  transit/decrypt/payments ciphertext='<vault:v1:...>'
vault write -f transit/keys/payments/rotate
vault write -field=ciphertext transit/rewrap/payments ciphertext='<...>'
vault write -field=hmac transit/hmac/payments algorithm=sha2-256 input='<base64>'
vault write -f transit/datakey/plaintext/payments
vault read transit/keys/payments
# 删除密钥会影响所有历史密文，先看第 10 章
# vault write transit/keys/payments/config deletion_allowed=true
# vault delete transit/keys/payments
```

### PKI

```bash
vault secrets enable pki
vault secrets tune -max-lease-ttl=87600h pki
vault write pki/root/generate/internal common_name="Root CA" ttl=87600h
vault write pki/config/urls issuing_certificates=... crl_distribution_points=...
vault write pki/roles/web-server allowed_domains=example.internal allow_subdomains=true max_ttl=720h
vault write pki/issue/web-server common_name=api.example.internal ttl=24h
vault write pki/revoke serial_number='<serial>'
vault read -field=certificate pki/cert/crl
# 独立的中间 CA 挂载点，流程见 11.6
vault write -field=csr pki_int/intermediate/generate/internal common_name="Intermediate CA" > int.csr
vault write pki_int/intermediate/set-signed certificate=@int.pem
```

### 审计

```bash
vault audit list
vault audit list -detailed
vault audit enable file file_path=/tmp/vault-audit.log
vault audit enable -path=file2 file file_path=/tmp/vault-audit2.log
# vault audit disable file           # 先确认其他通道仍可写，见 13.4
```

> **注意**：`file_path` 必须是**服务端进程**可写的路径。创建专用日志目录并授予运行用户所需权限，不需要为了写日志把服务改成 root 运行。

### 身份与工具

```bash
vault list identity/entity/id
vault write identity/entity/name/alice policies=app-read
vault path-help app/data                     # 服务端路由文档
vault kv get -mount=app -output-policy demo  # 反推所需策略
vault read sys/internal/ui/mounts/app/data/demo   # 查看路径解析结果
```

## C. 路径对照表（KV v2 最容易错的地方）

| 你的意图 | CLI 写法 | 实际 API 路径 | 策略需要的能力 |
| --- | --- | --- | --- |
| 读值 | `vault kv get -mount=app demo` | `app/data/demo` | `read` |
| 写值（新建） | `vault kv put -mount=app demo a=1` | `app/data/demo` | `create`、`update` |
| 局部改 | `vault kv patch -mount=app demo a=1` | `app/data/demo` | `patch` |
| 列目录 | `vault kv list -mount=app` | `app/metadata?list=true` | `list` |
| 看元数据 | `vault kv metadata get -mount=app demo` | `app/metadata/demo` | `read` |
| 软删除 | `vault kv delete -mount=app demo` | `app/data/demo`（DELETE） | `delete` |
| 按版本软删除 | `vault kv delete -mount=app -versions=1 demo` | `app/delete/demo`（POST） | `create`、`update` |
| 恢复 | `vault kv undelete -mount=app -versions=1 demo` | `app/undelete/demo` | `create`、`update` |
| 彻底销毁 | `vault kv destroy -mount=app -versions=1 demo` | `app/destroy/demo` | `create`、`update` |
| 删元数据 | `vault kv metadata delete -mount=app demo` | `app/metadata/demo` | `delete` |
| 用路径语法读 | `vault kv get app/demo`（同样可用） | 先预检 `sys/internal/ui/mounts/app/demo`，再请求 `app/data/demo` | `app/data/demo` 上的 `read`，不单独授权预检路径 |

写策略看 **API 路径**，别把 CLI 的记录名直接抄过去。两种 `kv get` 写法只是挂载预检的路径不同，最终读取的都是 `app/data/demo`。能力列参考 `-output-policy` 的输出；对 `undelete` 和 `destroy`，本书的测试环境只给 `update` 也能成功，授权时应按业务需要核对。

## D. 错误信息索引

| 错误片段 | 含义 | 排查方向 |
| --- | --- | --- |
| `connection refused` / `no such host` | 服务不可达 | 地址、端口、网络、进程是否在跑 |
| `Vault is sealed`（503） | 已加封 | `vault status` → 解封 |
| `permission denied`（403） | 策略不允许 | 对照真实 API 路径与 `token capabilities` |
| `bad token` | token 无效/已撤销/过期 | `vault token lookup`；若拿无效 token 直接查自己，看到的其实是 `permission denied` + `invalid token` |
| `no handler for route "..."`（404） | **没有任何挂载**匹配这个路径（`... route entry not found.`） | `vault path-help <path>` 查真实路由 |
| `unsupported path`（404） | 挂载匹配上了，但该子路径/后端不认（例如把 `raft snapshot` 打在 `file` 存储上） | 确认引擎类型与真实 API 路径 |
| `unsupported operation`（405） | 路径存在，但方法/子命令不对 | 换正确的 HTTP 方法 |
| `check-and-set parameter did not match` | CAS 冲突 | 先读当前版本号 |
| `path already in use` | 挂载/审计设备路径重复 | 换 `-path=` |
| `must have at least one bound constraint` | 认证角色缺少绑定条件 | 加 `bound_audiences`/`bound_claims` |
| `open /var/run/secrets/...` | K8s 认证未显式提供 CA | 传 `kubernetes_ca_cert` |
| `batch tokens cannot be renewed` | 对 batch token 续期 | batch 不支持续期，重建 token |
| `invalid lease` | 这条租约已经不存在（已过期或已撤销） | 别继续 `renew`，重新申请一份凭据（第 6 章 6.5、6.6） |
| `lease not found` | 同上，`renew`/撤销一条已消失的租约时的说法 | 同上 |
| `"<role>" is not an allowed role` | 角色名不在连接的 `allowed_roles` 里 | 补 `allowed_roles`（第 6 章 6.2、6.7） |
| `flag provided but not defined` | 参数名写错 | `vault <cmd> -help` |
| `Command flags must be provided before positional arguments` | flag 位置错（Vault CLI 要求 flag 写在位置参数前） | flag 提前 |
| `invalid character '-' in numeric literal` | CLI 把路径当数字解析（如 `pki/crl/pem`） | 用 `pki/cert/crl` |

## E. 概念对照：Vault 术语与"传统做法"

| Vault 术语 | 传统对应物 | 一句话理解 |
| --- | --- | --- |
| Secrets Engine | 一个专门的密钥库/服务 | 可挂载的"柜子"，如 KV、数据库、PKI、Transit |
| Auth Method | 统一登录入口 | 把外部身份换成 Vault token |
| Policy | IAM 策略 / sudoers | 路径 + 能力的白名单，默认拒绝 |
| Token | 会话票据 | 访问 Vault 的凭证，通常有有效期，可在期限内多次使用 |
| Lease | 租约 | 跟踪动态凭据的寿命和回收操作，不是所有有期限的对象都会返回租约编号 |
| Seal / Unseal | 开保险柜 | 启动即上锁，达到阈值才能解锁 |
| Barrier | 静态加密层 | 磁盘上只有密文 |
| Identity / Entity | 统一用户目录 | 多种登录方式归并到同一个"人" |
| Audit Device | 审计日志 | 请求+响应全量记录，敏感值 HMAC |
| Response Wrapping | 一次性取件码 | 用一次性 token 安全投递密钥 |

## F. 四组自测：能独立处理最初的工单吗？

**基础篇（第 1–4 章）：写错和删错分别怎么办？**

用同一条测试记录演示覆盖、回滚和软删除。说出哪一步会增加版本号，哪一步能用 `undelete` 恢复，以及为什么回滚 Vault 记录不会修改数据库密码。

**核心篇（第 5–9 章）：谁能读，服务如何换号？**

分别以 Alice 和 Runner 的身份读 `demo`、尝试读 `db/prod`。让 Agent 渲染一次新配置，解释为什么不能用同一份 `secret_id` 再登录。做了 MySQL 实验的话，再验证旧连接可用和旧账号能重新登录是两件不同的事。

**进阶篇（第 10–13 章）：泄露后，怎样判断影响范围？**

验证采集端能加密却不能解密。分别说明证书序列号、租约编号和 token accessor 能收回什么。再从审计日志中找出一对请求和响应，说明怎样区分尝试读取和成功读取。

**生产篇（第 14–16 章）：服务恢复了，数据也恢复了吗？**

先用 `file` 验证重启后需要解封，再在独立的 Raft 实例里把 `after` 恢复成 `before`。按第 16 章记录恢复耗时和验证结果，列出还没有演练过的故障。

## G. 文档与延伸阅读

- Vault 文档首页：[developer.hashicorp.com/vault/docs](https://developer.hashicorp.com/vault/docs)
- 发行说明（版本与破坏性变更）：[Release notes](https://developer.hashicorp.com/vault/docs/updates/release-notes)
- 重要变更与弃用：[Important changes](https://developer.hashicorp.com/vault/docs/updates/important-changes) / [Deprecation notices](https://developer.hashicorp.com/vault/docs/updates/deprecation)
- 公开 CHANGELOG（最细粒度）：[github.com/hashicorp/vault/blob/main/CHANGELOG.md](https://github.com/hashicorp/vault/blob/main/CHANGELOG.md)
- 二进制发布与校验和：[releases.hashicorp.com/vault](https://releases.hashicorp.com/vault)
- 版本支持周期：[endoflife.date/hashicorp-vault](https://endoflife.date/hashicorp-vault)
- 教程库（动手实验）：[developer.hashicorp.com/vault/tutorials](https://developer.hashicorp.com/vault/tutorials)
- API 参考（写 SDK 时查）：[developer.hashicorp.com/vault/api-docs](https://developer.hashicorp.com/vault/api-docs)
- CLI 参考：[developer.hashicorp.com/vault/docs/commands](https://developer.hashicorp.com/vault/docs/commands)
- 社区讨论：[discuss.hashicorp.com/c/vault](https://discuss.hashicorp.com/c/vault)

## H. 版本差异怎么查

示例基线是 **Vault v2.1.1 社区版**。参数不认识时用 `vault --version` 和对应子命令的 `-help` 查 CLI；路径或返回字段不同，用 `vault status` 看服务端版本，再用 `vault path-help <path>` 查当前挂载。1.21.x 没有示例中的 `agent-registry/` 默认挂载，1.21.x 和 2.0.0 也没有 `default-ceiling`，不必为匹配示例输出而手动补建。
