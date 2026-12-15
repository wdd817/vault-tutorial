# 第 6 章 数据库动态凭据：给订单服务发短期账号

## 需求

> 订单服务和报表任务共用一个 MySQL 密码。报表任务结束后，能不能只收回它的账号，让订单服务继续运行？

第 5 章的策略能限制谁能读密码，但如果两个服务读的是同一个值，MySQL 无法区分它们。现在把读取路径从 `app/data/db/prod` 换成 `database/creds/app-readonly`。前者返回已存的密码，后者**每读一次，就让 Vault 在 MySQL 里新建一个只读账号**。

账号不必和服务一样长寿。Vault 为每个账号登记一条**租约**：`lease_id` 是编号，TTL 是剩余有效时间。服务要长期运行，就得在到期前续期，不能再续时申请新账号，并让连接池用上它。

本章分三步：6.1–6.4 配好连接并验证账号，6.5–6.6 观察账号到期对连接池的影响，6.7–6.9 再按需处理遗留账号、应用授权和管理员密码。第 12 章会换到值班人员的视角，练习清点和批量撤销。

## 动手

### 6.1 准备一个练习用的 MySQL

从 6.2 开始，Vault 就会尝试连接 MySQL。没有数据库可以先读流程，跳到第 7 章继续动手。要跟做，请在练习目录把下面的内容保存为 `docker-compose.yml`，让本机 Vault 能访问数据库：

```yaml
# docker-compose.yml
services:
  mysql:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: rootpw
      MYSQL_ROOT_HOST: "%"
      MYSQL_DATABASE: orders
    ports:
      - "127.0.0.1:3306:3306"
```

> MySQL 8.4 里 `caching_sha2_password` 已经是默认认证插件，而旧的 `--default-authentication-plugin` 选项在 8.4 已被移除（带上它 mysqld 会以 `unknown variable` 直接退出），所以这里不需要任何额外的启动参数。

```bash
docker compose up -d
docker compose exec mysql mysql -uroot -prootpw -e "SELECT VERSION();"
```

首次启动需要初始化。等第二条命令返回 MySQL 版本号，再继续。这里只为简化本地实验才使用数据库的 `root`，它和 Vault 的 root token 是两个独立身份。

### 6.2 挂载 database 引擎并配置连接

```bash
vault secrets enable database

vault write database/config/mysql-app \
  plugin_name=mysql-database-plugin \
  connection_url="{{username}}:{{password}}@tcp(127.0.0.1:3306)/" \
  allowed_roles="app-readonly,app-short,legacy-report" \
  username=root \
  password=rootpw
```

```text
Success! Data written to: database/config/mysql-app
```

先登记三个允许使用这条连接的角色：日常只读的 `app-readonly`、演示到期的 `app-short` 和遗留系统的 `legacy-report`。写入这个名单不会创建角色或数据库用户。

| 参数 | 含义 |
| --- | --- |
| `plugin_name` | 数据库类型插件：`mysql-database-plugin`、`postgresql-database-plugin`、`mssql-database-plugin`… |
| `connection_url` | 带管理员凭据的连接串，管理员账号密码用 `{{username}}` / `{{password}}` 占位（不同插件格式不同） |
| `allowed_roles` | 白名单：只有列在这里的角色才能使用这条连接（**别省略**；动态角色和静态角色都算） |
| `username` / `password` | 管理员账号，Vault 用它去建/删普通账号 |

> **实测会遇到的真实报错**：如果后端连不上，`vault write database/config/...` 会**直接失败**，因为 Vault 会立刻验证连接：
> ```text
> Code: 400. Errors:
>
> * error creating database object: error verifying - ping: dial tcp 127.0.0.1:3306: connect: connection refused
> ```
> 这是好事：配置阶段就把"连不上"暴露出来，而不是等到应用启动才发现。

### 6.3 定义角色：申请账号时动态执行的 SQL

```bash
vault write database/roles/app-readonly \
  db_name=mysql-app \
  creation_statements="CREATE USER '{{name}}'@'%' IDENTIFIED BY '{{password}}'; GRANT SELECT ON orders.* TO '{{name}}'@'%';" \
  default_ttl=1h \
  max_ttl=24h
```

```text
Success! Data written to: database/roles/app-readonly
```

`{{name}}` 和 `{{password}}` 是 Vault 在每次申请时随机生成的占位符。两个 TTL 分工不同，先分清楚，后面 6.5 全靠它们：

```text
default_ttl=1h   → 每个账号默认活 1 小时；到点 Vault 执行 DROP USER
max_ttl=24h      → 续期的硬顶：一份凭据再续也活不过 24 小时
```

验证角色配置：

```bash
vault read database/roles/app-readonly
```

```text
Key                      Value
---                      -----
creation_statements      [CREATE USER '{{name}}'@'%' IDENTIFIED BY '{{password}}'; GRANT SELECT ON orders.* TO '{{name}}'@'%';]
credential_type          password
db_name                  mysql-app
default_ttl              1h
max_ttl                  24h
renew_statements         []
revocation_statements    []
rollback_statements       []
```

### 6.4 申请一个账号，验证它能做什么

仍用终端 B 模拟调用方。一次读取会创建一个账号，所以用 `jq` 从**同一份响应**里分别取租约编号、用户名和密码。不要为取三个字段连续请求三次。

```bash
CREDS=$(vault read -format=json database/creds/app-readonly)
LEASE_ID=$(jq -r '.lease_id' <<<"$CREDS")
DB_USER=$(jq -r '.data.username' <<<"$CREDS")
DB_PASS=$(jq -r '.data.password' <<<"$CREDS")
jq '{lease_id, lease_duration, renewable, username: .data.username}' <<<"$CREDS"
```

`lease_id` 应以 `database/creds/app-readonly/` 开头，`lease_duration` 是以秒为单位的有效期（本例为 3600），`renewable` 表示能否续期。用户名是 Vault 生成的，可能因 MySQL 的长度限制被截断。

先用临时账号连上 `orders`，再看它实际拿到了哪些授权。下面的密码来自本地练习环境，不要在生产命令行里传真实密码。

```bash
docker compose exec mysql mysql -h127.0.0.1 -u"$DB_USER" -p"$DB_PASS" orders \
  -e 'SELECT CURRENT_USER(); SHOW GRANTS;'
```

`CURRENT_USER()` 应和刚才的用户名对应，授权中应有 `orders.*` 上的 `SELECT`。能登录只证明账号存在，`SHOW GRANTS` 才能帮你核对权限范围。

### 6.5 把续期、主动撤销和自然到期分开验证

**先续期，再主动撤销。** 用 6.4 保存的完整租约编号操作：

```bash
vault lease renew -increment=1h "$LEASE_ID"
vault lease lookup "$LEASE_ID"
```

观察 `lease_duration` 和 `expire_time`。`-increment=1h` 请求从现在起再有效一小时，不是在原到期时间上加一小时。用 6.4 的命令重连，原用户名和密码仍然可用。12.3 会演示超出上限时的返回值。

现在模拟报表任务提前结束：

```bash
vault lease revoke "$LEASE_ID"
vault lease lookup "$LEASE_ID"   # 清理完成后预期 invalid lease
```

重复 6.4 的连接测试，原账号应当无法再建立连接。若仍能登录，检查撤销是否完成，以及 Vault 能否连上 MySQL 执行清理。

**再观察自然到期。** 不必等一小时。给同一个数据库连接配第二个角色，权限不变，默认租期缩短到 30 秒，累计最长 2 分钟：

```bash
vault write database/roles/app-short \
  db_name=mysql-app \
  creation_statements="CREATE USER '{{name}}'@'%' IDENTIFIED BY '{{password}}'; GRANT SELECT ON orders.* TO '{{name}}'@'%';" \
  default_ttl=30s \
  max_ttl=2m

SHORT=$(vault read -format=json database/creds/app-short)
SHORT_ID=$(jq -r '.lease_id' <<<"$SHORT")
SHORT_USER=$(jq -r '.data.username' <<<"$SHORT")
vault lease lookup "$SHORT_ID"
```

这次不续期。等 30 秒过去、Vault 完成清理后，从 Vault 和 MySQL 两边核对：

```bash
vault lease lookup "$SHORT_ID"   # 预期 400: invalid lease
vault lease renew "$SHORT_ID"    # 预期 400: lease not found
docker compose exec mysql mysql -uroot -prootpw \
  -e "SELECT COUNT(*) FROM mysql.user WHERE user = '$SHORT_USER';"  # 预期 0
```

两种结束方式都会触发数据库插件清理账号。已经失效的租约不能续回来；再次申请会得到新用户名、新密码和新的 `lease_id`。但如果旧账号被删了，**已经建立的连接**会立刻断开吗？

### 6.6 应用侧：接住"到期"和"断线重连"

**先看一个会让排障方向跑偏的坑：连接还活着，凭据已经死了。**

Vault 到期执行的是 `DROP USER`，而 MySQL 的 `DROP USER` **不会掐掉已经建立的会话**。实测（同一个 mysql 会话，先查一次，睡 45 秒跨过 30 秒的租约到期，再查一次）：

```text
08:57:49 start (lease still valid)
+------------------------------------+---------------------+
| whoami                             | ts                  |
+------------------------------------+---------------------+
| v-token-app-short-rou7kW904AEuta@% | 2026-10-15 08:57:49 |
+------------------------------------+---------------------+
+-----------------------------+---------------------+
| phase                       | ts                  |
+-----------------------------+---------------------+
| still-alive-after-DROP-USER | 2026-10-15 08:58:34 |
+-----------------------------+---------------------+
```

第二张表里的那次查询，发生在租约到期（账号已被删除，`mysql.user` 里已经查不到）**之后**，但这条老连接照样能用。于是连接池里的 `SELECT 1` 探活一直成功、监控一片绿，直到某次断线重连、或者池子扩容要**新建**一条连接，才突然 `1045`——看着像"数据库抽风"，其实是租约到期那一刻就埋下的问题。

所以：**别用"连接还活着"判断凭据是否有效**，判断依据只有租约的 `expire_time` / `lease_duration`。（这是 MySQL 的行为；别的数据库对已建立会话的处理不一定相同，但"不要依赖老连接"这条建议是通用的。）

**应用要做的三件事，缺一不可。**

```text
① 续期（保住现有账号）
   在 ttl 的 1/2 ~ 2/3 处 renew —— 留出提前量，失败还有时间重取
② 重取（续不动时）
   续期触及上限或租约已经失效 → read database/creds/<role> 换新凭据
   Vault 暂时不可达 → 在剩余有效期内退避重试，接近到期仍失败要告警
③ 重建连接池（把新凭据真正用上）
   新凭据建新池 → 探活 → 切换流量 → 排干旧池
```

**重连钩子：把"认证失败"当成信号，而不是一个要重试的错误。**

```text
连不上 / 连接被断
  ├─ 网络类错误（超时、连接重置）→ 退避重试，继续用当前凭据
  └─ 认证类错误（MySQL 1045/28000、PostgreSQL 28P01）
       → 检查租约、账号和连接配置，不要盲目重试旧密码
       → 凭据已失效就重新申请；新凭据仍失败则告警并排查配置
```

多实例部署时，错开续期和建池时间，避免同时给 Vault 和数据库带来一波请求。

**谁来替你换？Vault Agent 能到哪一步。**

第 9 章的 Agent 可以替应用续期、重新申请并更新文件。**文件变了，连接池不一定变。** 第 ③ 步仍由应用完成，9.5 会演示二者怎么交接。

### 6.7 可选：用户名不能变，密码还能轮换吗？

有些遗留系统的账号是写死在别处的，不能动态创建。这时用 **static role**：Vault 接管一个**已经存在**的账号，并按固定周期轮换它的密码。

```bash
# 前提：这个账号要已经在数据库里（Vault 会去 ALTER USER 改它的密码）
docker compose exec mysql mysql -uroot -prootpw \
  -e "CREATE USER IF NOT EXISTS 'report_user'@'%' IDENTIFIED BY 'oldpw';"

vault write database/static-roles/legacy-report \
  db_name=mysql-app \
  username=report_user \
  rotation_period=24h
```

```text
Success! Data written to: database/static-roles/legacy-report
```

创建静态角色时 Vault 默认立即轮换一次密码，原密码随即失效。先查看上次轮换时间，再取当前凭据、手动轮换一次：

```bash
vault read database/static-roles/legacy-report
vault read database/static-creds/legacy-report
vault write -f database/rotate-role/legacy-report
vault read database/static-creds/legacy-report
```

比较两次读取：用户名始终是 `report_user`，密码随轮换改变。只读 `static-creds` 不会像读取 `creds` 那样新建账号。

如果创建失败，按依赖顺序查：

| 错误片段 | 先查什么 |
| --- | --- |
| `failed to find entry for connection` | 6.2 的 `mysql-app` 连接是否已写入 |
| `"legacy-report" is not an allowed role` | 连接的 `allowed_roles` 是否包含静态角色名 |
| `Operation ALTER USER failed` | MySQL 中是否已有与插件操作匹配的用户和主机记录 |

### 6.8 给应用一份最小策略

回到动态账号。前面用管理员身份配置并验证了整个流程，业务服务只需要向 `app-readonly` 申请账号。把下面的策略保存为 `app-db-creds.hcl`：

```hcl
# app-db-creds.hcl
path "database/creds/app-readonly" {
  capabilities = ["read"]
}
```

```bash
vault policy write app-db-creds ./app-db-creds.hcl
```

注意这里**只有 `read`**：应用连"看角色配置"都不需要，更不该有 `database/config/*` 或 `database/roles/*` 的任何权限。

### 6.9 其他数据库后端与管理员密码轮换

**可选：换用 PostgreSQL。** 下面只演示本地测试库的连接配置，不要覆盖上面的 MySQL 角色：

```bash
vault write database/config/pg-app \
  plugin_name=postgresql-database-plugin \
  connection_url="postgresql://{{username}}:{{password}}@127.0.0.1:5432/orders?sslmode=disable" \
  allowed_roles="pg-readonly" \
  username="postgres" \
  password="rootpw"
```

还需另建 `pg-readonly` 角色，指定 `db_name=pg-app`，并按 PostgreSQL 的语法编写建号和授权语句。不能照搬 6.3 的 MySQL SQL。

**可选：轮换 Vault 用来建号的管理员密码。** 这和 6.7 轮换业务账号是两件事。先确认下面的前提；如果只是跟读教程，跳过这一步，保留 6.2 的连接供后续练习使用。

1. 连接串使用 `{{username}}` 和 `{{password}}` 占位符。写死在连接串里的密码不会跟着轮换，连接配置还可能直接回显它。
2. 核对 MySQL 账号的主机部分。本例插件按 `'用户名'@'%'` 修改密码；只有 `root@localhost` 时可能报 `Error 1396 ... Operation ALTER USER failed`。生产应给 Vault 单独的管理账号，另备独立的恢复途径。
3. 确认这是可丢弃的测试库。轮换成功后，Vault 不会返回新密码，不能再用 6.2 的旧密码覆盖连接配置。

```bash
vault write -f database/rotate-root/mysql-app
vault read database/creds/app-readonly   # 能再次签发，才证明 Vault 仍可连库建号
```

如果旧密码在容器内仍能登录，先用 `SELECT CURRENT_USER();` 看实际命中了哪条用户记录。通过本地 socket 登录的 `root@localhost` 和 TCP 连接命中的 `root@'%'` 可能是两个账号，改一个不影响另一个。

## 回到订单服务：谁负责哪一步？

| 阶段 | Vault 和 MySQL | 应用或 Agent |
| --- | --- | --- |
| 申请 | 执行 `creation_statements` 建号、授权，登记租约 | 取用户名和密码，建立连接池 |
| 续期 | 在有效上限内更新到期时间；部分插件还会执行 `renew_statements` | 按返回的实际 TTL 安排下一次续期 |
| 换号 | 再次申请时签发独立账号 | 验证新连接，切换流量，排空旧池 |
| 到期或撤销 | 插件执行清理，本例默认用 `DROP USER`，也可配置 `revocation_statements` | 停用旧凭据，检查残留会话和清理失败告警 |

现在报表任务和订单服务即使用同一个只读角色，只要分别申请，拿到的就是两个账号。撤销报表任务的那条租约，不会改变订单服务的密码。

## 踩坑与检查清单

- **限制两层权限。** `allowed_roles` 决定哪些角色能使用这条数据库连接，Vault 策略决定谁可以向某个角色申请账号。
- **按应用能力选方案。** 能切换账号就用动态角色；必须固定用户名、但能更新密码时用静态角色。完全不能重载凭据的应用要先解决切换问题。
- **保留本章的 MySQL 和角色配置。** 9.5 会用 `app-short`，第 12 章会用 `app-readonly`。等相关实验完成，确认临时账号已回收，再在本练习目录执行 `docker compose down`。

到这里，MySQL 账号的寿命已经清楚了。发起 `vault read` 的那个 Vault token 又能用多久？下一章专门研究这张通行证。
