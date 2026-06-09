---
title: MyBatis & MyBatis-Plus · MOC
aliases:
  - MyBatis
  - MyBatis-Plus
  - ORM
status: ready
source: [[../raw/Back-end/Mybatis.md]]
tags:
  - moc
  - domain/mybatis
---

## 概述

MyBatis 是 Java 生态的半自动 ORM 框架，MyBatis-Plus（MP）在其基础上提供无 SQL 的 CRUD 增强。本目录涵盖核心配置、动态 SQL、MP 增强能力及 Yudao Cloud 企业级扩展。

## 原子笔记索引

| 笔记 | 说明 |
|------|------|
| [[mybatis/mybatis-config-overview]] | MyBatis 核心配置、Mapper 代理机制、参数传递方式 |
| [[mybatis/mybatis-dynamic-sql]] | 动态 SQL 标签详解（if/where/choose/set/foreach/sql） |
| [[mybatis/mybatis-plus-features]] | MyBatis-Plus 增强能力（BaseMapper、LambdaQueryWrapper、分页、逻辑删除、乐观锁）及 Yudao BaseMapperX 扩展 |

## 关联领域

- [[spring/_moc|Spring 领域]] — MyBatis 的运行环境和数据源配置
- [[database/_moc|数据库领域]] — 数据库基础知识与 SQL 规范
- [[message-queue/_moc|消息队列]] — 配合 MQ 实现最终一致性事务方案
