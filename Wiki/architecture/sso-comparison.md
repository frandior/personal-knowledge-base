---
title: SSO 单点登录方案对比
aliases: [SSO, 单点登录, 统一认证, CAS]
status: draft
source: [[../raw/Back-end/Architecture Design.md]]
tags: [domain/architecture, concept/sso]
---

## 核心内容
SSO（Single Sign-On）一次登录访问多个系统，核心理念是**中央认证中心（IdP）** 统一管理登录态。

**CAS 协议流程**：访问子系统 A → 重定向 CAS Server → 登录 → 生成 TGT → 下发 ST → 子系统 A 验证 → 访问子系统 B 复用 TGT 直接颁发 ST。

**OAuth2 作为 SSO**：利用授权码模式，授权服务器充当 IdP。优势是标准化程度高，劣势是 OAuth2 设计初衷为授权而非认证，OIDC 在其上补充了身份层。

**Session 共享（Spring Session + Redis）**：session 存入统一 Redis，任一子系统登录后全局可见。需同域或通过 token 传递。

**常见 SSO 对比**：

| 方案 | 原理 | 优势 | 劣势 |
|------|------|------|------|
| Session+Cookie 共享 | 同主域 Cookie + 统一 Redis | 强控制、实现简便 | 认证中心性能瓶颈 |
| Token 模式（JWT） | 子系统自行验签 | 去中心化、扩展性好 | 无法主动吊销 |
| 双 Token 模式 | Access + Refresh Token | 安全可控平衡 | 实现复杂度高 |

## 引用来源
- [[../raw/Back-end/Architecture Design.md#单点登录（sso）]]

## 关联笔记
- [[architecture/oauth2]] — OAuth2 授权码模式可作为 SSO 基础
- [[architecture/jwt]] — JWT 是 Token 模式 SSO 的核心实现
- [[spring/_moc|Spring 领域]] — Spring Session + Redis 实现 Session 共享

## 待补充/疑问
- OpenID Connect 在 OAuth2 之上的身份层扩展；CAS Server 部署方案
