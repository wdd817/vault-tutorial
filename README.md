# Vault 入门教程：从一个个真实需求出发

> **[在线阅读](https://wdd817.github.io/vault-tutorial/)** · 按 `Ctrl` / `Cmd` + `K` 搜索命令或报错 · [源码仓库](https://github.com/wdd817/vault-tutorial)

北极星电商收到一张紧急工单：订单库密码出现在一个公开仓库里。眼下得立刻换密码，但谁能说清有多少个服务要改配置？又怎么知道谁在什么时候读过它？

这本教程从这张工单出发，带你用 [HashiCorp Vault](https://developer.hashicorp.com/vault) 逐步改造凭据管理。先把密码集中存好，再让应用凭自己的身份领取短期账号，最后验证账号能收回、访问有记录、Vault 出故障后数据能恢复。

## 从哪里开始

- **第一次接触 Vault**：从[第 1 章](chapters/01-why-vault.md)读起。想先看到效果，可以直接到[第 2 章](chapters/02-install-and-dev-mode.md)，在本机写入并读回第一个值。
- **想让应用自动拿配置**：做完第 2–5 章，再接第 7–9 章。没有 MySQL 也能跑通这条路线。
- **准备接入数据库**：在上面这条路线中加入[第 6 章](chapters/06-database-dynamic-secrets.md)，再用 9.5 验证自动换号、用[第 12 章](chapters/12-leases.md)演练撤销。
- **准备上线或正在排障**：先看[第 16 章的评审清单](chapters/16-production-checklist.md)；查命令、API 路径和错误信息用[第 17 章](chapters/17-appendix.md)。

## 动手前的约定

准备一台能运行 Bash 的 Linux 或 macOS 机器、一个独立的练习目录，以及 `curl`、`unzip`、`jq` 和 `openssl`。第 6 章用 Docker Compose 启动 MySQL；LDAP、OIDC、Kubernetes 等需要外部系统的配置会单独说明。

**第 2–13 章沿用同一个 dev 实例。** 一个终端运行服务，另一个执行命令。第 4 章创建 `app/`，第 5 章写入 `app-read` 策略，第 8 章创建 `ci-runner` 角色。重启 dev 会清空这些对象；换终端只需重新设置连接信息，按需重新获取临时凭证。第 14、15 章会分别启动独立的持久化实例。

> **警告**：只在隔离的本机环境使用示例密码、明文 HTTP 和 dev 的 root token。示例输出里的 `...` 表示省略；遇到 `<...>` 占位符，请替换为自己环境的值。标明预期失败的命令要单独执行，不要把整章当成一个脚本运行。

## 目录

### 基础篇：把散落的密码收回来

- [第 1 章 为什么需要 Vault：一个泄露事故的复盘](chapters/01-why-vault.md)
- [第 2 章 安装与第一个 Vault：dev 模式](chapters/02-install-and-dev-mode.md)
- [第 3 章 读不到密钥时，先查状态、身份和路径](chapters/03-hello-vault.md)
- [第 4 章 KV v2：给密钥加上版本和删除保护](chapters/04-kv-v2.md)

### 核心篇：让应用只拿到它需要的凭据

- [第 5 章 策略：把“能读什么”写成代码](chapters/05-policies.md)
- [第 6 章 数据库动态凭据：给订单服务发短期账号](chapters/06-database-dynamic-secrets.md)
- [第 7 章 Token：一切访问的通行证](chapters/07-tokens.md)
- [第 8 章 认证方法：从人到机器](chapters/08-auth-methods.md)
- [第 9 章 Vault Agent：自动登录、渲染配置与轮换凭据](chapters/09-vault-agent.md)

### 进阶篇：保护数据，追踪和收回访问权限

- [第 10 章 Transit：加密即服务](chapters/10-transit.md)
- [第 11 章 PKI：把证书签发变成一次 API 调用](chapters/11-pki.md)
- [第 12 章 租约、续期与撤销](chapters/12-leases.md)
- [第 13 章 审计设备：查清谁在何时读了什么](chapters/13-audit.md)

### 生产篇：重启、故障和升级之后，服务还能用吗？

- [第 14 章 Seal 与 Unseal：Vault 的保险柜逻辑](chapters/14-seal-unseal.md)
- [第 15 章 存储、HA 与备份恢复](chapters/15-storage-ha-backup.md)
- [第 16 章 生产清单、升级与常见坑](chapters/16-production-checklist.md)
- [第 17 章 附录：速查表与延伸学习](chapters/17-appendix.md)

## 版本与示例说明

示例以 **Vault v2.1.1 社区版、Linux + Bash** 为基线。用 `vault --version` 查看本地 CLI 版本，用 `vault status` 确认服务端版本。回显保留了判断结果所需的字段，时间、标识符和随机生成的值会不同。

- Vault 2.x 默认挂载中可能出现 `agent-registry/`；服务端从 2.0.1 起内置 `default-ceiling`。少了这些条目不影响第 5 章的普通策略练习。
- 旧版本在 PKI、解封和 Agent 等方面可能有差异。生产选型和升级请核对目标版本的[官方文档](https://developer.hashicorp.com/vault/docs)与[发行说明](https://developer.hashicorp.com/vault/docs/updates/release-notes)。

## 维护者：构建 Web 版

阅读教程不需要 Node.js。要在本地构建静态站点，使用 Node.js 18 或更高版本，无需安装依赖：

```bash
npm run check  # 构建到 dist/，校验链接、标题锚点、代码块和搜索索引
npm run serve  # 本地预览：http://127.0.0.1:8080
npm run pack   # 将构建产物打包为 vault-tutorial-web.zip
```

站点使用相对路径，可部署到 GitHub Pages、Netlify、Vercel 或其他静态托管服务。直接打开 `index.html` 可以离线阅读；全文搜索需要通过 HTTP 加载索引。推送到 `main` 后，GitHub Actions 会重新构建、校验并发布到 Pages。
