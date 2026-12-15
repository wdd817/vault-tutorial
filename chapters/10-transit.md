# 第 10 章 Transit：加密即服务

## 需求

> 订单服务已经能安全登录数据库。现在支付团队提出两个要求：卡号必须以密文保存；用户再次提交同一张卡时，还要能查到已有记录。采集端不应该有权解密历史数据。

把这两个需求分开：**密文用于还原原值，HMAC 用于等值查询**。两者都由 Transit 引擎计算，应用负责保存结果。继续在终端 B 操作，保留中间变量 `PT` 和 `CT`，后面用它们验证轮换和权限。

## 动手

### 10.1 挂载引擎并创建密钥

```bash
vault secrets enable transit
vault write -f transit/keys/payments
vault read transit/keys/payments
```

```text
Key                       Value
---                       -----
allow_plaintext_backup    false
auto_rotate_period        0s
deletion_allowed          false
derived                   false
exportable                false
imported_key              false
keys                      map[1:1790165225]
latest_version            1
min_available_version     0
min_decryption_version    1
min_encryption_version    0
name                      payments
supports_decryption       true
supports_derivation       true
supports_encryption       true
supports_signing          false
type                      aes256-gcm96
```

`payments` 是**密钥名**，不是待加密的数据。先看三个字段：`type` 是算法，`latest_version` 是当前版本，`exportable: false` 表示当前配置不允许通过导出接口取走密钥。日常调用者只需要使用这把密钥，不需要管理它。

### 10.2 加密与解密

先把测试卡号编码为 Base64，作为 `plaintext` 参数传入。Base64 只是编码，加密发生在调用 `transit/encrypt` 时：

```bash
PT=$(printf '%s' '4111-1111-1111-1111' | base64)

CT=$(vault write -field=ciphertext transit/encrypt/payments plaintext="$PT")
echo "$CT"
```

```text
vault:v1:ZSlqoSqB2cf3BhBBOjHSc1f+PfFbxGhhk6WXH70B7cW5gcE/0ICTDOJXYLAq7dk=
```

保留完整密文。前缀 `vault:v1:` 标明版本号，不包含密钥名；解密时仍要选对 `payments` 这条路径。

解密：

```bash
vault write -field=plaintext transit/decrypt/payments ciphertext="$CT"
```

```text
NDExMS0xMTExLTExMTEtMTExMQ==
```

直接解码自己收到的结果，验证能还原原文：

```bash
vault write -field=plaintext transit/decrypt/payments ciphertext="$CT" | base64 -d
# 4111-1111-1111-1111
```

### 10.3 不解密，怎样查找同一张卡？

用同一个 `PT` 再加密一次，你通常会得到不同的密文（10.6 也有对照），所以不能直接按密文查重。改用带密钥的消息认证码 HMAC：

```bash
vault write -field=hmac transit/hmac/payments algorithm=sha2-256 input="$PT"
```

```text
vault:v1:BKQV4qLwQ+OVbo4wbzWI1pOj+6TRtGkrbmgwK6n1cq4=
```

重复执行这条命令：同一密钥版本、算法和输入会得到相同的 HMAC。写入时把密文和 HMAC 分两列存；查询时对输入做相同的格式规范化，再计算 HMAC，按检索列精确匹配。比如卡号是否带连字符要始终一致。这个索引会暴露哪些记录相等，也不能用来做后四位或范围查询。

### 10.4 密钥轮换：不用重新加密历史数据

```bash
vault write -f transit/keys/payments/rotate
vault read -field=latest_version transit/keys/payments
# 2
```

轮换后：

- **新数据用 v2 加密**（密文前缀变成 `vault:v2:`）；
- **旧数据仍然是 `vault:v1:...`，依旧可以解密**（因为 Vault 保留了历史密钥版本）；
- HMAC 的前缀也跟着变成 `vault:v2:`：
  ```text
  vault:v2:chuRornuLwinvoKRhNMMAhjVBH+JhmC7JAwrkIjXPj8=
  ```
- 想统一升级到新版本，用 `rewrap`——它**解密再加密，但明文从不离开 Vault**：

```bash
vault write -field=ciphertext transit/rewrap/payments ciphertext="$CT"
# vault:v2:...
```

可以再用 10.2 的解密命令读取旧的 `$CT`，验证旧密文仍可读。**轮换密钥、迁移密文和迁移索引是三件事。** 保存 `rewrap` 返回的新密文才算完成该行迁移；它不会更新 HMAC。若用 HMAC 查重，迁移期间要兼顾新旧索引版本，或为索引使用独立的密钥和轮换计划。

### 10.5 信封加密：datakey

对**大对象**（文件、日志、备份），不要直接走 Transit API（每次都要网络往返）。用 `datakey` 拿一把数据密钥，本地加密，只把"被 Vault 加密过的数据密钥"存起来：

```bash
vault write -f transit/datakey/plaintext/payments
```

```text
Key            Value
---            -----
ciphertext     vault:v2:5/x1UoT9pOsUKGmVqvRAI0HcJggLX+c0V1nQWu4pHYW6hiw6Qzb7iIfJOxJ90Mo5Cm1xfyZ1/nvHO9jk
key_version    2
plaintext      ZBQFFnhHk9UFdZK78AvlabfAZ7H2ez2s6sBWzul22z0=
```

这里的 `key_version 2` / `vault:v2:` 是因为上一节刚 `rotate` 过；**如果你没跑 10.4 的 `rotate`，这里会是 `key_version 1` / `vault:v1:`**，属正常现象（`plaintext` 解码后固定是 32 字节）。

用法：

```text
① 应用拿到 plaintext（数据密钥）和 ciphertext（被 Vault 包起来的同一把密钥）
② 用 plaintext 在本地加密大文件（AES-GCM）
③ 丢掉 plaintext，只把 Vault 的 ciphertext 与文件存一起
④ 解密时：把 ciphertext 交给 Vault → 拿回 plaintext → 本地解密文件
```

这里离开 Vault 的是每个对象单独的数据密钥，不是 `payments` 主密钥。不要把明文数据密钥写入日志或文件。

### 10.6 批量操作

一次请求加密多条，减少往返：

```bash
cat > payload.json <<EOF
{"batch_input":[{"plaintext":"$PT"},{"plaintext":"$PT"}]}
EOF
vault write transit/encrypt/payments @payload.json
```

```text
Key              Value
---              -----
batch_results    [map[ciphertext:vault:v2:sGgZBI3v... key_version:2 reference:] map[ciphertext:vault:v2:H+hDoG4... key_version:2 reference:]]
```

同一个 `PT` 传了两次，得到的两段密文却不同。这就是 10.3 用 HMAC 做等值索引的原因。`@payload.json` 表示从文件加载请求体，也可以用 `vault write transit/encrypt/payments - < payload.json` 从标准输入读取。

### 10.7 让应用"只能加密，不能解密"

回到采集端。先把下面的策略保存为 `transit-encryptor.hcl`，只允许加密。如果采集端还要自己计算检索列，再单独给 `transit/hmac/payments` 的 `update` 权限。

```hcl
# transit-encryptor.hcl
path "transit/encrypt/payments" {
  capabilities = ["update"]
}

path "transit/decrypt/payments" {
  capabilities = ["deny"]
}
```

```bash
vault policy write transit-encryptor transit-encryptor.hcl
TOKEN=$(vault token create -policy=transit-encryptor -ttl=10m -field=token)
VAULT_TOKEN="$TOKEN" vault write -field=ciphertext transit/encrypt/payments plaintext="$PT"
# ✅ 成功（exit 0）

VAULT_TOKEN="$TOKEN" vault write -field=plaintext transit/decrypt/payments ciphertext="$CT"
```

```text
Error writing data to transit/decrypt/payments: Error making API request.
URL: PUT http://127.0.0.1:8200/v1/transit/decrypt/payments
Code: 403. Errors:
* 1 error occurred:
	* permission denied
```

可以把这套权限分配给**采集端服务**：它们能写入密文，但即使被攻破也无法解密历史数据。解密权限只给少数"读服务"。

> 注意：`transit/encrypt/*` 用的是 **`update`** 能力，不是 `read`。这是策略里最容易写错的一处。

## 原理：主密钥放在哪里，决定了谁能解密

```text
应用侧加密（传统）                  Transit 加密（加密即服务）
┌──────────────┐                  ┌──────────────┐
│ 应用 + 密钥   │ ← 密钥散布在各处   │ 应用          │
│ 自己实现 AES  │                  │ 调 encrypt API│
└──────────────┘                  └──────┬───────┘
      │                                  │
      ▼                                  ▼
  数据库里是密文，                   Vault 持有密钥
  但密钥也在应用服务器上             数据库里是密文（vault:v1:...）
```

关键差异：

| 维度 | 应用侧加密 | Transit |
| --- | --- | --- |
| 密钥位置 | 每台应用服务器 | 只在 Vault 内存/存储 |
| 轮换成本 | 应用自行管理版本和迁移 | `rotate` + 逐步 `rewrap` |
| 权限粒度 | "能加密"= "能解密" | 可分离（encrypt ≠ decrypt） |
| 审计 | 由应用实现 | 启用审计后可查每次 API 调用 |
| 语言/实现一致性 | 各自实现 | 统一由 Vault 保证 |
| 性能 | 本地最快 | 每次调用一次网络往返（可用批量/datakey 优化） |

**什么时候不该用 Transit**：超高频、超低延迟的字段级加解密。每一次 `encrypt` 都是一次网络往返，在每秒数万次以上的场景会成为瓶颈——这时用 datakey + 本地加密更合适。**具体阈值请用自己的压测数据判断**，不要照搬经验值。

## 踩坑与检查清单

- **输入必须是 base64。** 直接把明文丢进 `transit/encrypt/*` 会报 `* illegal base64 data at input byte 4`（字节位置随输入而变）；`transit/hmac/*` 上则是 `* unable to decode input as base64: illegal base64 data at input byte 0`。bash 里用 `printf '%s' '明文' | base64`。
- **别把 `rotate` 当成 `rewrap`。** `rotate` 只影响**新**数据；历史密文需要显式 `rewrap` 才会升级版本。
- **提高 `min_decryption_version` 会拒绝解密低于门槛的密文**，但不等于销毁旧密钥。先核对线上数据和备份的迁移状态。
- **区分明文备份和导出。** `allow_plaintext_backup` 控制明文备份，`exportable` 控制密钥导出。没有明确需求时两项都保持 `false`。
- **想彻底删除密钥**需要先 `vault write transit/keys/<name>/config deletion_allowed=true`，然后 `vault delete transit/keys/<name>`。删除后**所有历史密文永久无法解密**——务必先确认数据已经不再需要。
- **策略里 `encrypt`/`decrypt`/`hmac`/`rewrap` 是不同路径**，按需要分别授予，别用 `transit/*` 一把梭。
- **`convergent_encryption` 可以让相同明文得到相同密文**（便于等值查询），但它会**削弱语义安全性**（可做频率分析）。除非确实需要密文索引，否则不要开。

Transit 让采集端能用密钥加密，却不必持有主密钥。下一章把同样的权限分工用在 TLS 上：让服务能申请证书，却拿不到 CA 的签名私钥。
