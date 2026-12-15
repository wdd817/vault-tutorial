# 第 9 章 Vault Agent：自动登录、渲染配置与轮换凭据

## 需求

> 订单服务只会读本地配置文件。第 8 章已经让 Runner 自己登录了，能不能把登录、取值和续期也交给一个独立进程，不让每个应用都接一遍 Vault SDK？

可以。把 **Vault Agent** 放在应用旁边，让它登录 Vault，按模板写出应用认识的文件。先记住两条边界：**Agent 负责更新文件，应用负责读入新配置**；能续期的 Vault token 也有可能需要重新登录。

先做 9.1–9.4，看一次密码变更如何到达本地文件。9.5 需要第 6 章的 MySQL；9.6–9.8 是三种不同的接入选择，不必全部执行。

## 动手

### 9.1 准备两个字段和一份新的登录凭证

继续使用第 2 章的 dev 实例。在终端 B 进入独立的练习目录，确认第 5 章的 `app-read` 和第 8 章的 `ci-runner` 都还在。不要把下面生成的明文文件放进 Git。

```bash
vault policy read app-read
vault read auth/approle/role/ci-runner
umask 077
mkdir -p agent
```

第 4 章回滚后的 `demo` 只有密码，模板却需要用户名和密码。先读当前版本，再按 CAS 要求写入完整记录：

```bash
VERSION=$(vault kv metadata get -mount=app -format=json demo | jq -r '.data.current_version')
vault kv put -mount=app -cas="$VERSION" demo username=demo password=s3cr3t
```

把签发步骤写成一个 Bash 函数，稍后在**同一个终端 B** 里调用。`role_id` 可以重复读取，`secret_id` 必须每次重新签发。它只有 10 分钟有效期，所以先写好配置再调用函数。

```bash
issue_login() {
  vault read -field=role_id "auth/approle/role/$1/role-id" > agent/role-id &&
  vault write -f -field=secret_id "auth/approle/role/$1/secret-id" > agent/secret-id
}
```

这里用管理员模拟第 8 章的调度器。真实部署由可信的投递方签发凭证，不要把管理员 token 交给 Agent。

### 9.2 让 Agent 知道如何登录、读取和写文件

把下面的配置保存为 `agent/config.hcl`。所有相对路径都从 **Agent 进程的工作目录** 算起，不是从配置文件所在的目录算起。

```hcl
pid_file = "./agent/pid"

vault {
  address = "http://127.0.0.1:8200"
}

auto_auth {
  method "approle" {
    mount_path = "auth/approle"
    config = {
      role_id_file_path                   = "./agent/role-id"
      secret_id_file_path                 = "./agent/secret-id"
      remove_secret_id_file_after_reading = true
    }
  }

  sink "file" {
    config = {
      path = "./agent/token"
      mode = 0600
    }
  }
}

template_config {
  static_secret_render_interval = "5s"
}

template {
  destination          = "./agent/rendered.env"
  perms                = "0600"
  error_on_missing_key = true
  contents = <<EOT
{{- with secret "app/data/demo" -}}
APP_USERNAME={{ .Data.data.username }}
APP_PASSWORD={{ .Data.data.password }}
{{- end -}}
EOT
}
```

顺着数据流读这份配置：

1. `auto_auth` 读取两个文件，向 `auth/approle/login` 换取 token。读完即删除 `secret-id` 文件，和服务端限制登录次数是两道独立的约束。
2. `sink` 把 **Vault token** 写到 `agent/token`。本章保留它是为了检查和撤销。只读配置文件的应用不需要访问它。
3. `template` 用 token 请求 `app/data/demo`，从 KV v2 的 `.Data.data` 中取值，把**业务配置**写到 `agent/rendered.env`。字段缺失时让渲染报错，防止把缺少用户名的配置交给应用。
4. `template_config` 把静态值的检查间隔缩短到 5 秒，方便观察。生产环境按可接受的延迟和请求量设置。

### 9.3 启动 Agent，验证第一次渲染

在终端 B 签发凭证：

```bash
issue_login ci-runner
```

新开**终端 C**，进入同一个练习目录，保持在 `agent/` 的上一级。不要在 C 中导入管理员 token。启动 Agent，保持它在前台运行：

```bash
unset VAULT_TOKEN VAULT_ADDR
vault agent -log-level=info -config=./agent/config.hcl
```

日志中的两行分别代表登录成功、模板写入成功：

```text
[INFO]  agent.template.server: template server received new token
[INFO]  agent: (runner) rendered "(dynamic)" => "./agent/rendered.env"
```

回到终端 B 检查。这里用的是假密码；生产检查只看文件权限、更新时间和应用状态，不打印秘密。

```bash
cat agent/rendered.env
```

```text
APP_USERNAME=demo
APP_PASSWORD=s3cr3t
```

### 9.4 修改一次密码，观察哪个环节发生了变化

保持终端 C 运行，在终端 B 更新 `demo`。每次写之前都要重新读版本，不能复用 9.1 的旧版本号。

```bash
VERSION=$(vault kv metadata get -mount=app -format=json demo | jq -r '.data.current_version')
vault kv put -mount=app -cas="$VERSION" demo username=demo password=rotated-by-ops
```

等终端 C 再次出现 `rendered`，回到 B 执行 `cat agent/rendered.env`：

```text
APP_USERNAME=demo
APP_PASSWORD=rotated-by-ops
```

KV v2 读响应没有可续的租约，Agent 只能定期重新读取，默认约 5 分钟。这里提前配成了 5 秒，所以不用重启 Agent。**文件变了，不代表已经运行的进程会重读它**。如果应用只在启动时读一次，就要设计重载或滚动重启流程。不要把未经转义的配置当作 shell 脚本 `source`。

做完实验，先在 C 按 `Ctrl+C` 停止 Agent，再在 B 中收回它的 token。后面切换示例时也按这个顺序收尾：

```bash
VAULT_TOKEN="$(cat agent/token)" vault token revoke -self
```

### 9.5 可选：让 Agent 续租和更换数据库账号

第 6 章的 `app-short` 默认租期 30 秒，最长 2 分钟，适合观察换号。先确认 MySQL 仍在运行，且 `vault read database/roles/app-short` 能返回角色配置。**不要直接用 `ci-runner`**：它只有 `app-read`，没有取数据库凭据的权限。

在终端 B 给数据库练习单独建策略和 AppRole，不改变 CI 的权限：

```bash
vault policy write db-short-read - <<'EOF'
path "database/creds/app-short" {
  capabilities = ["read"]
}
EOF
vault write auth/approle/role/db-agent token_policies=db-short-read \
  token_ttl=20m token_max_ttl=1h secret_id_ttl=10m secret_id_num_uses=1
```

复制 `agent/config.hcl` 为 `agent/db.hcl`，**替换**最后的 `template` 块，不要追加。数据库凭据的字段直接在 `.Data` 下，比 KV v2 少一层 `data`。

```hcl
template {
  destination          = "./agent/db.env"
  perms                = "0600"
  error_on_missing_key = true
  contents = <<EOT
{{- with secret "database/creds/app-short" -}}
DB_USER={{ .Data.username }}
DB_PASS={{ .Data.password }}
{{- end -}}
EOT
}
```

1. 在 B 执行 `issue_login db-agent`，给新角色签发一次性凭证。
2. 在 C 执行 `vault agent -log-level=info -config=./agent/db.hcl`。
3. 首次渲染后，在 B 执行 `grep '^DB_USER=' agent/db.env` 记下用户名。观察几分钟，在后续渲染后再次比较用户名。

续租成功时用户名不变，不一定重写文件。到达租期上限后，Agent 会尝试重新申请，文件里出现**新用户名**才是换号的证据。要让新账号生效，可以在模板里配置 `command` 调用应用的重载脚本，按 6.6 的顺序建新池、探活、切换、排空旧池。

完成后按 9.4 停止 Agent 并撤销 token。不要用刷新文件的频率推断 token 的剩余寿命：本例数据库账号在几分钟内就会更换，Agent 的登录 token 则能续到 1 小时。

### 9.6 CI 任务：只渲染一次

如果任务只在启动时需要配置，可以在终端 B 重新签发凭证，让 Agent 完成登录和渲染后退出：

```bash
issue_login ci-runner
vault agent -config=agent/config.hcl -exit-after-auth
```

`-exit-after-auth` 结束的是进程，不会自动撤销签发的 token。任务结束时按 9.4 收回 token，清理含明文的工作目录。退出后也不再有人续期或更新文件。

### 9.7 常驻服务：重启后凭什么再次登录？

一次性 `secret_id` 只能支持一次登录。即使保留原文件，Agent 重启或 token 到达 1 小时上限时，也不能再用旧值登录。常驻服务应优先复用 Kubernetes 等平台身份；继续用 AppRole 时，必须有投递方在需要重新登录时提供新凭证。

下面是 Linux 的 systemd 托管示例，不属于本机实验。把配置中的地址换成生产 HTTPS 地址，文件路径改为绝对路径，确保运行用户能读凭证、能写目标目录，再安排进程启动。

```ini
# /etc/systemd/system/vault-agent.service
[Unit]
Description=Vault Agent
After=network-online.target

[Service]
User=app
Environment=VAULT_ADDR=https://vault.example.internal:8200
ExecStart=/usr/bin/vault agent -config=/etc/vault-agent/config.hcl
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### 9.8 应用已经会调 Vault API：改用 Vault Proxy

如果应用原本就发 HTTP 请求，只想把登录交给本地进程，可以用 `vault proxy`，不必先把秘密写成配置文件。下面是一条独立的本机实验路线。

> **警告**：启用 `use_auto_auth_token` 后，本地能访问监听端口的其他进程也可能借用代理的权限。只在隔离的练习环境试用，不把端口暴露到外网。

把下面内容保存为 `agent/proxy.hcl`，路径约定和 9.2 相同：

```hcl
vault {
  address = "http://127.0.0.1:8200"
}

auto_auth {
  method "approle" {
    mount_path = "auth/approle"
    config = {
      role_id_file_path   = "./agent/role-id"
      secret_id_file_path = "./agent/secret-id"
    }
  }
  sink "file" {
    config = {
      path = "./agent/token"
      mode = 0600
    }
  }
}

listener "tcp" {
  address     = "127.0.0.1:8100"
  tls_disable = true
}

api_proxy {
  use_auto_auth_token = true
}
```

在 B 执行 `issue_login ci-runner`，再到 C 执行 `vault proxy -config=./agent/proxy.hcl`。等代理登录成功，在 B 请求本机的 **8100** 端口，不传 `X-Vault-Token`：

```bash
curl -fsS http://127.0.0.1:8100/v1/app/data/demo | jq -r '.data.data.username'
# demo
```

`use_auto_auth_token` 要放在顶层 `api_proxy` 块里。这里验证的是代理代为认证，并没有配置缓存。验证完毕后，在 C 停止代理，按 9.4 收回 token。

## 排障：沿着数据流检查

| 现象 | 先检查什么 |
| --- | --- |
| `no known role ID` / `error creating file sink` | 当前工作目录是否正确，目录是否存在，进程能否读写 |
| `no known secret ID` / `invalid role or secret ID` | 是否为这次启动签发了匹配角色的新凭证，是否已消费或超时 |
| 登录成功，读取返回 `403` | 角色带的是哪份策略？模板用的是 `app/data/demo` 还是 `database/creds/app-short`？ |
| 已有 token，文件未生成 | 对照响应结构检查字段名，确认 `username` 和 `password` 都存在 |
| 文件已变，应用仍在用旧密码 | 确认服务是否重载、连接池是否切换；不要反复重启 Agent |

到这里，订单服务已经能取到登录数据库的凭据。但数据库里保存的卡号仍可能是明文。下一章换一个问题：能不能让应用加密卡号，却拿不到加密密钥？
