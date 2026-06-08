---
title: 架构设计与认证
status: draft
owners: 个人知识库
source_count: 2
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - backend
  - architecture
---

## 摘要
微服务架构中的认证授权方案，涵盖 OAuth2 流程、JWT 结构、三种单点登录（SSO）模式对比。

## 核心内容

### OAuth2 认证流程
1. 客户端请求 → 跳转登录 → 获取回调 URL
2. 认证中心生成授权码 code
3. 应用服务用 code 换取 token
4. 请求头携带 token 访问资源

### JWT 结构（三段 Base64，以 `.` 分割）
| 部分        | 内容                                 |
| --------- | ---------------------------------- |
| Header    | `{"typ":"JWT","alg":"HS256"}`      |
| Payload   | 用户信息 + 过期时间等声明                     |
| Signature | HMACSHA256(header.payload, secret) |

### SSO 三种模式对比

| 模式 | 原理 | 优势 | 劣势 |
|------|------|------|------|
| Session+Cookie | 认证中心维护 session，同主域共享 cookie | 强控制用户 | 认证中心压力大 |
| Token（JWT） | 子系统自行验证 Token | 认证中心压力小 | 失去对用户控制 |
| 双 Token | Access Token + Refresh Token | 平衡安全与控制 | 实现复杂 |

### 微服务架构全景
```
服务网关（Gateway）→ 注册中心/配置中心（Nacos）→ 服务集群
  → 存储层：分布式缓存（Redis）+ 搜索（ES）+ 数据库集群
CI/CD：Jenkins → Docker → Kubernetes / Rancher
```

## 引用来源
- [[../raw/Back-end/Architecture Design.md]]
- [[../raw/Back-end/SpringCloud.md]]

## 关联页面
- [[spring]]
- [[docker]]

## 待补充/疑问
- Spring Security 具体配置实现 → 详见 [[spring]]
- Keycloak 等开源认证中心方案
