# 第 7 章 Token：一切访问的通行证

## 需求

> 安全同学问了你三个问题：
>
> 1. "你们那个 CI 用的 Vault token，是**永久的**吗？"
> 2. "一个 token 泄露了，怎么把它和它派生出来的一串 token **一次性**干掉？"
> 3. "有些 job 只跑一次，能不能给它一个**用完就废**的凭证？"
>
> 这三个问题的答案都在 token 的**生命周期**里。

本章只需要第 4 章的 `app/demo` 和第 5 章的 `app-read`，不需要数据库。先用管理员身份签发测试 token，分别观察**有效时间、父子关系、使用次数**。如果做过第 6 章，记住这里续的是访问 Vault 的 token，不是 MySQL 账号的租约。

## 动手

### 7.1 先看清楚一个 token 的"户口本"

```bash
TOKEN=$(vault token create -policy=app-read -ttl=30m -display-name=svc-api -field=token)
vault token lookup "$TOKEN"
```

```text
Key                 Value
---                 -----
accessor            SEFeK167s3XRQuS5BTB6NgUp
creation_time       1790165111
creation_ttl        30m
display_name        token-svc-api
entity_id           n/a
expire_time         2026-09-23T20:35:11.9447149+08:00
explicit_max_ttl    0s
id                  hvs.CAESIGqsQero...
issue_time          2026-09-23T20:05:11.9447149+08:00
meta                <nil>
num_uses            0
orphan              false
path                auth/token/create
policies            [app-read default]
renewable           true
ttl                 29m59s
type                service
```

看下面四组字段，就能判断它能做什么、还能用多久：

| 字段 | 含义 | 注意 |
| --- | --- | --- |
| `policies` | 附带的策略 | 建 token 时只能是**创建者自身策略的子集**（除非有 `sudo`） |
| `ttl` / `creation_ttl` | 剩余寿命 / 初始寿命 | `ttl` 会随时间递减 |
| `explicit_max_ttl` | 单独写进 token 的有效期上限 | `0s` 表示未额外指定，普通 token 仍受服务端上限约束 |
| `renewable` | 是否可续期 | 允许续期不代表能无限续期 |

### 7.2 TTL 与续期

先不指定时长，观察第一次续期的结果：

```bash
vault token renew "$TOKEN"
```

```text
Key                  Value
---                  -----
token                hvs.CAES...
token_duration       30m
...
```

再指定时长，比较第二次返回的 `token_duration` 和查询到的 `ttl`：

```bash
vault token renew -increment=1h "$TOKEN"
vault token lookup "$TOKEN"
```

- **续期是"重置时钟"，不是"累加"**：`token_duration` 会回到请求的增量（受服务端 `max_lease_ttl` 与 token 的 `explicit_max_ttl` 限制）。
- **每个挂载点都有 `default_lease_ttl` / `max_lease_ttl`**，token 的 TTL 不能超过对应上限（token 挂载点的上限可用 `vault read sys/auth/token/tune` 查看）。
- 如果需要长期运行，可以给 service token 设置续期周期，下一节会说明条件。

### 7.3 两种 token 类型，以及周期续期

#### service token（默认）

7.1 的 `type` 就是 `service`。Vault 保存它的记录，因此可以查询、单独撤销，也可以配置成可续期。对于只跑几分钟、数量很多的任务，还可以选另一种类型。

#### batch token

```bash
BT=$(vault token create -type=batch -policy=app-read -ttl=5m -field=token)
VAULT_TOKEN="$BT" vault token lookup
```

```text
Key                 Value
---                 -----
accessor            n/a          ← 批量 token 没有 accessor
creation_ttl        5m
display_name        token
policies            [app-read default]
renewable           false        ← 不可续期
ttl                 4m59s
type                batch
```

批量 token 的特点：

| 特性 | batch | service |
| --- | --- | --- |
| 是否落盘 | 否（加密后自带信息） | 是 |
| 可续期 | ❌（`batch tokens cannot be renewed`） | 取决于 `renewable` |
| 可撤销（单个） | ❌ | ✅ |
| 可否 `token lookup` | ✅（只读自己的信息，`accessor: n/a`） | ✅ |
| 性能 | 高（无存储写入） | 一般 |
| 适用 | 高频、短命、无需撤销 | 需要撤销/续期的场景 |

> **决策口诀**：**需要"随时能撤销"就用 service；只追求吞吐且能接受"等它自然过期"就用 batch。**

#### periodic：让 service token 定期续期

```bash
PER=$(vault token create -policy=default -period=24h -field=token)
vault token lookup "$PER"      # creation_ttl 24h, period 24h
vault token renew "$PER"       # token_duration 仍然是 24h
vault token renew "$PER"       # 再续仍然是 24h
vault token revoke "$PER"      # 演示结束，收回这张长期票据
```

周期不是第三种 `type`。这里签发的仍是 service token，每次成功续期后 TTL 重置为 24 小时。没有额外的 `explicit_max_ttl` 时，只要在每个周期结束前成功续期，就能一直使用。服务停止续期后，它会在剩余 TTL 耗尽时失效。

> **安全提示**：周期 token 适合能按时续期的服务。还要保留主动撤销渠道，例如通过下一节的父 token 或 7.5 的 accessor 撤销。

### 7.4 父子关系与级联撤销（重点）

用当前 token 创建的 token 是它的**子 token**，形成一棵树。

父 token 需要在 `auth/token/create` 上有 `update`。默认情况下，子 token 的策略名还必须是父 token 策略名的子集。因此给父 token 两份策略：`token-admin` 负责创建子 token，`app-read` 负责读配置。子 token 只继承后者和默认策略，不需要给父 token 额外的 `sudo`。

```bash
cat > token-admin.hcl <<'EOF'
path "auth/token/create" {
  capabilities = ["update"]
}
EOF
vault policy write token-admin token-admin.hcl

# 用 root 建父 token（父身份换成 token-admin）
PARENT=$(vault token create -policy=token-admin -policy=app-read -ttl=30m -display-name=parent -field=token)
# 用父 token 建子 token
CHILD_TOKEN=$(VAULT_TOKEN="$PARENT" vault token create -policy=app-read -ttl=15m -display-name=child -field=token)

# 子 token 是可用的：查得到、也读得到 app/data/demo
VAULT_TOKEN="$CHILD_TOKEN" vault kv get -mount=app demo
vault token lookup "$CHILD_TOKEN"
```

```text
Key                 Value
---                 -----
accessor            8fLQ2xNvT4mRbZ0kPq7YdW1s
creation_ttl        15m
display_name        token-child
path                auth/token/create
policies            [app-read default]
renewable           true
ttl                 14m59s
type                service
```

（节选：完整输出还有 `creation_time`、`entity_id`、`expire_time`、`explicit_max_ttl`、`id`、`issue_time`、`meta`、`num_uses`、`orphan`。）

> **反例（很常见）**：父 token 只带 `app-read` 就去建子 token，会直接 403——它连 `auth/token/create` 都没有：
> ```text
> Error creating token: Error making API request.
>
> URL: POST http://127.0.0.1:8200/v1/auth/token/create
> Code: 403. Errors:
>
> * 1 error occurred:
> 	* permission denied
> ```
>
> 如果父 token 有 `update`，但没有子 token 要求的策略名，会收到 `Code: 400`、`child policies must be subset of parent`。即使两份策略的内容相同，名称不同也不算子集。`sudo` 可以放宽这项限制，不要把它当成常规解决办法。

撤销父 token 会**连同所有子 token 一起失效**：

```bash
vault token revoke "$PARENT"
vault token lookup "$CHILD_TOKEN"
```

```text
Error looking up token: Error making API request.
URL: POST http://127.0.0.1:8200/v1/auth/token/lookup
Code: 403. Errors:
* bad token
```

这就回答了第二个问题：按任务划分父子关系，撤销某个任务的父 token 就能收回整棵子树。这里的“父”指签发关系，和拥有全局管理权限的 root token 是两回事。

如果只想撤销父而保留子（较少用，例如"换发父 token 但不影响在跑的子任务"）：

```bash
# 再备一对父子，专门演示 -mode=orphan
P2=$(vault token create -policy=token-admin -policy=app-read -ttl=30m -display-name=p2 -field=token)
C2=$(VAULT_TOKEN=$P2 vault token create -policy=app-read -ttl=15m -display-name=c2 -field=token)

vault token revoke -mode=orphan "$P2"
vault token lookup "$C2"        # 仍然可用
vault token revoke "$C2"        # 记得手动收回
```

### 7.5 accessor：平时用它，别用 token 本身

`token id` 可以直接用来读取数据。`accessor` 是运维用的标识符，有管理权限的人可以用它查询、续期或撤销 token，却不能拿它代替 token 读取业务数据。回到 7.1 创建的 `$TOKEN`（若已过期，重新执行 7.1）：

```bash
ACC=$(vault token lookup -format=json "$TOKEN" | jq -r '.data.accessor')
vault token lookup -accessor "$ACC"
vault token renew -accessor "$ACC"
vault token revoke -accessor "$ACC"     # 撤销后原 token 立刻失效
vault list auth/token/accessors         # 列出所有 accessor（需要权限）
```

工单里需要标识某个 token 时，优先使用 accessor，别贴出 token 本身。accessor 仍能被有管理权限的人用于撤销操作，也要限制可见范围。

### 7.6 一次性 token：`-use-limit`

`-use-limit=N` 是**按请求次数**计的：每次 `vault kv get`（无论 `-mount=` 写法还是位置参数 `app/demo` 写法）**恰好消耗 1 次**。挂载预检不会额外计数，也不需要你在策略里额外授权 `sys/internal/ui/mounts/...`——那份路径的 capabilities 查询可以一直显示 `deny`，命令照样读得到：

```bash
ONE=$(vault token create -policy=app-read -ttl=10m -use-limit=1 -display-name=one-shot -field=token)
VAULT_TOKEN="$ONE" vault kv get -mount=app demo    # 第一次：成功
VAULT_TOKEN="$ONE" vault kv get -mount=app demo    # 第二次：失败
```

额度用完之后，下一次请求直接被拒。结合 `invalid token` 判断失败原因，不能只看退出码 `2`：

```text
Error making API request.

URL: GET http://127.0.0.1:8200/v1/sys/internal/ui/mounts/app
Code: 403. Errors:

* 2 errors occurred:
	* permission denied
	* invalid token
```

这里限制的是用 token 发请求的次数。第 8 章还会遇到两种“一次性”：只能领取一次登录凭证，以及只能用这份凭证登录一次。它们都不等于登录后的 token 只能读一次。

### 7.7 其他常用参数（`vault token create -help` 实测）

| 参数 | 用途 |
| --- | --- |
| `-ttl=1h` | 初始 TTL |
| `-explicit-max-ttl=24h` | 硬上限，续期无法突破 |
| `-period=24h` | 周期 token |
| `-orphan` | 不挂在当前 token 下（撤销父不影响它） |
| `-no-default-policy` | 不附带 `default` 策略（**慎用**，很多客户端依赖它） |
| `-policy=...` | 指定策略（可多次传） |
| `-use-limit=N` | 最多使用 N 次 |
| `-type=batch` | 批量 token |
| `-metadata=k=v` | 附加元数据，会进入审计日志（便于归属追踪） |
| `-display-name=...` | 人类可读的名字 |

## 原理：token 是怎么被验证的

```text
请求 ── Header: X-Vault-Token: hvs.xxxx ──▶ Vault
   │
   ├─ service token：用 token id 查到存储中的记录
   │     → 得到 policies、ttl、use 计数、父 token
   │     → 检查是否过期 / 超次数 / 被撤销
   ├─ batch token：解密 token 自带的信息（无需存储查询）
   │     → 检查过期时间
   └─ 通过后把 policies 交给策略引擎做授权（第 5 章）
```

由此可以解释几个"反直觉"的现象：

- 为什么 batch token 没有 accessor、不能撤销：**它的状态不在服务端**。
- 为什么撤销父 token 会连带撤销子 token：**树关系需要维护一致性**（Vault 会递归清理）。
- 为什么改了策略无需重新登录：**授权时实时按路径计算**，token 只带"策略名单"。

## 踩坑与检查清单

- **省略 `-ttl` 不等于永不过期。** 普通 token 会采用适用的默认 TTL；用 `vault token lookup` 核对实际值，别从 dev 初始 root token 推断普通 token 的行为。
- **root token 只能用于"初始化 + 建人/建策略"**，用完立刻撤销。更稳妥的是用 `vault operator generate-root` 流程按需生成（第 14 章）。
- **token 的 `id` 与 `accessor` 要区别对待**：日志、工单只写 accessor。
- **`-no-default-policy` 会让 Vault Agent、CLI 自省等功能失效**，除非你清楚后果，否则别加。
- **撤销要"从根上撤"**：只撤子 token 而放着父 token，等于没撤（父 token 可以再建新的子 token）。
- **批量 token 无法单独撤销**：设计上不要把 batch token 用于"需要即时止损"的场景。
- **`vault list auth/token/accessors` 需要权限**（`auth/token/accessors` 的 `list`），用 root 或专门的管理 token 执行。
- **注意 token 也会出现在审计日志里**（HMAC 之后，第 13 章），所以"用了哪个 token"是可追溯的。

本章为了观察生命周期，都由管理员签发测试 token。真实的 CI 不能每次开跑都找管理员要一张。下一章让人和机器各自证明身份，直接向 Vault 换取 token。
