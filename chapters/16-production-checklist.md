# 第 16 章 生产清单、升级与常见坑

## 需求

> "内部试点跑通了，下周上生产。"
>
> 在上线评审前，你需要一份能逐条打勾的清单，以及一份"出问题时先看什么"的排障手册。

上线前用第一节检查配置和演练记录，变更时按第二节安排升级，遇到故障直接查第三节。第四、五节把一次性评审变成日常检查。**能打勾的依据是验证结果**，例如“恢复后查到了快照时的值”，而不只是“配置了备份”。

## 一、上线前检查清单

### 1. 部署与存储

- [ ] 使用 **Raft（集成存储）**，3 或 5 个节点；节点分布在不同可用区/机架；
- [ ] 存储路径、配置文件路径全部使用**绝对路径**；
- [ ] 配置里显式设置 `api_addr` 与 `cluster_addr`（避免启动日志里的 fallback 警告）；
- [ ] 每个节点的 `node_id` 唯一；
- [ ] 明确**谁负责解封**，以及重启时的操作顺序（先解封再放流量）。

### 2. TLS 与网络

- [ ] listener 启用 TLS（`tls_cert_file` / `tls_key_file`），证书有自动续期方案；
- [ ] 客户端使用 `VAULT_CACERT` 或系统信任链，**不要**用 `VAULT_SKIP_VERIFY=true` 图省事；
- [ ] 只有必要来源能访问 8200/8201（安全组/防火墙）；
- [ ] 若跨机房，确认 Raft 心跳所需的低延迟与带宽。

### 3. Seal / Unseal

- [ ] `vault operator init` 在**安全环境**执行，`-format=json` 的输出不落盘；
- [ ] 手动解封时，unseal key 按门限方案**分人分地保管**（例如 3-of-5），并记录谁能提供哪一份；
- [ ] 自动解封时，分开保管 recovery keys，并验证 KMS 或上游 Vault 的权限、网络和故障恢复方案；
- [ ] **root token 已撤销**；日常靠受限身份，必要时 `vault operator generate-root`；
- [ ] 演练过：真重启 + 真解封 + 数据可读。

### 4. 认证与授权

- [ ] 人用 **OIDC/LDAP**，离职时禁止再次登录，并收回仍然有效的 token；
- [ ] 机器按场景选 **Kubernetes / JWT-OIDC / AppRole**，优先无长期密钥的方案；
- [ ] 没有长期存在的 root 或高权 token；
- [ ] 所有 token 都设置了 `ttl` 或 `period`（没有"永不过期"的 token）；
- [ ] AppRole 的 `secret_id` 设置了有效期与使用次数；常驻 Agent 在重启和 token 到期后都能重新登录；
- [ ] 按操作和路径授予**最小权限**，验证业务身份不能销毁历史版本、修改审计配置或管理数据库连接；
- [ ] 关键策略有单元测试（`vault token capabilities` 断言）。

### 5. 密钥与轮换

- [ ] 能用动态密钥的地方**不用静态密码**（数据库、云凭据优先动态）；
- [ ] 用动态凭据的服务完成"续期 → 续不动就重取 → 重建连接池"三件事，断线重连的认证失败会触发重取而不是原地重试（第 6 章 6.5、6.6）；
- [ ] 动态凭据的**申请失败**和**撤销失败**（账号删不掉）都有告警；
- [ ] 静态密钥有明确的**轮换周期和责任人**；
- [ ] 数据库引擎用 `rotate-root` 接管管理员密码（并演练过恢复）；
- [ ] Transit 密钥配置了 `auto_rotate_period`，历史密文有 `rewrap` 计划；
- [ ] PKI 证书到期前自动重新签发，验证服务重载后实际使用的是新证书；
- [ ] PKI 角色设置了 `allowed_domains`，**不允许任意域名**。

### 6. 审计与监控

- [ ] 启用审计并把日志推到 Vault 主机之外，验证一条通道故障时还有可写的独立通道；
- [ ] 监控设备配置和各接收端的日志连续性，演练过全部通道不可写时的恢复流程（第 13 章）；
- [ ] 监控：节点解封状态、active/standby、Raft quorum、存储容量、请求延迟与 5xx；
- [ ] 对"root 登录""策略变更""审计设备变更""revoke-prefix"这类高危操作设置告警。

### 7. 备份与恢复

- [ ] Raft 快照自动化（频率、保留期、异地保存）；
- [ ] 快照与 unseal key **分开保存**；
- [ ] **做过至少一次真实恢复演练**，并记录耗时；
- [ ] 升级前必做快照（Raft 不支持降级）。

### 8. 版本与变更

- [ ] 已核对生产版本的支持周期、目标版本的升级说明和已知问题；
- [ ] 有预发环境，且升级前在预发跑过一遍本教程的关键验证命令；
- [ ] `vault version-history` 输出已归档。

## 二、升级流程

```text
① 阅读目标版本的 release notes / breaking changes
     https://developer.hashicorp.com/vault/docs/updates/release-notes
② 在预发环境演练升级和恢复，验证 KV 读写、动态凭据申请、Agent 渲染和审计
③ 生产变更前保存快照：vault operator raft snapshot save pre-upgrade.snap
④ 生产逐个节点升级：先 standby，再 active
     每升一个节点：等它重新加入集群 → 解封 → 确认 vault operator raft list-peers 正常
⑤ 全量验证：auth list / secrets list / 关键业务读写 / 动态凭据可用
⑥ 观察 24 小时：错误率、延迟、租约撤销是否正常
```

升级路径以目标版本的官方说明为准，不要假定任意两版都能直接升级。如果节点未重新加入、集群失去多数派或业务验证失败，暂停后续节点的变更，按预先演练的恢复方案处理。

**升级后可能看到的"正常变化"**（以 1.21 → 2.1 为例）：

| 变化 | 说明 |
| --- | --- |
| `vault secrets list` 多出 `agent-registry/` | 2.x 新增的默认挂载 |
| `vault policy list` 多出 `default-ceiling` | 服务端从 2.0.1 起内置；2.0.0 没有这一项是正常的 |
| 部分企业版能力出现在 UI | 仅企业版可用，OSS 不生效 |

## 三、常见坑速查（按症状查）

| 症状 | 最可能的原因 | 先做什么 |
| --- | --- | --- |
| `connection refused` / TLS 报错 | `VAULT_ADDR` 没设或协议错（默认是 https） | `echo "$VAULT_ADDR"`，确认 http/https 与端口 |
| `Code: 503 ... Vault is sealed` | 服务被加封（重启后未解封） | `vault status` → `vault operator unseal` |
| `Code: 403 permission denied` | 策略路径与实际 API 路径不一致 | 看报错里的 URL；用 `vault token capabilities` 对照 |
| `Code: 404 unsupported path` | 路径/引擎类型写错（例如 raft 命令用在 file 存储） | 用 `vault path-help <path>` 查真实路由 |
| KV v2 `kv get` 无数据但退出码 0 | 该版本可能被软删除或销毁 | 看 `deletion_time` 和 `destroyed`；只有软删除能 `undelete` |
| `check-and-set parameter did not match` 或 `required for this call` | 版本冲突，或记录、挂载要求 CAS 但写入未带版本号 | `kv metadata get` 查 `current_version`，核对新内容再写 |
| `Command flags must be provided before positional arguments` | Vault CLI 要求 flag 写在位置参数之前 | 把 `-field=`、`-mount=` 等提前 |
| Agent 报 `error creating file sink` / 找不到文件 | 相对路径基于**进程工作目录**而非配置文件目录 | 全部改绝对路径 |
| `database/config` 写入失败 | 后端连不上（Vault 会立即验证连接） | 先确认数据库可达与凭据正确 |
| `secret-id/accessor/.../destroy` 返回 404 | AppRole 正确路径是 `secret-id-accessor/destroy` | 参照第 8 章 |
| JWT 登录报 `malformed jwt` | 令牌格式不正确 | 核对传给登录接口的是否为完整 JWT |
| 创建角色报 `must have at least one bound constraint` | 未配置绑定条件 | 核对 `bound_audiences`、`bound_claims` 或 `bound_subject` |
| 常规请求和审计管理同时报 `500 internal error` | 可能所有审计通道都不可写 | 先查服务日志、磁盘和接收端，恢复至少一条写入通道 |
| 全部请求突然 403 且 token 无效 | `vault lease revoke -prefix` 撤销的范围误伤了自己的父 token（`vault token revoke` **没有** `-prefix`，写了会报 `flag provided but not defined: -prefix`） | 用另一个身份登录并审计 `sys/leases/revoke-prefix/<prefix>` |
| 重启后数据"消失" | 用了 dev 模式（inmem） | 换非 dev + Raft/file 持久化存储 |
| `raft snapshot save` 报 404 | 存储不是 Raft | 确认存储类型，或改用文件级备份 |

## 四、日常运维节奏建议

| 频率 | 事项 |
| --- | --- |
| 每日 | 检查未解封节点、审计设备、快照是否成功、异常 5xx |
| 每周 | 巡检长生命周期 token/租约；检查即将过期的 TLS 证书 |
| 每月 | 清理无用策略与角色；复核 AppRole / K8s 角色的绑定范围 |
| 每季度 | 轮换静态密钥；Transit `rewrap` 推进；恢复演练 |
| 每半年 | 版本升级评估；unseal key 保管方案复核（人员变动后 rekey） |

## 五、把本教程变成你自己的验证脚本

先做一个只读的冒烟检查：确认服务可用、允许的路径有数据、禁止的路径确实被策略拒绝。**用只有 `app-read` 和默认策略的测试身份**，由运行环境注入 `VAULT_ADDR` 和 `VAULT_TOKEN`。不要把管理员 token、真实密码或某次实验的地址写进脚本。

```bash
#!/usr/bin/env bash
# vault-smoke-test.sh（示意：需要按环境替换地址与身份）
set -euo pipefail

: "${VAULT_ADDR:?请指定预发实例地址}"
: "${VAULT_TOKEN:?请注入受限的测试 token}"

# 1. 服务可用且已解封
vault status >/dev/null || { echo 'vault unavailable or sealed' >&2; exit 1; }

# 2. 关键路径可读（用受限身份，不用 root）
#    注意：版本被软删除时 kv get 的退出码仍是 0（见"常见坑速查"），只判退出码检测不出来，
#    所以这里断言真的取到了数据
vault kv get -format=json -mount=app demo | jq -e '.data.data' >/dev/null \
  || { echo 'app/data/demo unreadable' >&2; exit 1; }

# 3. 查询必须成功，且结果必须是 deny；网络错误或路径不存在不能冒充权限拒绝
CAPS=$(vault token capabilities app/data/db/prod)
[ "$CAPS" = deny ] || { echo 'unexpected access to app/data/db/prod' >&2; exit 1; }

echo '服务状态和 KV 权限检查通过'
```

这段脚本只检查一种身份的权限边界。其他检查按职责拆开，避免为了跑通一个脚本，把管理员权限也发给业务服务：

| 检查 | 执行方 | 通过条件 |
| --- | --- | --- |
| 动态凭据 | 独立的数据库测试任务 | 在测试角色上申请、连接、撤销，再确认旧账号不能新建连接（6.4–6.5） |
| 配置更新 | 应用部署任务 | 更新测试值后，文件和服务实际使用的配置都改变（9.4） |
| 审计 | 独立监控身份和日志平台 | `vault audit list -format=json` 成功且设备列表非空，测试请求在预期接收端有对应响应（13.2） |
| 恢复 | 隔离的灾备演练环境 | 从快照还原后能读取备份时的标记值（15.5） |

## 回到最初的泄露工单

现在再问一次：**谁在用这个账号？换密码会影响谁？泄露后怎样收回？** 你应该能拿出身份与策略清单、审计记录、租约编号以及换号后的连接验证结果。若其中一项仍只能靠猜，就把它写成下一次演练的验收条件。

下一章把常用命令、路径和报错整理在一起，方便值班时按需查找。
