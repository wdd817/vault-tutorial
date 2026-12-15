# 第 2 章 安装与第一个 Vault：dev 模式

## 需求

> 我想在**五分钟内**看到一个能用的 Vault：不用配 TLS、不用操心解封、不用申请服务器，只要能立刻验证"存一个值、读出来"这条链路是通的。

本章只做一次本机读写。`vault` 既能启动服务，也能作为客户端发送请求。准备两个 Bash 终端：**终端 A 跑服务，终端 B 发命令**。后面没有特别说明的命令，都在 B 中执行。

## 动手

### 2.1 安装

先安装 **Vault v2.1.1**。后续的 Agent、审计和数据库练习都假定 Vault 直接运行在本机。

**macOS / Linux（手动下载，推荐用于指定版本）**

```bash
# Linux (amd64)；macOS 把文件名里的 linux_amd64 换成 darwin_arm64 / darwin_amd64
VER=2.1.1
curl -fsSLo vault.zip "https://releases.hashicorp.com/vault/${VER}/vault_${VER}_linux_amd64.zip"
sha256sum vault.zip                 # macOS 用 shasum -a 256 vault.zip
```

把结果和[官方校验和](https://releases.hashicorp.com/vault/2.1.1/vault_2.1.1_SHA256SUMS)中对应平台的那一行比对，一致后再安装：

```bash
sudo unzip -o vault.zip -d /usr/local/bin
```

### 2.2 确认版本

```bash
vault --version
```

```text
Vault v2.1.1 (d78bbbe2d2f3d289c1ec29d431071beb23668212), built 2026-09-15T21:21:56Z
```

### 2.3 终端 A 启动服务，终端 B 确认状态

在终端 A 执行，看到启动日志后保持进程运行：

```bash
export VAULT_DEV_ROOT_TOKEN_ID=root
vault server -dev -dev-no-store-token
```

启动后终端里会打印一段自我介绍（下面是 2.1.1 的真实输出，节选）：

```text
==> Vault server configuration:

             Api Address: http://127.0.0.1:8200
                     Cgo: disabled
         Cluster Address: https://127.0.0.1:8201
   Environment Variables: ALL_PROXY, ...
              Go Version: go1.26.8
              Listener 1: tcp (addr: "127.0.0.1:8200", cluster address: "127.0.0.1:8201", ...)
               Log Level:
                   Mlock: supported: false, enabled: false
                 Storage: inmem
                 Version: Vault v2.1.1, built 2026-09-15T21:21:56Z

==> Vault server started! Log data will stream in below:

WARNING! dev mode is enabled! In this mode, Vault runs entirely in-memory
and starts unsealed with a single unseal key. The root token is already
authenticated to the CLI, so you can immediately begin using Vault.

You may need to set the following environment variables:

    $ export VAULT_ADDR='http://127.0.0.1:8200'

The unseal key and root token are displayed below in case you want to
seal/unseal the Vault or re-authenticate.

Unseal Key: 7mQ2vXk9pLzR4tNc8sWjYb3hFd6gAe1uKq0xZi5oPwE=
Root Token: root

Development mode should NOT be used in production installations!
```

> **`Mlock` 那一行的取值取决于运行环境**：容器或受限环境里常见 `supported: false`，普通 Linux 主机通常是 `true`（`enabled` 则默认都是 `false`，因为 dev 模式不要求锁内存）。它只影响"能否锁定内存、防止被换出"，与本教程其余内容无关。

> **注意**：`Unseal Key` 每次启动 dev 模式都会**重新随机生成**，所以你屏幕上看到的
> 一定和我这里不一样——上面这串是占位示例，不是固定的。dev 模式的密钥只存在内存里，
> 进程一停就没了，不需要你抄下来保管。（真实部署里恰恰相反：`operator init` 给出的
> unseal key 必须离线分开保管，第 14 章会讲。）

切到**终端 B**。前两行分别告诉客户端“连哪台 Vault”和“用哪个身份”。换一个终端时需要重新设置，不必再启动服务：

```bash
export VAULT_ADDR=http://127.0.0.1:8200
export VAULT_TOKEN=root
vault status
```

```text
Key             Value
---             -----
Seal Type       shamir
Initialized     true
Sealed          false
Total Shares    1
Threshold       1
Version         2.1.1
Build Date      2026-09-15T21:21:56Z
Storage Type    inmem
Cluster Name    vault-cluster-47f125b3
Cluster ID      371243ca-59e8-9629-7ff7-6a18c893f444
HA Enabled      false
```

### 2.4 写入一个值，再读回来

`secret/` 是 dev 模式预先准备好的存储入口，称为**挂载点**。我们在它下面创建名为 `hello` 的记录，里面只有 `message` 一个字段。

```bash
vault kv put -mount=secret hello message="hello vault"
vault kv get -mount=secret hello
```

```text
== Secret Path ==
secret/data/hello

======= Metadata =======
Key                Value
---                -----
created_time       2026-09-23T12:16:58.5289107Z
custom_metadata    <nil>
deletion_time      n/a
destroyed          false
version            1

===== Data =====
Key        Value
---        -----
message    hello vault
```

> 上面这块把两条命令的回显合在一起展示了：`vault kv put` 打印的是 `Secret Path` + `Metadata` 两段，
> `vault kv get` 会把这两段**再打印一遍**，然后才多出最后的 `Data` 段。你自己跑的时候看到重复的头部是正常的。

先看 `Data` 里的 `message`，它应该和写入的值相同。再看 `version`：首次写入是 1，重复执行 `put` 会产生新版本。最后留意 `Secret Path` 里的 `data/`，下一章就用它排查权限。

## 原理：dev 模式省掉了什么

`-dev` 不是"生产服务器的简化版"，而是**一个完全不同用途的启动器**。它做了这些事：

| dev 模式的行为 | 生产为什么不能这样 |
| --- | --- |
| 存储使用 `inmem`（内存） | 进程退出 = 数据全丢；无法做持久化、备份、HA |
| 启动即 `Initialized=true, Sealed=false` | 生产必须 `vault operator init` 并把 unseal key 分开保管 |
| 自动生成 root token 并写入本地 token helper | 生产禁止长期使用 root token，必须建受限身份 |
| 单节点、`HA Enabled: false` | 生产至少要 3 节点 Raft 集群 |
| 不启用审计设备 | 合规环境必须有审计 |
| 默认只监听 `127.0.0.1`，无 TLS | 生产必须 TLS（监听地址 + 证书） |

本章加了 `-dev-no-store-token`，所以启动时不会把 root token 写进本地的 `~/.vault-token`。它并不禁用已有的 token helper。CLI 会优先用 `VAULT_TOKEN`，未设置时才查本地保存的 token。

dev 模式常用参数（`vault server -help` 实测可得）：

| 参数 | 作用 |
| --- | --- |
| `-dev-root-token-id=root` | 指定 root token 的值，便于自动化实验 |
| `-dev-listen-address=127.0.0.1:8200` | 改监听地址/端口 |
| `-dev-no-store-token` | 不把 token 写进本地 helper |
| `-dev-tls` | 生成临时证书并启用 TLS（用来练 TLS 相关配置） |

> **端口冲突提示（实测遇到的真实报错）**：如果你已经在跑别的 dev 实例，第二个实例会直接退出，日志里是：
> `Error initializing listener of type tcp: listen tcp 127.0.0.1:8200: bind: address already in use`
> 解决办法：`-dev-listen-address=127.0.0.1:8400`（换个端口，同时改 `VAULT_ADDR`）。

## 环境变量速查

Vault CLI 的全部行为几乎都由环境变量决定，先记住这五个：

| 变量 | 含义 |
| --- | --- |
| `VAULT_ADDR` | 服务端地址，如 `http://127.0.0.1:8200` |
| `VAULT_TOKEN` | 请求携带的令牌 |
| `VAULT_NAMESPACE` | 企业版命名空间（OSS 不用管） |
| `VAULT_CACERT` / `VAULT_SKIP_VERIFY` | TLS 相关，生产章节会用到 |
| `VAULT_FORMAT=json` | 等价于每条命令加 `-format=json`，写脚本很省事 |

## 踩坑与检查清单

- **重启 dev 实例会清空所有数据。** 这是 in-memory 存储的必然结果，不是 bug。想保留数据请直接跳到第 14 章的非 dev 配置。
- **`VAULT_ADDR` 不设置时，CLI 默认去 `https://127.0.0.1:8200`**（注意是 https）。dev 模式是 http，所以不设 `VAULT_ADDR` 会得到 TLS 报错，这是新手最常见的第一个报错。
- **别把 dev 的 `Unseal Key` 和 `Root Token` 抄进任何文档或聊天记录。** 教程里让你写 `root` 只是为了演练方便。
- **Vault CLI 的选项写在位置参数前面。** 例如 `vault kv get -mount=secret hello`。把 `-mount=secret` 放在 `hello` 后面，CLI 会提示 `Command flags must be provided before positional arguments`。
- **确认自己跑的是 2.1.x**：`vault --version`。若在 1.20 或更早，部分章节（Seal、PKI、Agent）的输出会与本教程不一致。

**只想用 Docker 试一次？** 可以用下面的命令替代终端 A 的启动命令，终端 B 仍需本机 CLI。两种启动方式选一种即可。容器中的 `127.0.0.1` 和文件路径都属于容器，做第 6、13 章之前请切回本机安装，或自行调整网络和卷挂载。

```bash
docker run --rm --cap-add=IPC_LOCK -e 'VAULT_DEV_ROOT_TOKEN_ID=root' \
  -p 127.0.0.1:8200:8200 hashicorp/vault:2.1.1 server -dev -dev-no-store-token -dev-listen-address=0.0.0.0:8200
```

保留正在运行的实例和刚写入的 `secret/hello`。下一章就用这条记录练习：如果读不到，怎样判断问题出在服务、身份还是路径？
