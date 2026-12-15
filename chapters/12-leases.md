# 第 12 章 租约、续期与撤销

## 需求

> 报表任务的运行日志可能包含一份临时数据库密码。值班同事要先查清这个角色签发了多少账号，再决定只收回一份，还是让所有使用这个角色的服务一起换号。

第 6 章从应用角度讲了如何保持连接。本章从值班人员的角度处理同一批凭据：**找出仍有效的租约，确定影响范围，执行撤销并核实结果**。先别急着按到期时间查，带有效期的东西不一定都有可操作的租约编号。

## 动手

### 12.1 先看手里有什么编号

| 对象 | 如何管理 | 原因 |
| --- | --- | --- |
| 数据库动态凭据 | `vault lease lookup/renew/revoke` | 签发时返回非空 `lease_id`，到期要清理后端账号 |
| Vault service token | `vault token lookup/renew/revoke` | 用 token 或 accessor 管理，不把它当成业务租约编号 |
| PKI 证书 | 按序列号吊销，到期前重新签发 | 角色启用 `generate_lease` 时才额外登记租约，不能靠续租改写证书 |
| KV v2 记录 | 按路径和版本管理 | 即使配置了定时软删除，也没有可续的租约 |
| Transit 数据密钥 | 应用管理使用和销毁 | 本例 `datakey` 响应的 `lease_id` 为空，`lease_duration` 为 0 |

不用数据库也能做下面的对照。创建一个短期 service token，分别看它的 TTL 和租约字段：

```bash
TOKEN=$(vault token create -policy=default -ttl=30m -field=token)
vault token lookup -format=json "$TOKEN" | jq '.data | {accessor, ttl, type, renewable, lease_id}'
vault list sys/leases/lookup/auth/token/create
```

第一条查询里 `ttl` 在倒计时，`lease_id` 却是 `null`。第二条查询仍能列出记录，因为 Vault **内部也跟踪 service token 的过期时间**。列表里的末段不是 accessor。第 5 章提醒不要对 `auth/token/create` 批量撤销，正是因为这个前缀也覆盖了管理身份。

### 12.2 先列清单，再查单条

下面的实操需要第 6 章仍在运行的 MySQL 和 `app-readonly` 角色。没有数据库时可以对照回显阅读，下一章的审计实验不依赖 MySQL。

6.5 里的租约已经撤销。先为本次演练申请两份，模拟订单服务和报表任务。只保留编号，不把密码打印出来：

```bash
DB_PREFIX=database/creds/app-readonly
ORDERS_ID=$(vault read -format=json "$DB_PREFIX" | jq -er '.lease_id')
REPORT_ID=$(vault read -format=json "$DB_PREFIX" | jq -er '.lease_id')
vault list "sys/leases/lookup/$DB_PREFIX"
```

清单返回的是编号的最后一段，还可能包含其他实验留下的租约。把它和 `$ORDERS_ID`、`$REPORT_ID` 的末段对照。**列出清单能看到数量，不一定能看出归属**；真实任务应记录任务号与租约编号的对应关系，并限制清单的访问权限。

用完整编号查看订单服务这条租约：

```bash
vault lease lookup "$ORDERS_ID"
```

```text
Key             Value
---             -----
expire_time     2026-09-23T21:30:00+08:00
id              database/creds/app-readonly/AbC123...
issue_time      2026-09-23T20:30:00+08:00
last_renewal    <nil>
renewable       true
ttl             59m59s
```

### 12.3 续期：订单服务还要继续运行

```bash
vault lease renew -increment=1h "$ORDERS_ID"
vault lease lookup "$ORDERS_ID"
```

第一条返回新租期，第二条可以核对 `last_renewal` 和 `expire_time`。以下是第一条的输出示例：

```text
Key                Value
---                -----
lease_id           database/creds/app-readonly/AbC123...
lease_duration     1h
lease_renewable    true
```

`-increment` 是请求值，不是保证值。`app-readonly` 的 `max_ttl` 是 24 小时，从首次签发时算起。只要还在上限内，续期不会改变用户名和密码。

**接近上限时看哪个字段？** 下面是另一组短租约的回显，供对照，不需要另建角色。测试角色 `app-max` 的初始租期是 20 秒、最长 45 秒；签发约 1 秒后请求续 1 小时，实际只得到 44 秒：

```text
Key                Value
---                -----
lease_id           database/creds/app-max/2hP4hT0BLllCMi541JTU8Y28
lease_duration     44s
lease_renewable    true

WARNING! The following warnings were returned from Vault:

  * TTL of "1h" exceeded the effective max_ttl of "44s"; TTL value is capped
  accordingly
```

因此要按 `lease_duration` 安排下一次操作。接近上限时提前换号；如果查询已经返回 `invalid lease`，续期也只会得到 `lease not found`，应按 6.6 重新申请并重建连接池。

### 12.4 撤销：只影响报表任务，还是整个角色？

**已知泄露的是哪一份。** 只撤销报表任务，再查两条租约：

```bash
vault lease revoke "$REPORT_ID"
vault lease lookup "$REPORT_ID"   # 撤销完成后：400，invalid lease
vault lease lookup "$ORDERS_ID"   # 应仍能看到剩余 TTL
```

最后一行才是本次演练的关键：报表任务失去账号，订单服务不受影响。这就是动态凭据相比共享密码的价值。

**无法确认泄露范围。** 只有在确认同一角色下的所有账号都应该失效时，才考虑按前缀撤销。先重新列清单，确认每个依赖方都已准备好换号。

```bash
vault list "sys/leases/lookup/$DB_PREFIX"
```

> **警告**：下面两种收尾方式只选一种。仅在本机专用实例、确认清单里没有其他服务的租约时，才演练批量撤销。不要对 `auth/token/create` 做这个实验。

```bash
# 常规收尾：只撤销本次演练剩下的一份
vault lease revoke "$ORDERS_ID"

# 可选：改为撤销这个角色的全部租约（需要 sudo）
# vault lease revoke -prefix "$DB_PREFIX"
```

### 12.5 验收：请求成功、租约消失和账号失效是三件事

批量撤销返回 `All revocation operations queued successfully!`，表示已入队。要确认处理完成，还要从三个位置核对：

1. **Vault**：按编号 `lookup`，确认目标租约不再有效。只收到 `403` 说明查询权限或身份有问题，不能当成已撤销。
2. **数据库**：插件需要执行清理。若 MySQL 不可达，Vault 会重试；检查服务日志和后端账号，不能只看请求回显。
3. **应用**：验证旧账号不能新建连接。如果要立即断开存量会话，还要在数据库或连接池侧处理。第 6 章已经观察过 MySQL 的 `DROP USER` 不会主动断开旧连接。

还要检查**谁能继续申请**。如果泄露的是 Vault token，而不只是某份数据库密码，先限制继续签发的能力，按第 7 章撤销相关 token，并复查它签出的租约。

### 12.6 租约相关的策略

给应用/值班人员配租约权限时，常用的几条路径：

| 路径 | 能力 | 用途 |
| --- | --- | --- |
| `sys/leases/renew` | `update` | 续期（`default` 策略已包含） |
| `sys/leases/lookup` | `update` | 按编号查询单条租约（本例的 `default` 已包含） |
| `sys/leases/revoke/*` | `update` | 撤销单条（**不需要 `sudo`**） |
| `sys/leases/revoke-prefix/*` | `sudo` + `update` | 批量撤销（危险，**必须 `sudo`**） |
| `sys/leases/lookup/*` | `list` + `sudo` | 浏览租约清单（**两者缺一即 403**） |

**按编号查一条和列出整个前缀不是同一项权限。** 在 2.1.1 上，`vault lease lookup -output-policy` 的示例会列出 `sudo`，但本章实测查单条只需 `update`。`-output-policy` 适合定位路径，最终权限要用受限身份验证。

**撤销一条和批量撤销也要分开授权。** 5.5 选了一个没有签发过凭据的测试前缀，用它对比有无 `sudo` 的结果。

例如，值班人员可以列出数据库租约，但只允许对 `app-readonly` 做单条或批量撤销：

```hcl
# lease-operator.hcl
path "sys/leases/lookup/database/creds/*" {
  capabilities = ["list", "sudo"]
}

path "sys/leases/revoke/database/creds/app-readonly/*" {
  capabilities = ["update"]
}

path "sys/leases/revoke-prefix/database/creds/app-readonly" {
  capabilities = ["sudo", "update"]
}
```

注意最后两条：单条撤销的路径末尾要匹配具体编号，批量撤销的路径则精确到角色名。不要直接给 `sys/leases/revoke-prefix/*`，否则授权范围会扩大到数据库以外的凭据。

## 值班记录应该留下什么？

记下受影响的任务、租约编号或前缀、操作时间和验证结果，不记录明文密码。只撤销一份时，还要留下其他服务仍可用的证据；批量撤销时，要确认所有依赖方都已换号。

下一章回答"谁在什么时候做了什么"——审计设备。
