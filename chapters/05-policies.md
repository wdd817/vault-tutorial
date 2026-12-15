# 第 5 章 策略：把“能读什么”写成代码

## 需求

> 开发人员 Alice 需要读 `app/demo`，但不能读生产库密码 `app/db/prod`。怎样把这个边界写进 Git，让同事能审查、CI 能验证？

用第 4 章留下的两条记录做对照。先写一份策略，给 Alice 登录后拿到的 token 附上它，再分别验证一次成功和一次拒绝。跑通这个最小例子后，再看目录、通配符、值班权限和按用户隔离的写法。

## 动手

### 5.1 最小可用策略：只读一个路径

还记得 `vault kv get` 输出的 `Secret Path` 吗？策略中的 `path` 就写它，`capabilities` 列出允许的操作。Alice 只需要读值，不需要列目录。

```bash
cat > app-read.hcl <<'EOF'
path "app/data/demo" {
  capabilities = ["read"]
}
EOF
vault policy write app-read app-read.hcl
```

```text
Success! Uploaded policy: app-read
```

如果不确定该写哪个路径，把 `-output-policy` 加在位置参数之前。CLI 会打印这条命令对应的策略示例，不会执行目标读写。先对照读值：

```bash
vault kv get -mount=app -output-policy demo
```

```text
path "app/data/demo" {
  capabilities = ["read"]
}
```

```bash
vault kv put -mount=app -output-policy demo password=x
```

```text
path "app/data/demo" {
  capabilities = ["create", "update"]
}
```

```bash
vault kv list -mount=app -output-policy
```

```text
path "app/metadata" {
  capabilities = ["list"]
}
```

对比三次输出：写值还要 `create` / `update`，列根目录则要 `app/metadata` 的 `list`。即使给了 `app/metadata/demo` 的 `read`，也只是能看这一条记录的元数据。后两种需求都不属于 Alice，所以不把这些规则加入 `app-read`。

### 5.2 挂上身份并验证

管理员先启用 `userpass`（用户名和密码登录），创建用户 `alice`，并指定她登录时应获得的策略：

```bash
vault auth enable userpass
vault write auth/userpass/users/alice password=alice-pw policies=app-read
```

现在模拟 Alice 登录，把返回的 token 存进变量，只用它读一次 `demo`：

```bash
ALICE_TOKEN=$(vault login -no-store -field=token -method=userpass username=alice password=alice-pw)
VAULT_TOKEN="$ALICE_TOKEN" vault kv get -mount=app demo
```

```text
== Secret Path ==
app/data/demo
...
====== Data ======
Key         Value
---         -----
password    r0tated
```

如果按第 4 章做过回滚，最新版本只有 `password`。这里要验证的是 Alice 能读到当前值。`-no-store` 不会改动本地登录记录，命令前的 `VAULT_TOKEN=...` 也只对本次调用生效。用同一个 token 再试生产库路径：

```bash
VAULT_TOKEN="$ALICE_TOKEN" vault kv get -mount=app db/prod
```

```text
Error reading app/data/db/prod: Error making API request.

URL: GET http://127.0.0.1:8200/v1/app/data/db/prod
Code: 403. Errors:

* 1 error occurred:
	* permission denied
```

> **看错误里的 URL**：`/v1/app/data/db/prod`。Vault 报错时一定会告诉你**它实际请求的路径**，这是排查 403 的第一手线索。
>
> 本次退出码是 `2`，其他服务端错误也可能返回 `2`。要确认是拒绝访问，还要看 `403` 和 `permission denied`。

用 root 替 alice 做能力查询（排障必备）：

```bash
vault token capabilities "$ALICE_TOKEN" app/data/demo      # read
vault token capabilities "$ALICE_TOKEN" app/data/db/prod   # deny
vault token capabilities "$ALICE_TOKEN" app/metadata      # deny
```

### 5.3 路径匹配：`+` 与 `*`

策略的路径支持两种通配符，语义差别很大：

| 写法 | 含义 | `kvteam/a/config` | `kvteam/a/b/config` |
| --- | --- | --- | --- |
| `kvteam/+/config` | `+` 匹配**恰好一个**路径段 | ✅ | ❌ |
| `kvteam/*` | `*` 匹配**任意长度的剩余部分**（只能出现在末尾） | ✅ | ✅ |

为了看清两条规则同时匹配时谁生效，给它们不同的能力。下面直接查权限，无需真的创建 `kvteam/` 挂载：

```bash
cat > wildcard-demo.hcl <<'EOF'
path "kvteam/+/config" {
  capabilities = ["read"]
}

path "kvteam/*" {
  capabilities = ["list"]
}
EOF
vault policy write wildcard-demo wildcard-demo.hcl
TOKEN=$(vault token create -policy=wildcard-demo -ttl=10m -field=token)
vault token capabilities $TOKEN kvteam/a/config      # read
vault token capabilities $TOKEN kvteam/a/b/config    # list
vault token capabilities $TOKEN kvteam/a             # list
```

第一条最值得看：两个模式都能匹配 `kvteam/a/config`，结果却只有 `read`。Vault 在这两个不同的模式中选中了优先级更高的 `kvteam/+/config`，没有把另一个模式的 `list` 加进来。后两条都只匹配 `kvteam/*`。

### 5.4 capabilities 全表与优先级

策略块里的 `capabilities` 可以取这些值：

| 能力 | 含义 | 典型用途 |
| --- | --- | --- |
| `create` | 创建新条目 | KV 写入新 key |
| `read` | 读取 | 读密钥、读配置 |
| `update` | 修改已有条目 | KV 覆盖写、transit 加密（**注意：加密也用 update**） |
| `patch` | 局部修改 | KV v2 `patch` |
| `delete` | 删除 | 软删除 |
| `list` | 列目录 | `vault kv list` |
| `sudo` | 访问受保护的 `sys/` 端点 | 撤销租约、管理挂载 |
| `deny` | 显式拒绝 | 覆盖更宽的通配规则 |

**先选路径规则，再看能力。** 对同一个匹配模式，多份策略的能力取并集，其中的 `deny` 优先。对不同的模式，要先比较路径优先级。例如，用精确路径从通配授权中排除一项：

```bash
cat > deny-wins.hcl <<'EOF'
path "app/data/secret-x" {
  capabilities = ["deny"]
}

path "app/data/*" {
  capabilities = ["read", "update"]
}
EOF
vault policy write deny-wins deny-wins.hcl
TOKEN=$(vault token create -policy=deny-wins -ttl=10m -field=token)
vault token capabilities $TOKEN app/data/secret-x   # deny
vault token capabilities $TOKEN app/data/demo       # read, update
```

```text
deny
read, update
```

`secret-x` 命中精确的拒绝规则，`demo` 只命中通配授权。反过来，不能指望一条宽泛的 `deny` 一定盖过更具体的允许规则。也别给已有写权限的 token 追加一份同路径的只读策略来“收权”：要撤掉原来的写授权。

### 5.5 值班权限：什么时候需要 `sudo`？

值班同事需要在事故时批量收回某个角色签发的临时凭据。每份凭据有一个租约编号，编号的开头标明它来自哪个角色。比如 `database/creds/app-readonly/…` 就是下一章要创建的只读账号。第 12 章再处理真正的租约，这里只验证授权。

批量撤销要调用受保护的路径。给两个临时 token 配置相同的路径，一个只有 `update`，另一个额外有 `sudo`。为了不影响后面的练习，只授权一个**没有签发过任何凭据的测试前缀**：

```bash
vault policy write lease-admin-nosudo - <<'EOF'
path "sys/leases/revoke-prefix/database/creds/acl-test" {
  capabilities = ["update"]
}
EOF
vault policy write lease-admin - <<'EOF'
path "sys/leases/revoke-prefix/database/creds/acl-test" {
  capabilities = ["update", "sudo"]
}
EOF
NO_SUDO=$(vault token create -policy=lease-admin-nosudo -ttl=20m -field=token)
SUDO=$(vault token create -policy=lease-admin -ttl=20m -field=token)
PREFIX=database/creds/acl-test
vault token capabilities "$NO_SUDO" "sys/leases/revoke-prefix/$PREFIX"  # update
vault token capabilities "$SUDO"    "sys/leases/revoke-prefix/$PREFIX"  # sudo, update
```

`capabilities` 告诉你策略给了什么，并不告诉你端点要求什么。只在本书的 dev 环境执行下面这组对照，保持 `PREFIX` 不变：

```bash
VAULT_TOKEN="$NO_SUDO" vault lease revoke -prefix "$PREFIX"  # 预期 403
VAULT_TOKEN="$SUDO"    vault lease revoke -prefix "$PREFIX"  # 预期 queued successfully
```

即使前缀下没有租约，Vault 也会先检查权限。第二条成功只说明请求获准入队，不说明收回了多少份凭据。`sudo` 也不能替代 `update`，两者缺一不可。

> **警告**：不要把测试前缀换成 `auth/token/create`。它会匹配通过 token store 创建的 token，在本书的 dev 实例中连 root 和调用者自己都可能被撤销。实际值班时，先核对租约清单，再按具体业务角色授权。

### 5.6 模板化策略：按 userpass 用户名划分路径

在 5.2 里，`alice` 只能读固定路径 `app/data/demo`。现在想让每个人管理自己的 CI 密钥：`alice` 管自己的，不能读 `bob` 的。两人的规则只有用户名不同，能不能只写一份策略？

**先准备两条确实存在的数据。** 回到 5.2 创建了 `alice` 的练习环境，用管理员身份在第 4 章的 KV v2 挂载点 `app/` 下写入两个测试值。这里的 `ci/` 只是密钥路径的前缀，不是新挂载点，也不需要创建 `bob` 账号。

```bash
vault kv put -mount=app ci/alice/build owner=alice
vault kv put -mount=app ci/bob/build   owner=bob
```

**再把路径里变化的那一段交给 Vault 填。** 用管理员身份运行 `vault auth list`，复制 `userpass/` 那一行的 `Accessor`，替换下面的示例值 `auth_userpass_e0923547`，保留 `.name`。`{{ ... }}` 表示“当前身份在这个 userpass 挂载点下的用户名”。注意 KV v2 的两种写法：CLI 里是 `-mount=app ci/alice/build`，策略里对应 `app/data/ci/alice/build`。

```bash
vault policy write ci-template - <<'EOF'
path "app/data/ci/{{identity.entity.aliases.auth_userpass_e0923547.name}}/*" {
  capabilities = ["create", "read", "update", "delete"]
}
EOF
# 给 alice 加上新策略，保留 5.2 的 app-read
vault write auth/userpass/users/alice/policies policies=app-read,ci-template
```

**最后用 `alice` 实际读一次。** 重新登录拿到带新策略的 token，用它读取刚才写入的同一个字段：

```bash
ALICE_TOKEN=$(vault login -no-store -field=token -method=userpass username=alice password=alice-pw)
VAULT_TOKEN="$ALICE_TOKEN" vault kv get -mount=app -field=owner ci/alice/build  # 输出 alice
VAULT_TOKEN="$ALICE_TOKEN" vault kv get -mount=app -field=owner ci/bob/build    # 403 permission denied
```

两条密钥都存在，但模板在 `alice` 的请求中展开为 `app/data/ci/alice/*`，所以只有第一条能读。如果第一条也报 `403`，先核对 userpass 的 accessor，以及是否在授权后重新登录。`vault token capabilities` 可以辅助检查策略授予了哪些权限，但它不检查密钥是否存在。

### 5.7 默认策略与 ceiling

上一节，我们给 `alice` 配了 `app-read` 和 `ci-template`。现在用管理员身份列出这个 Vault 里的策略，看看除了自己写的，还有哪些是 Vault 自带的：

```bash
vault policy list
```

下面是本教程 2.1.1 环境中的部分输出：

```text
app-read
ci-template
default
default-ceiling
root
```

`app-read` 和 `ci-template` 是我们写进去的；`root` 是 dev 模式的管理员 token 使用的内置策略。剩下两个名字都带 `default`，要看它们的作用，得看 Vault 把它们用在了哪里。

> **输出有差异？** 用 `vault status` 看服务端的 `Version`。[2.0.0](https://github.com/hashicorp/vault/blob/v2.0.0/vault/policy_store.go#L279-L291) 不内置 `default-ceiling`，从 [2.0.1](https://github.com/hashicorp/vault/blob/v2.0.1/vault/policy_store.go#L298-L305) 起才有。少这一行不影响本章练习，不用补建。

**`default` 给普通 token 提供自助权限。** 用上一节的 token 看看 `alice` 实际拿到了哪些策略，再用管理员身份查看 `default` 的内容：

```bash
VAULT_TOKEN="$ALICE_TOKEN" vault token lookup
vault policy read default
```

看第一条命令输出的 `policies` 行：除了我们配给 `alice` 的 `app-read` 和 `ci-template`，还有 `default`。这是 Vault 在签发普通 token 时通常会自动附加的策略。第二条的输出里有 `auth/token/lookup-self` 的 `read` 权限，这正是 `alice` 能查自己 token 的原因。她能读业务密钥 `app/data/demo`，则是 `app-read` 的功劳。

**`default-ceiling` 用在 Agent 的委托授权上。** 在企业版 [Agent Registry](https://developer.hashicorp.com/vault/ai/iam/concepts/agent-registry#authorization-ceiling) 中，Agent 代表 `alice` 读密钥时，只能在 `alice` 已有的权限内行动，还要受 Agent 注册记录上一组策略的限制。这组策略划出的范围就叫 *ceiling*（权限上限）。例如，`alice` 能读 `app/data/demo`，但上限如果只放行业务路径中的 `ci/alice/`，Agent 就不能代她读 `demo`。

注册时，`default` 和 `default-ceiling` 默认并列在这组上限策略中。后者列出的是读取 Agent 自己的注册记录、读取这两份策略定义等操作。上限约束的是 **Agent 代办的请求**；本章里 `alice` 一直在用自己的 token，不涉及委托。

回到练习：`vault policy list` 看的是服务端有哪些策略，`vault token lookup` 看的是当前 token 带了哪些策略。下一节拿我们自己维护的 `app-read` 做格式化和验证，不用改动内置策略。

### 5.8 策略的工程化：格式化与验证

```bash
vault policy fmt ./app-read.hcl      # 统一缩进（只改本地文件）
vault policy write app-read ./app-read.hcl
vault policy read app-read
test "$(vault token capabilities "$ALICE_TOKEN" app/data/demo)" = read && echo '允许读 demo'
test "$(vault token capabilities "$ALICE_TOKEN" app/data/db/prod)" = deny && echo '拒绝读生产库'
```

应当看到两行确认信息。**保留 `app-read` 和 `alice`**：第 7–9 章会复用它们。删除策略会影响已经带有这个策略名的 token。

> **遇到 `failed to parse policy: At 1:1: illegal char`？** 如果文件来自其他编辑器，检查开头是否有 UTF-8 BOM（`EF BB BF`）。用编辑器另存为 UTF-8 无 BOM 后再上传；改用标准输入不会自动去掉这三个字节。

把策略文件放进 Git，并在 CI 里做两件事：

1. `vault policy fmt` + `git diff --exit-code`：禁止未格式化的策略合入；
2. 在**隔离的测试 Vault** 上上传策略，针对关键路径分别断言允许和拒绝。断言失败要让任务失败，第 16 章给出脚本示例。

## 原理：一次请求的策略判定过程

```text
请求：GET /v1/app/data/demo（token 携带策略 app-read、default）
  │
  ├─ 1. 合并 token 的所有策略（app-read + default + 身份附加策略）
  ├─ 2. 选择匹配 "app/data/demo" 的最高优先级路径模式
  │       命中：app-read 的 path "app/data/demo" → read
  ├─ 3. 没有匹配，或选中模式的能力包含 deny → 拒绝
  ├─ 4. 否则取并集，判断是否包含本次操作需要的能力（GET → read）
  └─ 5. 允许 → 交给 KV 引擎；拒绝 → 403（启用审计后可查记录）
```

策略决定请求能否进入引擎。放行以后，引擎还会检查请求本身是否有效。例如第 4 章的 CAS 版本冲突，即使有写权限也会返回 `400`。所以要分开查“允许写吗”和“为什么这次写入失败”。

## 踩坑与检查清单

- **只写 `data/` 不写 `metadata/`**，结果 `vault kv list` 403。列目录需要 `metadata/` 的 `list`。
- **路径用 CLI 别名而不是 API 真实路径**。`app/demo` 不等于 `app/data/demo`。
- **路径范围过宽。** 给 `app/*` 授予 `update`，可能连 `app/destroy/*` 都允许了。优先只授权需要的子路径；如果已有宽泛授权，可显式排除销毁路径并验证结果：
  ```hcl
  path "app/destroy/*" {
    capabilities = ["deny"]
  }
  ```
- **update 不等于只读**：`transit/encrypt/<key>` 用的是 `update` 能力，别给成 `read`。
- **按操作授予 `sudo`。** 批量撤销和列出租约清单需要，单条撤销不需要。按具体前缀授权，详见 12.6。
- **改策略内容和改用户名下的策略列表不同。** 前者会影响已带该策略的 token；后者像 5.6 那样要重新登录，才能拿到新的策略列表。收权时别忘了检查旧 token。
- **验证允许和拒绝两面。** 用 `vault token capabilities` 查授权，再用实际读写核实结果。

策略能阻止 Alice **下次读取**密码，但收不回她已经拿到的副本。下一章改用短期数据库账号，让每份凭据都能单独失效。暂时没有 MySQL 的读者可以直接去第 7 章，先看 Vault token 本身如何过期和撤销。
