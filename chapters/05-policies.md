# 第 5 章 策略：把"能读什么"写成代码

## 需求

> 北极星电商现在有四类消费者，要求各不相同：
>
> | 谁 | 要求 |
> | --- | --- |
> | `alice`（应用开发） | 只能读 `app/data/demo`，不能读生产库密码 |
> | 订单服务 | 能读自己的配置，能列目录（便于排查），但不能写 |
> | CI 流水线 | 能在自己的前缀下建/改/删密钥，但碰不到别人的 |
> | 值班同事 | 能在紧急情况下撤销某类租约，但不能读任何业务密钥 |
>
> 而且这份权限清单要能进 Git、能被 review、能被测试。

Vault 的答案是一份 **HCL/JSON 策略文件**。本章把策略的语法、匹配规则、优先级和验证手段讲透。

## 动手

### 5.1 最小可用策略：只读一个路径

```bash
# Linux/macOS 下写出来就是 UTF-8 无 BOM，可以放心落盘再上传
cat > app-read.hcl <<'EOF'
path "app/data/demo" {
  capabilities = ["read"]
}

path "app/metadata/demo" {
  capabilities = ["read", "list"]
}
EOF
vault policy write app-read app-read.hcl
```

```text
Success! Uploaded policy: app-read
```

> **为什么是这两条路径？** 因为 KV v2 读值走 `data/`，看元数据/列目录走 `metadata/`。只用 `vault kv get -mount=app demo` 的人会只写第一条，然后发现 `vault kv list` 报 403。

用 `vault kv` 自己的提示来"反推"策略，是本章最实用的技巧——`-output-policy` 会打印**满足这次操作所需的最小策略**：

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

**把 `-output-policy` 当成"策略生成器"**：先在测试环境用高权限 token 跑一遍真实命令，收集输出，再拼成最终策略。这比手写策略然后反复试错快得多。

### 5.2 挂上身份并验证

```bash
vault auth enable userpass
vault write auth/userpass/users/alice password=alice-pw policies=app-read
```

```bash
# 用 alice 登录并拿到她的 token
ALICE_TOKEN=$(vault login -field=token -method=userpass username=alice password=alice-pw)
export VAULT_TOKEN=$ALICE_TOKEN

vault kv get -mount=app demo
```

```text
== Secret Path ==
app/data/demo
...
====== Data ======
Key         Value
---         -----
password    s3cr3t
username    demo
```

越权访问会被明确拒绝：

```bash
vault kv get -mount=app db/prod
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
> **退出码**：权限拒绝时 CLI 返回 `2`（不是 1）。脚本里判断"是不是权限问题"可以用它。

用 root 替 alice 做能力查询（排障必备）：

```bash
export VAULT_TOKEN=root
vault token capabilities $ALICE_TOKEN app/data/demo      # read
vault token capabilities $ALICE_TOKEN app/data/db/prod   # deny
vault token capabilities $ALICE_TOKEN app/metadata/demo  # list, read
```

### 5.3 路径匹配：`+` 与 `*`

策略的路径支持两种通配符，语义差别很大：

| 写法 | 含义 | `kvteam/a/config` | `kvteam/a/b/config` |
| --- | --- | --- | --- |
| `kvteam/+/config` | `+` 匹配**恰好一个**路径段 | ✅ | ❌ |
| `kvteam/*` | `*` 匹配**任意长度的剩余部分**（只能出现在末尾） | ✅ | ✅ |

实测：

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

注意第三条：`kvteam/a` 只命中 `kvteam/*` 的 `list`，不会命中 `+/config` 的 `read`。**`*` 是"前缀通配"，不是"递归目录通配"**——它同时也匹配中间层级的路径。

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

**优先级规则（实测验证）：`deny` 永远赢。**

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

这条规则非常有用：你可以先给一个宽泛的 `app/data/*` 读写，再用 `deny` 把几个敏感 key（例如 `app/data/root-credential`）单独挖掉。

对同一条 path 规则，普通 ACL 策略授予的能力取并集，除非其中有 `deny`。给已有写权限的 token 再加一份只读策略，不会让它变成只读；要收回写权限，应移除相应授权。5.7 的 ceiling policy 用于 Agent 委托，不是普通 token 的削权机制。

### 5.5 用 `sudo` 有意识地开放控制面

有些 `sys/` 端点被 Vault 保护，必须显式给 `sudo`。典型例子是"值班同事要能紧急批量撤销租约"：

```bash
cat > lease-admin.hcl <<'EOF'
path "sys/leases/revoke-prefix/*" {
  capabilities = ["sudo", "update"]
}
EOF
vault policy write lease-admin lease-admin.hcl
```

这一节的价值全在"**证明了 `sudo` 是硬门槛，而不是装饰**"。下面两步走的验证，第 1 步不产生任何副作用，第 2 步需要在**一次性的 dev Vault** 上做。

#### 第 1 步：用 capabilities 静态查证（随时可做，不会撤销任何东西）

写两份**只差 `sudo` 一个词**的策略，然后问 Vault：同一个路径，我的 token 到底有什么能力？

```bash
# 对照组：只有 update，没有 sudo
cat > lease-admin-nosudo.hcl <<'EOF'
path "sys/leases/revoke-prefix/*" {
  capabilities = ["update"]
}
EOF
vault policy write lease-admin-nosudo lease-admin-nosudo.hcl

# 两个调用者
NO_SUDO=$(vault token create -policy=lease-admin-nosudo -ttl=20m -field=token)
SUDO=$(vault token create -policy=lease-admin -ttl=20m -field=token)

# 同一个路径，能力不同
vault token capabilities $NO_SUDO sys/leases/revoke-prefix/auth/token/create
vault token capabilities $SUDO    sys/leases/revoke-prefix/auth/token/create
```

```text
update
sudo, update
```

> `sudo` 会**原样出现在 capabilities 查询结果里**——这就是"这个策略到底开没开控制面"最便宜的验收方式，CI 里也可以直接断言它（见 5.8）。

#### 第 2 步：动态对照（先备好可弃的 token，再按核按钮）

`revoke-prefix` 是幂等且不可逆的，而且它的打击面比"前缀下的租约"更大：**只要是 token store（`auth/token/create`）创建的 token，包括 root、包括带 `sudo` 的调用者自己，都会一起被撤掉。** 唯一能活下来的是**通过其它认证方式登录**得到的身份（userpass、AppRole 等，见第 8 章）。所以演练前必须先备好这样一个身份；dev 模式默认只有 root 这一种身份，这条命令在 dev 里跑完就等于"环境当场失效、只能重启 Vault"。下面只把三个可弃 token 当作靶子。

```bash
# 1. 祭品：三个只用于本次实验的 token，记录完整 token 方便事后逐条验证
V1=$(vault token create -policy=default -ttl=20m -field=token)
V2=$(vault token create -policy=default -ttl=20m -field=token)
V3=$(vault token create -policy=default -ttl=20m -field=token)
sleep 2   # 给 expiration manager 一点登记租约的时间，否则下面可能列不到

echo "撤销前："   # 注意：列出的是租约 ID，不是 token 的 accessor；格式是混的——root 那条是裸 40 位 hex，vault token create 出来的是 h + 64 位 hex
vault list sys/leases/lookup/auth/token/create

# 2. 对照 A：没有 sudo → 403
VAULT_TOKEN=$NO_SUDO vault lease revoke -prefix auth/token/create
echo "exit=$?   ← 权限拒绝时 CLI 返回 2，脚本里可以用它区分'没权限'和'出错'"

# 3. 对照 B：带 sudo → 成功（命令和上面一字不差）
VAULT_TOKEN=$SUDO vault lease revoke -prefix auth/token/create
echo "exit=$?"

# 4. 收尾断言：撤销真的落地了吗（用祭品自己的 token 去查，被撤了必然查不到）
for t in $V1 $V2 $V3; do
  VAULT_TOKEN=$t vault token lookup >/dev/null 2>&1 \
    && echo "FAIL  ${t:0:16}… 还活着" \
    || echo "ok    ${t:0:16}… 已失效"
done
```

实测对照 A：

```text
Error revoking leases with prefix auth/token/create: Error making API request.
URL: PUT http://127.0.0.1:8200/v1/sys/leases/revoke-prefix/auth/token/create
Code: 403. Errors:
* 1 error occurred:
	* permission denied
```

实测对照 B（同一条命令，只换了 token）：

```text
All revocation operations queued successfully!
```

两句提醒，都是实测踩出来的：

- **返回"queued successfully"不等于"已经撤完"。** 它的语义是"排进撤销队列了"，真正的撤销由 expiration manager 执行。所以收尾要用 `vault token lookup`（不带参数即查自己，或 `vault lease lookup`）逐条确认，别只看那句 Success。
- **`revoke-prefix` 的成败与"前缀下有几条租约"无关。** 前缀为空时同样返回成功——权限检查在撤销逻辑**之前**，这正是我们能用它做安全对照实验的原因。不过这个结论只在**调用者本身仍然有效**时成立：调用者一旦已经被撤销（对照 B 之后紧接着再执行一次同一条命令），拿到的是 `Code: 403`、`* 2 errors occurred: * permission denied * invalid token`。

> ⚠️ **真实演练中的教训（触发条件很重要）**：`vault lease revoke -prefix auth/token/create` 会撤销**该前缀下的所有租约**，包括**正在发起这次调用的那个 token**。
>
> 我实测过两种情形，差别不在"是不是 root"，而在**token 是从哪来的**：
>
> - **token store 创建的**（`vault token create`，含 root、含带 `sudo` 的调用者、含 `-orphan` 的子 token）：**全部一起被撤销**。原因就在那个列表里——**root 自己的租约同样登记在 `auth/token/create/<40 位 hex>` 下**：在一个全新 dev 实例上（当时只有 root 一个 token），`vault list sys/leases/lookup/auth/token/create` 就只列出这一条，用 `vault write sys/leases/lookup lease_id=auth/token/create/<hash>` 能看到它的 `issue_time` 与 root 的 `creation_time` 是同一时刻、`expire_time` 为 `null`。所以**无论谁来按这个按钮，root 都会一起失效**。注意列表里列的是**租约 ID**（`auth/token/create/<hash>` 形式），不是 token 的 `accessor`——root 的 accessor 不会出现在这个列表里，别拿它当"root 安全"的依据。撤销之后所有请求都变成 `403 + invalid token`，环境当场失效；
> - **其它认证方式登录得到的**（例如 userpass / AppRole 登录）：**不受影响**。这类 token 的租约在 `auth/userpass/login/<user>` 之类的路径下，不在被撤前缀里，而且撤销后还能继续重建策略、再发新 token。
>
> 所以这条命令在生产上要当"核按钮"：只给极少数值班人/自动化，执行前确认精确前缀、**确保手里另有一个非 token store 身份**，并配合审计（第 13 章）。另外别走岔路——`vault lease revoke <单条 lease>` 用的是**另一个路径** `sys/leases/revoke/*`，它**不需要 `sudo`**，但同样需要 `update`；两者别混在一份策略里不加区分（第 12 章 12.6 有完整对照）。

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
vault policy delete app-read
```

> **实测踩坑：从外部拷过来的策略文件可能带 BOM。** Linux/macOS 下自己写出的策略文件默认就是 UTF-8 无 BOM（`cat > app-read.hcl <<'EOF' ... EOF` 写出来的一定干净），直接 `vault policy write` 就行；但如果文件是别人用会写 BOM 的编辑器保存后拷过来的，开头可能混进 `EF BB BF`，Vault 解析时会报：
> ```text
> failed to parse policy: At 1:1: illegal char
> ```
> 排查与修复：
> 1. 看开头三个字节：`head -c 3 app-read.hcl | xxd` 打出 `efbb bf` 就是带 BOM；
> 2. **真正有效的修复**：去掉 BOM —— `sed -i '1s/^\xEF\xBB\xBF//' app-read.hcl`；
> 3. ⚠️ **注意 `vault policy write app-read - < app-read.hcl` 这个"从标准输入喂"的写法并不能修 BOM**：它把同一份带 BOM 的字节原样递给 Vault，失败文案与原错误一字不差（`Code: 400. Errors: * failed to parse policy: At 1:1: illegal char`，exit=2）。它省的是"落盘"这一步，不是"去 BOM"这一步——去 BOM 还得靠上面第 2 步。

把策略文件放进 Git，并在 CI 里做两件事：

1. `vault policy fmt` + `git diff --exit-code`：禁止未格式化的策略合入；
2. 在**隔离的测试 Vault**上 `vault policy write` + 针对关键路径跑一组 `vault token capabilities` 断言（下节给脚本）。

## 原理：一次请求的策略判定过程

```text
请求：GET /v1/app/data/demo（token 携带策略 app-read、default）
  │
  ├─ 1. 合并 token 的所有策略（app-read + default + 身份附加策略）
  ├─ 2. 找出所有能匹配 "app/data/demo" 的 path 规则
  │       命中：app-read 的 path "app/data/demo" → read
  ├─ 3. 若任意一条命中规则包含 deny → 直接拒绝（deny 优先）
  ├─ 4. 否则取并集，判断是否包含本次操作需要的能力（GET → read）
  └─ 5. 允许 → 交给 KV 引擎；拒绝 → 403 并写审计
```

"能力检查"永远发生在**引擎之前**，所以策略是 Vault 里唯一的授权真相来源。这也是为什么路由错、路径错会表现为"策略不生效"——它其实一直在生效，只是匹配的路径和你以为的不一样。

## 踩坑与检查清单

- **只写 `data/` 不写 `metadata/`**，结果 `vault kv list` 403。列目录需要 `metadata/` 的 `list`。
- **路径用 CLI 别名而不是 API 真实路径**。`app/demo` 不等于 `app/data/demo`。
- **`+` 与 `*` 混用导致过宽授权**。例如 `path "app/*"` 会让你意外拿到 `app/metadata/*`、`app/delete/*`、`app/destroy/*` 的权限，包括**彻底销毁**——生产上要把 `destroy` 单独排除：
  ```hcl
  path "app/destroy/*" {
    capabilities = ["deny"]
  }
  ```
- **update 不等于只读**：`transit/encrypt/<key>` 用的是 `update` 能力，别给成 `read`。
- **`sudo` 是最危险的能力**，只给自动化或极少数值班账号，并确保审计开启。**只有 `sys/leases/revoke-prefix/*`（按前缀批量撤销）需要 `sudo`**；单条撤销的 `sys/leases/revoke/*` **不需要**，给 `update` 即可（实测：同一条命令，带 `sudo` 与不带 `sudo` 的结果完全一样）。别给 `sys/leases/*` 一把梭全开，那等于把核按钮塞给了每个值班同事。
- **策略变更不会自动重建 token**：token 的权限在请求时按**当前策略**实时计算，所以改了策略立即生效（不需要重新登录），反过来说——**下线权限时别忘了同时撤销旧 token**（第 7 章）。
- **验证方式固定为 `vault token capabilities`**：新写一份策略，至少对"该允许的路径"和"该拒绝的路径"各断言一次。

下一章我们把"应用怎么自己拿到密钥"这件事推到极致：让数据库密码根本不存在。
