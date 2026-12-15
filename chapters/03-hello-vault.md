# 第 3 章 读不到密钥时，先查状态、身份和路径

## 需求

> 昨天能读到 `hello vault`，今天换了一个终端却读不到了。是服务停了、用错了 token，还是路径写错了？

沿用第 2 章的终端 B 和 `secret/hello`。先在一切正常时记住下面三条命令的结果，再亲手删掉一个版本，观察“有权限却读不到值”是什么样子。

## 动手

### 3.1 查状态：连得上，解封了吗？

```bash
export VAULT_ADDR=http://127.0.0.1:8200
vault status
```

看四行就够：

```text
Initialized     true     ← 是否已初始化（false 说明还没 operator init）
Sealed          false    ← 是否已解封（true 时任何数据操作都会被拒绝）
Version         2.1.1    ← 服务端版本
Storage Type    inmem    ← 存储类型（inmem = dev 模式，重启即丢）
```

如果你看到的不是这张表，而是：

```text
Error checking seal status: Get "http://127.0.0.1:8200/v1/sys/seal-status": dial tcp 127.0.0.1:8200: connect: connection refused
```

——服务端没起来，或 `VAULT_ADDR` 写错了，去启动 Vault 的那个窗口看日志。

退出码也有含义：`vault status` 在 **未解封时返回 2**，在 **连不上时返回 1**。脚本里可以直接用：

```bash
vault status >/dev/null 2>&1
case $? in
  0) echo 'unsealed and ready' ;;
  2) echo 'sealed' ;;
  *) echo 'unreachable' ;;
esac
```

### 3.2 查身份：命令实际用了哪个 token？

`status` 成功不代表身份正确。下面查的是 CLI 目前携带的 token。沿用第 2 章的 `VAULT_TOKEN=root`，只看这几行：

```bash
vault token lookup
```

```text
creation_ttl        0s
display_name        token
path                auth/token/create
policies            [root]
ttl                 0s
type                service
```

先看 `policies` 和 `path`：当前拿到的是管理员权限，token 来自 `auth/token/create`。`creation_ttl` 是签发时的有效期，`ttl` 是剩余时间。这里的 `0s` 是 dev 初始 root token 不过期的特例。第 7 章再比较不同 `type` 的续期和撤销方式。

### 3.3 查权限：这个路径允许我做什么？

把上章输出的 `Secret Path` 原样交给 `capabilities`：

```bash
vault token capabilities secret/data/hello
# root（本章用的是 dev 模式的 root token；换成受限 token 才会输出 read）
```

这里的 `root` 表示不受普通 ACL 策略限制。换成受限身份，会看到 `read` 等具体能力，或是 `deny`。**它检查权限，不检查数据是否存在。** 第 5 章会用同一个路径比较两个身份。

### 3.4 查数据：有权限，为什么还是读不到？

先加一个 `env` 字段，再用两种方式读同一条记录：

```bash
vault kv put -mount=secret hello message="hello vault" env=dev
vault kv get -mount=secret hello
vault read secret/data/hello
```

两条读取命令都能看到 `message` 和 `env`。`vault kv get` 接受挂载点 `secret` 和记录名 `hello`，会替你拼出 `secret/data/hello`；通用命令 `vault read` 要写完整的 API 路径。现在软删除最新版本，再查一次：

```bash
vault kv delete -mount=secret hello
vault token capabilities secret/data/hello   # 仍然是 root
vault read secret/data/hello
```

```text
Key         Value
---         -----
data        <nil>
metadata    map[created_time:... custom_metadata:<nil> deletion_time:... destroyed:false version:2]
```

权限没变，但 `data` 变成了 `<nil>`，`deletion_time` 有值，`destroyed` 仍是 `false`。这就是**软删除**。如果从第 2 章开始每条命令只执行一次，这里是第 2 版。下一章再练习恢复。

### 3.5 看看 Vault 里到底挂了哪些"柜子"

```bash
vault secrets list
vault auth list
```

```text
Path               Type              Accessor                   Description
----               ----              --------                   -----------
agent-registry/    agent_registry    agent-registry_c7e72d4b    agent registry
cubbyhole/         cubbyhole         cubbyhole_b06ffeee         per-token private secret storage
identity/          identity          identity_0d6ba9d2          identity store
secret/            kv                kv_ef799836                key/value secret storage
sys/               system            system_926c7e3c             system endpoints used for control, policy and debugging

Path        Type       Accessor                 Description                Version
----        ----       --------                 -----------                -------
token/      token      auth_token_f152e1ef      token based credentials    n/a
```

第一张表列出密钥引擎和系统路径，第二张表列出认证方法。下面是本章 dev 实例的初始挂载：

| 路径 | 类型 | 作用 | 在本教程中 |
| --- | --- | --- | --- |
| `secret/` | kv（v2） | 默认的 KV 存储，"柜子" | 第 4 章 |
| `cubbyhole/` | cubbyhole | **只属于当前 token** 的私有空间，token 失效即消失 | 3.6 节 |
| `identity/` | identity | 实体（entity）与组，把人/机器的多种登录方式合并成一个身份 | 第 8 章 |
| `sys/` | system | 系统管理端点：策略、挂载、租约、审计 | 全书 |
| `agent-registry/` | agent_registry | Vault 2.x 新增的 Agent 注册表（主要在企业版能力中使用） | 忽略即可 |
| `token/`（auth） | token | 所有认证方式最终都会签发 token | 第 7 章 |

### 3.6 cubbyhole：一个有意思的特例

```bash
vault write cubbyhole/only-mine value="just for my token"
vault read cubbyhole/only-mine
```

```text
Key      Value
---      -----
value    just for my token
```

cubbyhole **以 token 为单位隔离**。临时创建一个只带默认策略的 token，在它自己的空间写入一条记录，再用管理员身份读同一路径：

```bash
TEMP_TOKEN=$(vault token create -policy=default -ttl=5m -field=token)
VAULT_TOKEN="$TEMP_TOKEN" vault write cubbyhole/private value=temporary
VAULT_TOKEN="$TEMP_TOKEN" vault read -field=value cubbyhole/private  # temporary
vault read cubbyhole/private
```

```text
No value found at cubbyhole/private
```

`VAULT_TOKEN="..." 命令` 只为这一条命令切换身份，不会改变后续命令的身份。最后一条用的是 root，却看不到临时 token 的记录。后面比较两个身份的权限时，也会用这种写法。

### 3.7 顺带认识：`vault path-help`

忘了某个路径的参数？不用翻文档：

```bash
vault path-help secret/data
```

```text
Request:        data
Matching Route: ^.*$

<no synopsis>


## DESCRIPTION

This backend provides a versioned key-value store. The kv backend reads and
writes arbitrary secrets to the storage backend. The secrets are
encrypted/decrypted by Vault: they are never stored unencrypted in the backend
and the backend never has an opportunity to see the unencrypted value. ...

## PATHS

The following paths are supported by this backend. To view help for
any of the paths below, use the help command with any route matching
the path pattern. Note that depending on the policy of your auth token,
you may or may not be able to access certain paths.

    ^config$
        Configures settings for the KV store

    ^data/.*$
        Write, Read, and Delete data in the KV store.

    ^delete/.*$
        Marks one or more versions as deleted in the KV store.

    ^destroy/.*$
        Permanently removes one or more versions in the KV store

    ^metadata/.*$
        Configures settings for the KV store

    ^undelete/.*$
        Undeletes one or more versions from the KV store.

    ^subkeys/.*$
        Read the subkeys within the data from the KV store without their associated values
```

先看 `PATHS` 里的 `data/` 和 `metadata/`：前者读写值，后者管理版本、列出目录。`vault kv` 的不同子命令会选用不同路径，第 4 章会逐一对照。

`vault path-help` 读的是**服务端**的插件描述，所以它永远和你的 Vault 版本一致，比记忆更可靠。

## 原理：为什么一切都以"路径"为中心

Vault 的 API 是一个巨大的 **路径树**，所有能力都可以归纳成一句话：

> **对某个路径发起某个操作（read/write/list/delete），Vault 先检查策略，再交给挂载在该路径上的插件。**

```text
                     ┌── secret/     → kv 插件
路径树的根 ── 挂载点 ─┼── transit/    → transit 插件
                     ├── database/   → database 插件
                     ├── auth/       → 认证方法（登录端点）
                     └── sys/        → Vault 自身的控制面
```

由此推出三条实用结论：

1. **策略写的是路径，不是"资源名"。** 所以策略的粒度完全取决于你怎么划分路径（第 5 章会用"每个团队一个前缀"的方式演示）。
2. **同一个插件可以挂载多次。** 第 4 章会在 `secret/` 之外再挂载一个 `app/`，两个 KV 各有自己的数据和权限。
3. **排障永远从路径开始。** 报 403 时，先问"CLI 实际请求的是哪个 API 路径"——`vault kv` 会帮你加 `data/`，这是最常见的错配来源。

## 踩坑与检查清单

- **403 先核对报错里的 URL。** `vault kv get -mount=secret hello` 和 `vault kv get secret/hello` 都会读取 `secret/data/hello`。只有手动把 `data/` 再写进记录名，才会多出一层。
- **`No value found at ...` 通常意味着"路径不存在或已删除"**，而不是权限问题。权限问题会明确报 `403 permission denied`。
- **排查顺序：`vault status` → `vault token lookup` → `vault token capabilities <path>`。** 三项正常，再检查版本和删除标记。
- **`VAULT_TOKEN` 与本地 token helper 会打架。** 设了 `VAULT_TOKEN` 时它以环境变量为准；`vault login` 会提示你不要重复登录，这是正常的。

下一章给北极星电商单独挂载一个 `app/`，用它演练两种常见事故：写错了值、删错了版本。
