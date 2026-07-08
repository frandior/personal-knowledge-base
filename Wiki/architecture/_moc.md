---
title: 架构领域地图
aliases:
  - 架构
  - Architecture
  - 系统架构
status: ready
source: [[../raw/Back-end/Architecture Design.md]]
tags:
  - moc
  - domain/architecture
---

## 领域概览
认证授权方案与架构设计：OAuth2 四种授权模式、JWT 无状态令牌、SSO 单点登录方案对比。

## 原子笔记清单
| 笔记 | 摘要 | 优先级 |
|------|------|--------|
| [[architecture/oauth2]] | OAuth2 四种授权模式、Authorization Code + PKCE 流程、Refresh Token | 基础 |
| [[architecture/jwt]] | JWT 三段式结构、签名算法、无状态认证原理、JWT vs Session | 基础 |
| [[architecture/sso-comparison]] | SSO 核心原理、CAS 协议、OAuth2 作为 SSO、Session 共享方案对比 | 进阶 |

## 关联 Raw 素材
- [[../raw/Back-end/Architecture Design.md]]

## 关联领域
- [[spring/_moc|Spring 领域]]
