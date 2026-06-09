---
title: JWT（JSON Web Token）
aliases: [JWT, JSON Web Token, JSON Web 令牌]
status: draft
source: [[../raw/Back-end/Architecture Design.md]]
tags: [domain/architecture, concept/jwt]
---

## 核心内容
JWT 是一种无状态令牌格式，由三段 Base64URL 编码字符串以 `.` 拼接：**Header.Payload.Signature**。

- **Header**：类型（`typ: JWT`）和签名算法（`alg`）。
- **Payload**：注册声明（iss/sub/exp/jti）、公共声明、私有声明。仅 Base64 编码**非加密**，不应存敏感信息。
- **Signature**：对 `header.payload` 通过 secret 签名防篡改。

**常见签名算法**：HS256（对称 HMAC + SHA256）、RS256（非对称 RSA + SHA256）。

**无状态认证**：服务器不存 session，请求头携带 JWT 自行验签。优势是水平扩展友好，劣势是无法主动吊销。

**JWT vs Session**：Session 有状态需存储、服务端可控；JWT 无状态去中心化，但无法主动注销。

**刷新与黑名单**：Access Token 短时效（15 min），Refresh Token 长时效（7 天）。紧急吊销需维护黑名单或缩短有效期。

## 引用来源
- [[../raw/Back-end/Architecture Design.md#jwt]]

## 关联笔记
- [[architecture/oauth2]] — OAuth2 常使用 JWT 作为 token 格式
- [[architecture/sso-comparison]] — JWT 是 Token 模式 SSO 的核心载体

## 待补充/疑问
- JWT 常见安全漏洞（alg=none 攻击、密钥泄露）
