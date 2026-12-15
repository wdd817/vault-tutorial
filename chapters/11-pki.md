# 第 11 章 PKI：把证书签发变成一次 API 调用

## 需求

> 内网服务之间要上 TLS，但现状是：
>
> - 证书靠人手动申请，**有效期一年，到期前没人记得换**，出过两次线上事故；
> - 私钥在邮件里传过；
> - 想上 mTLS（双向认证）时，发现根本没有统一的 CA 可以信任。
>
> 目标：服务启动时能为自己的域名申请一张 24 小时有效的证书，在到期前换上新证书。私钥泄露时，还要能吊销那一张。

Vault 的 PKI 引擎可以充当证书颁发机构（CA）。先在 dev 实例里用一套临时根 CA 跑通签发和吊销，再看生产环境为什么让中间 CA 代签。准备好 `jq` 和 `openssl`，本章的证书只用于本机实验。

## 动手

### 11.1 生成根 CA

```bash
vault secrets enable pki
vault secrets tune -max-lease-ttl=87600h pki      # 10 年
vault write pki/root/generate/internal \
  common_name="example.internal Root CA" \
  ttl=87600h
```

```text
Key              Value
---              -----
certificate      -----BEGIN CERTIFICATE-----
MIIDNzCCAh+gAwIBAgIUUMYa8XE6SZfCBRmQMI0xVZkQCfIwDQYJKoZIhvcNAQEL
...
-----END CERTIFICATE-----
expiration       2105525234
issuer_id        8e340a0b-fcdb-df78-f5da-6412d1045770
issuer_name      n/a
issuing_ca       -----BEGIN CERTIFICATE-----
MIIDNzCCAh+gAwIBAgIUUMYa8XE6SZfCBRmQMI0xVZkQCfIwDQYJKoZIhvcNAQEL
...
-----END CERTIFICATE-----
key_id           74a25763-29f3-ccc3-b4a2-3f8a19371d3a
key_name         n/a
serial_number    50:c6:1a:f1:71:3a:49:97:c2:05:19:90:30:8d:31:55:99:10:09:f2
```

先看 `certificate` 和 `issuer_id`：前者是根证书，后者标识签发者。`internal` 表示根私钥留在 Vault，响应中没有 `private_key`。10 年是这张根证书的目标寿命，不是服务证书的有效期。创建 CA 前要先调好挂载点的 TTL 上限，并检查实际到期时间。

**在签发服务证书之前**，配置获取签发者证书和吊销列表（CRL）的地址。第一次生成根 CA 时若看到没有配置 AIA 的警告，指的就是这些地址：

```bash
vault write pki/config/urls \
  issuing_certificates="http://127.0.0.1:8200/v1/pki/ca" \
  crl_distribution_points="http://127.0.0.1:8200/v1/pki/crl"
```

这些地址会写进之后签发的证书，不会改动已经签好的证书。`127.0.0.1` 只适合本机；生产必须改成验证方能访问的地址。

### 11.2 定义签发角色

角色决定"能签什么证书"：

```bash
vault write pki/roles/web-server \
  allowed_domains="example.internal" \
  allow_subdomains=true \
  max_ttl=720h \
  key_type=rsa \
  key_bits=2048
```

```text
Key                                   Value
---                                   -----
allow_any_name                        false
allow_bare_domains                    false
allow_glob_domains                    false
allow_ip_sans                         true
...
use_csr_common_name                   true
use_csr_sans                          true
use_pss                               false
```

角色定义的是签发范围。上面是部分回显，也可以用 `vault read pki/roles/web-server` 核对以下字段：

| 字段 | 含义 |
| --- | --- |
| `allowed_domains` | 允许签发的域名白名单（**最重要的安全边界**） |
| `allow_subdomains` | 是否允许 `*.example.internal` 这类子域 |
| `allow_bare_domains` | 是否允许签发裸域 `example.internal` |
| `allow_ip_sans` | 是否允许把 IP 放进 SAN |
| `max_ttl` | 单张证书的 TTL 上限 |
| `key_type` / `key_bits` | 密钥算法（rsa/ecdsa/ed25519） |
| `require_cn` | 是否强制 CN |
| `enforce_hostnames` | 是否校验 CN 必须是合法主机名 |

### 11.3 签发一张证书，核对域名、签发者和有效期

只发一次，把返回的证书、私钥和序列号留在同一份结果里。`issue` 每调用一次都会产生一张新证书，不能分三次调用来取三个字段。

```bash
umask 077
CERT_JSON=$(vault write -format=json pki/issue/web-server common_name="web.example.internal" ttl=24h)
SERIAL=$(jq -r '.data.serial_number' <<<"$CERT_JSON")
jq -r '.data.certificate' <<<"$CERT_JSON" > web.crt
jq -r '.data.private_key' <<<"$CERT_JSON" > web.key
jq -r '.data.issuing_ca' <<<"$CERT_JSON" > ca.crt
unset CERT_JSON
openssl x509 -in web.crt -noout -subject -issuer -dates -serial
openssl verify -CAfile ca.crt web.crt
```

确认主体是 `web.example.internal`，签发者是 11.1 的根 CA，`notAfter` 约在 24 小时后，最后一条输出 `web.crt: OK`。`web.key` 是服务私钥，只交给对应服务。`SERIAL` 留给下一节。

**为什么要看实际有效期？** 根证书、角色和单次请求里都出现了 TTL。本例请求 24 小时，角色上限是 720 小时。如果改成 800 小时，示例环境会给出 `TTL ... is longer than permitted maxTTL ...` 警告并封顶；如果签发结果会晚于 CA 到期时间，在本例的默认签发者配置下会报 `400 ... beyond the expiration of the CA certificate`。所以不要只凭命令成功就认定拿到了申请的时长。

### 11.4 吊销与 CRL

假设刚才的 `web.key` 泄露了。用签发时保存的序列号吊销对应证书：

```bash
vault write pki/revoke serial_number="$SERIAL"
```

```text
Key                        Value
---                        -----
revocation_time            1790165828
revocation_time_rfc3339    2026-09-23T12:17:08.3159029Z
state                      revoked
```

下载 CRL（供下游服务校验吊销状态）：

```bash
vault read -format=json pki/cert/crl > crl.json
jq -r '.data.certificate' crl.json > crl.pem
```

> 注意是 **`pki/cert/crl`**（PEM 格式的 CRL）。`vault read pki/crl/pem` 这种写法在 CLI 里会被当成数字比较而报错（`invalid character '-' in numeric literal`）。

现在给刚才的验证命令加上 CRL 检查：

```bash
openssl verify -CAfile ca.crt -CRLfile crl.pem -crl_check web.crt
```

预期看到 `certificate revoked`。证书文件本身没变，变化的是验证方使用的吊销列表。客户端还要获取最新列表并实际检查它，不能指望 `pki/revoke` 主动切断已经建立的 TLS 连接。

### 11.5 域名越权会被拦下

```bash
vault write pki/issue/web-server common_name="evil.example.com" ttl=24h
```

```text
Error writing data to pki/issue/web-server: Error making API request.

URL: PUT http://127.0.0.1:8200/v1/pki/issue/web-server
Code: 400. Errors:

* common name evil.example.com not allowed by this role
```

同一位调用者能为 `web.example.internal` 签发，却不能为 `evil.example.com` 签发。第 5 章的策略限制**谁能调用签发路径**，这里的角色限制**调用者可以申请哪些名字**。要限制某个服务只能申请自己的域名，还得进一步收窄角色，不能让所有服务共享整个内部域名范围。

### 11.6 生产架构：根 CA 离线 + 中间 CA

前面为了简化练习，用根 CA 直接签发服务证书。生产中通常让根 CA 离线，只用它签发中间 CA。下面是部署示意，需要离线签名环境；只做本地实验可以直接去 11.7。

```text
① 离线机器上生成根 CA（或用企业 PKI / HSM）
② 在 Vault 里另开一个挂载点，生成 CSR：
     vault secrets enable -path=pki_int pki
     vault secrets tune -max-lease-ttl=43800h pki_int
     vault write -field=csr pki_int/intermediate/generate/internal common_name="example.internal Intermediate CA" > int.csr
③ 用根 CA 签这个 CSR（离线操作），得到 intermediate CA 证书
④ 把证书导入 Vault：
     vault write pki_int/intermediate/set-signed certificate=@int.pem
⑤ 之后所有签发都由中间 CA 完成；根 CA 私钥永远不联网
```

新挂载点不会继承 `pki/` 的角色。导入中间证书和所需的证书链后，在 `pki_int/` 重新创建角色，再检查真正签出来的证书：

```bash
vault write pki_int/roles/web-server allowed_domains=example.internal allow_subdomains=true max_ttl=720h
vault read pki_int/issuer/default
vault write -format=json pki_int/issue/web-server common_name="svc.example.internal" ttl=24h \
  | jq -r '.data.certificate' | openssl x509 -noout -issuer
# issuer=CN = example.internal Intermediate CA
```

如果结果和预期不一致，先区分两种情况：

- **签发者仍是根 CA。** 根和中间 CA 共用挂载点时，导入新 issuer 不一定改变默认值。用 `vault list pki/issuers` 和 `vault read pki/issuer/default` 核对 ID；`issuer_name` 可能为空，用 `vault read -field=certificate pki/issuer/<id> | openssl x509 -noout -subject` 确认主体。不要仅凭导入成功就判断已切换。
- **报 `notBefore before signer's notBefore`。** 叶子证书的 `notBefore` 默认向前回填 30 秒。如果外部 CA 刚刚签发中间证书，回填后可能早于中间证书的生效时间。核对双方时间，等中间证书生效满回填时长再试。起算点是中间证书的 `notBefore`，不是导入时间。

根 CA 离线的好处是：即使中间 CA 需要吊销和更换，也不必让所有客户端重新安装信任根。

### 11.7 给应用签发权限，不给它管理 CA 的权限

回到本机的 `pki/` 示例。如果选了 11.6 的中间 CA，下面的策略和模板都要改用 `pki_int/issue/web-server`。

```bash
vault policy write pki-issuer - <<'EOF'
path "pki/issue/web-server" {
  capabilities = ["update"]
}
EOF
```

业务身份不需要 `pki/root/*`、`pki/roles/*` 或 `pki/intermediate/*`。能调用 `issue` 不代表能改角色，也不代表能导出 CA 私钥。

### 11.8 可选：让 Agent 在到期前重新签发

证书不能像数据库租约那样把到期时间往后推。要延长服务可用时间，必须**签发新证书，部署匹配的私钥，再让服务加载它们**。

沿用第 9 章的 AppRole 配置方法，为证书单独建一个角色。`ci-runner` 的 `app-read` 没有签发权限，直接拿来用会报 `403`。

```bash
vault write auth/approle/role/nginx-agent token_policies=pki-issuer \
  token_ttl=20m token_max_ttl=1h secret_id_ttl=10m secret_id_num_uses=1
```

把 9.2 的配置复制为 `agent/cert.hcl`，替换原来的 `template` 块。这里只做本机渲染演示，把同一次签发返回的证书、CA 和私钥放在权限为 `0600` 的同一个 PEM 文件中：

```hcl
template {
  destination = "./agent/server.pem"
  perms       = "0600"
  contents = <<EOT
{{- with pkiCert "pki/issue/web-server" "common_name=svc.example.internal" "ttl=24h" -}}
{{ .Cert }}
{{ .CA }}
{{ .Key }}
{{- end -}}
EOT
}
```

确认旧 Agent 已停止，在终端 B 用 9.1 的 `issue_login nginx-agent` 准备凭证。在终端 C 执行 `vault agent -config=./agent/cert.hcl`，渲染完成后回到 B 核对证书，不要打印整个文件：

```bash
openssl x509 -in agent/server.pem -noout -subject -dates
```

**首次渲染成功不等于自动换证已就绪。** 这个练习角色的 token 最长只有 1 小时，远短于证书的 24 小时。常驻时先解决 9.7 的重新登录问题，再按服务要求部署证书链和私钥，配置重载并检查服务端实际返回的新证书序列号。

## 原理：PKI 把"证书生命周期"变成了状态机

```text
                  ┌─ root/generate ──▶ 根 CA（离线）
                  ├─ intermediate/generate + set-signed ──▶ 中间 CA
                  ├─ roles/<name> ───▶ 签发规则（域名/TTL/算法）
                  ├─ issue/<role> ───▶ 签发（返回 cert + key + chain）
                  ├─ sign/<role> ────▶ 用已有 CSR 签发（更安全：私钥不经过 Vault）
                  ├─ revoke ─────────▶ 吊销（按 serial 或证书内容）
                  └─ cert/crl ───────▶ 分发吊销列表
```

两个工程上的重要选择：

| 方式 | 私钥在哪生成 | 适用 |
| --- | --- | --- |
| `pki/issue/<role>` | Vault 生成，返回给调用方 | 简单、常见；返回报文里含私钥 |
| `pki/sign/<role>` | **调用方本地生成**，只把 CSR 给 Vault | 私钥永不经过网络，安全性更高 |

对安全要求高的场景优先用 `sign`（Vault 只签发，不接触私钥）。

## 踩坑与检查清单

- **分开看 CA 和服务证书的寿命。** 生成 CA 前调好挂载上限；签发叶子证书时核对角色上限、签发者的有效期和最终的 `notAfter`。
- **限定域名并做越界测试。** 还要检查 `allow_any_name`、IP SAN 和通配符权限是否符合业务范围。

- **`allow_bare_domains` / `allow_subdomains` 的默认值**要确认清楚：只写 `allowed_domains` 时，裸域默认是**不允许**的。
- **CRL 路径是 `pki/cert/crl`**，不是 `pki/crl/pem`。
- **签发时保存序列号**，并确认客户端会更新和检查 CRL。开启 `no_store` 前，要先评估按序列号吊销和事后追溯的限制。

- **TTL 要短。** PKI + Agent 的组合就是为了实现"24 小时证书"，别又签成一年。
- **生产环境把根 CA 留在线下**，Vault 只做中间 CA。

证书有到期时间，数据库账号也有。它们都能用 `vault lease renew` 续期吗？下一章先看哪些响应真的带有租约编号。
