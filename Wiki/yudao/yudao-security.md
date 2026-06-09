---
title: Yudao 安全配置
status: ready
aliases:
  - Yudao安全
  - yudao security
  - 免登陆
  - PermitAll
  - PreAuthenticated
  - 三方登录
  - JustAuth
source:
  - ../raw/Back-end/Yudao Cloud.md
tags:
  - domain/yudao
  - concept/security
  - concept/spring-security
---

## 核心内容

### 安全配置方式

| 需求 | 方案 |
|------|------|
| 免登陆 URL | `yudao.security.permit-all_urls` 配置或 `@PermitAll` 注解 |
| 登录校验 | `@PreAuthenticated` 注解标记需认证接口 |
| 自定义规则 | 扩展抽象类 `AuthorizeRequestsCustomizer` |
| 三方登录 | 集成 JustAuth 组件 |

## 引用来源
- [[../raw/Back-end/Yudao Cloud.md]]

## 关联笔记
- [[yudao/yudao-module]]
- [[spring/_moc|Spring 领域]]

## 待补充/疑问
- 数据权限拦截器原理
- 多租户安全隔离
