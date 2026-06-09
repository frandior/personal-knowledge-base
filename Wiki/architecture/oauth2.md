---
title: OAuth2 授权框架
aliases: [OAuth2, OAuth 2.0, 授权码模式, 开放授权]
status: draft
source: [[../raw/Back-end/Architecture Design.md]]
tags: [domain/architecture, concept/oauth]
---

## 核心内容
OAuth2 是第三方授权场景的标准框架，解决"用户授权第三方应用访问资源"而不泄露凭证的问题。核心角色：资源拥有者、客户端、授权服务器、资源服务器。

**四种授权模式**：授权码模式（Authorization Code，最安全，Web 后端场景）、隐式模式（直接返回 token，已不推荐）、密码模式（直接提供密码，仅限信任应用）、客户端凭证模式（服务间通信）。

**授权码 + PKCE**：客户端生成 `code_verifier` + `code_challenge`，授权服务器校验，防止授权码拦截攻击，是移动端和 SPA 推荐方案。

**Refresh Token**：Access Token 过期后通过 Refresh Token 获取新 token，兼顾安全与体验。

## 引用来源
- [[../raw/Back-end/Architecture Design.md#oauth2]]

## 关联笔记
- [[architecture/jwt]] — OAuth2 常以 JWT 作为 token 格式
- [[architecture/sso-comparison]] — OAuth2 可作为 SSO 基础方案

## 待补充/疑问
- Spring Security OAuth2 配置实现；Keycloak 等方案对比
