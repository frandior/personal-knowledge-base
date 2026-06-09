---
title: 消息队列 · MOC
aliases:
  - 消息队列
  - Message Queue
  - MQ
status: ready
source: [[../raw/Back-end/RabbitMQ.md]]
tags:
  - moc
  - domain/message-queue
---

## 概述

消息队列（Message Queue）是分布式系统中实现异步解耦、削峰填谷、最终一致性的核心中间件。本目录聚焦 RabbitMQ（AMQP 协议实现），涵盖核心概念、工作模式和 Spring Boot 集成实践。

## 原子笔记索引

| 笔记 | 说明 |
|------|------|
| [[message-queue/rabbitmq-core-concepts]] | AMQP 协议模型、Channel/Exchange/Queue/Virtual Host 等核心概念 |
| [[message-queue/rabbitmq-work-modes]] | 五种工作模式：简单队列、工作队列、Fanout/Direct/Topic |
| [[message-queue/rabbitmq-spring-boot]] | Spring Boot 集成：依赖、rabbitTemplate、@RabbitListener、消息转换器 |

## 关联领域

- [[mybatis/_moc|MyBatis]] — 数据访问层，常与消息队列配合实现最终一致性
- [[spring/_moc|Spring 领域]] — 消息队列的基础运行环境
