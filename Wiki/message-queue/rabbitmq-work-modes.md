---
title: RabbitMQ 五种工作模式
aliases:
  - MQ 工作模式
  - RabbitMQ 模式
  - Fanout
  - Direct
  - Topic
status: ready
source: [[../raw/Back-end/RabbitMQ.md]]
tags:
  - domain/message-queue
  - concept/pattern
---

## 核心内容

RabbitMQ 的五种工作模式按交换机类型和绑定规则区分：

| 模式 | 交换机类型 | 特点 |
|------|-----------|------|
| 简单队列 | 无（默认） | 单生产者 → 单消费者，直连队列 |
| 工作队列 | 无（默认） | 单生产者 → 多消费者，竞争消费，适合任务分发 |
| Fanout | FanoutExchange | 广播到所有绑定队列，忽略 RoutingKey |
| Direct | DirectExchange | RoutingKey 精确匹配，点对点精准路由 |
| Topic | TopicExchange | RoutingKey 通配符匹配（`#` 多级，`*` 一级） |

**工作队列**通过设置 `prefetch: 1` 实现能者多劳，避免消息倾斜积压在慢消费者。

**Direct 与 Topic 的区别**：前者要求 RoutingKey 完全一致，后者支持通配符模式匹配，适合分类订阅场景。

## 引用来源
- [[../raw/Back-end/RabbitMQ.md]]

## 关联笔记
- [[message-queue/rabbitmq-core-concepts]] — Exchange 类型与 Binding 的基础概念
- [[message-queue/rabbitmq-spring-boot]] — 如何在 Spring Boot 中声明各模式的 Bean

## 待补充/疑问
