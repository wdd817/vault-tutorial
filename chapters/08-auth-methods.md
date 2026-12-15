# 第 8 章 认证方法：从人到机器

## 需求

> 现在 Vault 里存着密钥、也有策略，但"谁能登录"这件事还停在手工阶段：
>
> - 开发同学用公司账号登录，离职后不能再登录，已签发的 token 也要能收回；
> - CI 流水线不能借用个人密码，要能自动拿到初始有效期为 20 分钟的 token；
> - K8s 里的 Pod 要能凭"我就是这个 ServiceAccount"拿到凭据，**不放任何长期密钥**；
> - 云上/第三方的 workload 要能用它已经持有的 JWT 换成 Vault token。

每种认证方法都回答同一个问题：**拿什么证明身份，换到带哪些策略的 token？** 本地先做 8.1 的 userpass 和 8.2 的 AppRole。LDAP、OIDC、Kubernetes 和 JWT 是按现有平台选择的替代方案，不是必须依次执行的步骤。

## 动手

### 8.1 人：userpass（练手用）与 LDAP/OIDC（生产用）

**userpass** 的流程是“用户名 + 密码 → token”。第 5 章已经启用了 `userpass/` 并创建了 Alice。先确认账号还在，不要重复启用或覆盖她的策略：

```bash
vault list auth/userpass/users
```

```text
Keys
----
alice
```

如果没有这个挂载或账号，先补做 5.1–5.2。现在用 Alice 登录，查看她自己的身份：

```bash
ALICE_TOKEN=$(vault login -no-store -field=token -method=userpass username=alice password=alice-pw)
VAULT_TOKEN="$ALICE_TOKEN" vault token lookup
```

```text
display_name        userpass-alice
path                auth/userpass/login/alice
policies            [app-read default]
ttl                 767h59m59s
```

`path` 说明这次是通过 userpass 登录的。上面节选的是只做完 5.2 时的结果；如果做了 5.6，`policies` 里还会有 `ci-template`。

> **登录成功，下一条命令却报 token 无效？** 检查 `-field=token` 有没有放在 `username=...` 前面。放在后面时，CLI 可能只给警告，登录仍成功，但变量接到的是整张表而不是 token。

#### 可选：接入公司的 LDAP 或 OIDC

userpass 需要在 Vault 里另管一套账号。公司已有目录或统一登录平台时，可以选下面一种方式，复用现有身份。**先把地址和占位符替换为自己的配置**，不要把示例租户当作可信身份源。

```bash
# LDAP（Active Directory / OpenLDAP）
vault auth enable ldap
vault write auth/ldap/config \
  url="ldaps://ldap.example.internal" \
  userdn="ou=people,dc=example,dc=internal" \
  userattr="uid" \
  groupdn="ou=groups,dc=example,dc=internal" \
  groupattr="cn" \
  binddn="cn=vault,ou=service,dc=example,dc=internal" \
  bindpass="<bind 密码>" \
  userfilter="(&(uid={{.Username}})(memberOf=cn=vault-users,ou=groups,dc=example,dc=internal))"

# 把 LDAP 组映射成 Vault 策略
vault write auth/ldap/groups/vault-app-devs policies=app-read

# OIDC（Okta / Azure AD / Google / Keycloak）
vault auth enable oidc
vault write auth/oidc/config \
  oidc_discovery_url="https://example.okta.com" \
  oidc_client_id="<client id>" \
  oidc_client_secret="<client secret>" \
  default_role="developer"
vault write auth/oidc/role/developer \
  allowed_redirect_uris="http://localhost:8250/oidc/callback" \
  user_claim="email" \
  groups_claim="groups" \
  policies=app-read \
  token_ttl=8h
```

> **注意**：`vault write auth/ldap/config` **不校验连通性**——上面那个占位地址 `ldaps://ldap.example.internal` 照样会返回 `Success!`，真正的错误要等到 `vault login -method=ldap` 时才暴露。同理，`auth/oidc/config` 里的 `https://example.okta.com` 只是占位地址，必须换成你自己的 IdP（见 8.4 的说明）。

执行 `vault login -method=oidc` 后，浏览器跳转到身份提供方（IdP），认证成功后通过回调换取 Vault token。**禁止再次登录和撤销已有 token 是两件事**：离职时在 IdP 停用账号，还要按第 7 章的办法处理已签发的 token，不能假定它们立即失效。

### 8.2 机器（一）：AppRole —— 让 CI 用一次性凭证登录

上一节，Alice 用自己的账号登录。现在 CI 任务也要读 `app/demo`。我们给执行任务的 **Runner** 建一个独立的角色，让它通过 AppRole 认证，用两个值换取 Vault token：

- `role_id` 标识角色，类似用户名，可以预先写进 Runner 的配置。
- `secret_id` 是登录用的秘密。本例为每次任务单独签发一个，10 分钟内有效，只能登录一次。

#### 先在本地跑通一次登录

用管理员身份创建 `ci-runner` 角色。沿用第 4 章的 `app/` 挂载和第 5 章的 `app-read` 策略，Runner 就能读 `demo`，但读不了 `db/prod`：

```bash
vault auth enable approle

vault write auth/approle/role/ci-runner \
  token_policies=app-read \
  token_ttl=20m \
  token_max_ttl=1h \
  secret_id_ttl=10m \
  secret_id_num_uses=1

RID=$(vault read -field=role_id auth/approle/role/ci-runner/role-id)
```

在同一个终端里模拟两步操作：管理员签发 `secret_id`，Runner 用它和 `role_id` 登录。

```bash
SID=$(vault write -f -field=secret_id auth/approle/role/ci-runner/secret-id)
APP_TOKEN=$(vault write -field=token auth/approle/login role_id="$RID" secret_id="$SID")
```

`secret_id_num_uses=1` 限制的是**登录次数**。再用同一个 `SID` 登录会得到 `400: invalid role or secret ID`。而登录换来的 `APP_TOKEN` 可以多次使用，初始有效期为 20 分钟，续期后最长 1 小时：

```bash
VAULT_TOKEN="$APP_TOKEN" vault token lookup              # policies: [app-read default]
VAULT_TOKEN="$APP_TOKEN" vault kv get -mount=app demo    # 成功
VAULT_TOKEN="$APP_TOKEN" vault kv get -mount=app db/prod # 403 permission denied
```

#### 换到流水线：调度器怎么把 `secret_id` 交给 Runner？

在本地，签发和登录共用一个 `SID` 变量。到了流水线上，调度器负责申请凭证，Runner 在另一台机器上登录。怎样让 Runner 直接从 Vault 领取 `secret_id`，让调度器不必经手明文？

调度器在签发时加上 `-wrap-ttl=120s`。Vault 会暂存 `secret_id`，把一次性的领取凭证 `wrapping_token` 返回给调度器。这就是 **response wrapping**（响应包装）：

```bash
vault write -wrap-ttl=120s -f auth/approle/role/ci-runner/secret-id
```

```text
wrapping_token:                  hvs.CAESIIfTlQW...
wrapping_accessor:               L31t9RfWjIKkh1tbtghfzx6W
wrapping_token_ttl:              2m
wrapped_accessor:                5f44f7f5-16cf-d71d-b691-de5fb2c51d54
```

同一次签发的结果，分两处用：

- **交给 Runner**：通过安全通道把 `wrapping_token` 注入任务变量 `WRAP_TOKEN`，供 Runner 领取 `secret_id`。
- **留给调度器**：按任务编号保存 `wrapped_accessor`，以便任务取消时撤销 `secret_id`。

#### 任务启动：Runner 领取凭证并登录

Runner 要在 2 分钟内拆封。和本地练习相比，只有 `SID` 的来源变了，登录命令完全一样。在本地模拟时，先执行 `read -rs WRAP_TOKEN`，粘贴刚拿到的 `wrapping_token` 并回车，再运行：

```bash
SID=$(VAULT_TOKEN="$WRAP_TOKEN" vault unwrap -field=secret_id)
APP_TOKEN=$(vault write -field=token auth/approle/login role_id="$RID" secret_id="$SID")
VAULT_TOKEN="$APP_TOKEN" vault kv get -mount=app demo
```

`unwrap` 消耗的是 `wrapping_token`，登录才消耗 `secret_id`。后者的 10 分钟有效期从**签发时**算起，拆封不会重新计时。

#### 任务在登录前取消：调度器按 accessor 撤销凭证

调度器不必知道 `secret_id` 的值。它保存的 `wrapped_accessor` 就是内层的 `secret_id_accessor`，而名字相近的 `wrapping_accessor` 指向外层的包装 token。

要试这个分支，**重新执行一次带 `-wrap-ttl` 的签发命令，跳过登录**，用新返回的 `wrapped_accessor` 执行：

```bash
vault write auth/approle/role/ci-runner/secret-id-accessor/destroy \
  secret_id_accessor='<本次签发返回的 wrapped_accessor>'
```

撤销后，即使 Runner 已经拆封，也不能再用这个 `secret_id` 登录。如果 Runner **已经登录成功**，就要按第 7 章的方法撤销它拿到的 Vault token。

AppRole 需要我们给每个任务投递登录凭证。如果 Runner 本来就跑在 Kubernetes 里，能不能直接用 Pod 已有的身份登录？

### 8.3 机器（二）：Kubernetes —— 复用 Pod 身份

如果 Pod 挂载了 **ServiceAccount JWT**，可以用它换 Vault token，省去单独投递 `secret_id`。下面假设 Vault 能访问集群 API，已准备好 CA 证书和有 TokenReview 权限的 reviewer，Pod 使用 `prod` 命名空间的 `webapp` 账号。

```bash
vault auth enable kubernetes

vault write auth/kubernetes/config \
  kubernetes_host="https://kubernetes.default.svc:443" \
  token_reviewer_jwt="<reviewer JWT>" \
  kubernetes_ca_cert=@ca.crt
```

```bash
vault write auth/kubernetes/role/webapp \
  bound_service_account_names=webapp \
  bound_service_account_namespaces=prod \
  audience=vault \
  token_policies=app-read \
  token_ttl=20m
```

```text
Success! Data written to: auth/kubernetes/role/webapp
```

```bash
vault read auth/kubernetes/role/webapp
```

```text
Key                                         Value
---                                         -----
alias_metadata                              map[]
alias_name_source                           serviceaccount_uid
audience                                    vault
bound_service_account_names                 [webapp]
bound_service_account_namespace_selector    n/a
bound_service_account_namespaces            [prod]
token_bound_cidrs                           []
token_explicit_max_ttl                      0s
token_max_ttl                               0s
token_no_default_policy                     false
token_num_uses                              0
token_period                                0s
token_policies                              [app-read]
token_ttl                                   20m
token_type                                  default
```

核对角色里的账号名、命名空间和 `audience`。本例要求 `audience=vault`，请把面向 `vault` 的投射令牌挂到下面的路径。默认挂载的 API Server 令牌不一定符合这个条件：

```bash
# 在 Pod 内
vault write -field=token auth/kubernetes/login \
  role=webapp jwt="$(cat /var/run/secrets/vault/token)"
```

**实测踩坑**：配置 `auth/kubernetes/config` 时如果**不显式提供 CA**，Vault 会去读**它自己所在主机**的 `/var/run/secrets/kubernetes.io/serviceaccount/ca.crt`，在 K8s 之外运行必然报错：

```text
Error writing data to auth/kubernetes/config: Error making API request.
URL: PUT http://127.0.0.1:8200/v1/auth/kubernetes/config
Code: 400. Errors:
* open /var/run/secrets/kubernetes.io/serviceaccount/ca.crt: no such file or directory
```

如果 Vault 在集群外，显式配置它能访问的 API 地址、CA 和 reviewer 凭证，并安排凭证轮换。Vault 在集群内时，也可以使用它自己的 ServiceAccount。无论选哪种方式，都要确认 reviewer 有执行 TokenReview 的权限。

### 8.4 机器（三）：JWT/OIDC —— 信任你已经信任的签发者

如果 CI 平台能给每个任务签发短期 JWT，也可以让 Vault 直接验证它。下例的签发者、受众和主体都需要换成自己平台上的实际值。除了检查“发给 Vault”，还要限制“发给哪个任务”：

```bash
vault auth enable jwt

vault write auth/jwt/config \
  oidc_discovery_url="https://example.okta.com" \
  bound_issuer="https://example.okta.com"

vault write auth/jwt/role/ci \
  role_type=jwt \
  user_claim=sub \
  bound_audiences="vault" \
  bound_subject="orders-ci" \
  token_policies=app-read \
  token_ttl=15m
vault read auth/jwt/role/ci
```

```text
bound_audiences            [vault]
role_type                  jwt
token_policies             [app-read]
token_ttl                  15m
user_claim                 sub
```

上面是节选。再核对 `bound_subject` 是否为预期任务。平台注入 JWT 后，任务可用 `vault write -field=token auth/jwt/login role=ci jwt="$JWT"` 换取 Vault token。

> **注意**：上面的 `https://example.okta.com` **不是随便编的域名**——它是 Okta 一个**真实可解析的演示租户**，Vault 会真的拉取到 discovery 文档并写入成功。照抄会把你的 Vault 指向第三方租户，务必换成你自己 IdP 的地址。

两个"必须要有的约束"（实测）：

- **角色必须有至少一个绑定条件**（`bound_audiences` / `bound_claims` / `bound_subject` 之一），否则写入直接被拒：
  ```text
  Code: 400. Errors:
  * must have at least one bound constraint when creating/updating a role
  ```
  这是防呆设计：没有约束的 JWT 角色等于"谁都能换到 token"。
- **JWT 的签名必须能被验证**。用假 token 登录会看到：
  ```text
  Code: 400. Errors:
  * error validating token: error verifying token signature: oidc: malformed jwt: ...
  ```

GitHub Actions 的典型组合是 `oidc_discovery_url="https://token.actions.githubusercontent.com"` + `bound_issuer` + `bound_claims`（限定 `repository`、`ref`、`environment`）。**这样 CI 里完全没有任何长期密钥。**

### 8.5 把多种登录方式合并成同一个"人"

同一个人可能既用 LDAP 登录、又用 OIDC 登录。Vault 的 **identity（实体）** 机制可以把多个 alias 归并到同一个 entity，从而统一挂策略、统一审计：

```bash
# 概念性流程（需要先存在来自不同 auth 的 alias）
vault list identity/entity/id
vault write identity/entity/name/alice \
  policies=app-read
# 把 userpass 的别名挂到该实体上
vault write identity/entity-alias/id/"<alias_id>" \
  name=alice canonical_id="<entity_id>" mount_accessor="<userpass_accessor>"
```

归并后有两个直接好处：

1. 策略可以挂在 entity 上，换登录方式不换权限；
2. 审计日志里能按"人"聚合，而不是按"登录方式"。

## 原理：认证 = 身份 → 策略集合 → token

```text
                ┌── userpass / ldap / oidc   （人）
auth/<方法> ────┼── approle                  （自动化：role_id + secret_id）
                ├── kubernetes               （Pod：ServiceAccount JWT）
                └── jwt / cert / cloud       （已有 JWT / 证书 / 云身份）
                        │
                        ▼
              校验通过 → 生成 Token
              附带：方法上配置的策略 + 实体(entity)策略 + default
```

三种机器认证的取舍（选型表）：

| 认证方法 | 身份来源 | 长期密钥 | 适用场景 |
| --- | --- | --- | --- |
| **AppRole** | role_id + secret_id | 需投递秘密，本例短期且一次性 | CI、脚本、无法拿到平台身份的系统 |
| **Kubernetes** | ServiceAccount JWT | ❌ 无（K8s 自动注入并轮换） | 所有跑在 K8s 里的应用 |
| **JWT/OIDC** | IdP / 平台签发的 JWT | ❌ 无 | GitHub/GitLab CI、云上 workload、有 IdP 的组织 |

> **选型口诀**：能不用长期密钥就不用。跑在 K8s 上 → Kubernetes 认证；跑在 CI/云上且平台能签 OIDC → JWT/OIDC；都不满足 → AppRole + 一次性 secret_id。

## 踩坑与检查清单

- **AppRole 的 `role_id` 不是秘密，`secret_id` 才是。** 把 secret_id 提交进 Git 等于把钥匙贴在门上。用 `secret_id_ttl` + `secret_id_num_uses=1` + response wrapping 三重限制。
- **别用 `ttl`/`max_ttl` 配置角色**：AppRole（以及 K8s/JWT）现在的参数名是 `token_ttl` / `token_max_ttl`。AppRole 上写 `ttl`/`max_ttl` **不会报错但会被静默忽略**（角色里 `token_ttl`/`token_max_ttl` 仍是 `0s`），必须用 `token_ttl`/`token_max_ttl`。
- **K8s 认证的绑定条件要三个维度都写**：`bound_service_account_names` + `bound_service_account_namespaces` + `audience`。只写名字很容易被别的命名空间蹭到。
- **JWT 角色必须有绑定约束**，否则 Vault 直接拒绝写入（上文的 400 报错）。
- **LDAP 的 `userfilter` 决定了"谁算 Vault 用户"**，别忘了把 group 映射到策略，否则登录进来是个没有任何权限的空 token。
- **OIDC 的 `allowed_redirect_uris` 必须与实际回调地址完全一致**，多一个斜杠都可能失败。
- **记得开启审计**（第 13 章）：认证方法的每一次成功/失败登录都是安全事件，必须有记录。
- **人的登录要考虑多因素认证（MFA）。** 接入统一身份平台时，确认 IdP 的 MFA 策略覆盖了登录 Vault 的应用。

保留 8.2 创建的 `ci-runner` 角色，**不用保存已经消费的 `secret_id`**。下一章给 Agent 签发一份新的，让它替只会读本地文件的应用完成登录和取值。
