---
title: 消息队列 RabbitMQ
status: draft
owners: 个人知识库
source_count: 2
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - backend
  - messaging
---

## 摘要
RabbitMQ 是基于 AMQP 协议的消息中间件，核心概念：channel（通道）、exchange（交换机）、queue（队列）、virtual host（虚拟主机）。本文涵盖五种工作模式和 Spring Boot 集成。

## 核心内容

### 五种工作模式

| 模式 | 交换机类型 | 特点 |
|------|-----------|------|
| 简单队列 | 无（默认） | 单生产者 → 单消费者 |
| 工作队列 | 无（默认） | 单生产者 → 多消费者，竞争消费 |
| Fanout | FanoutExchange | 广播到所有绑定队列 |
| Direct | DirectExchange | RoutingKey 精确匹配 |
| Topic | TopicExchange | RoutingKey 通配符匹配（`#` 多级，`*` 一级） |

### Spring Boot 集成
- 依赖：`spring-boot-starter-amqp`
- 发送：`rabbitTemplate.convertAndSend(exchange, routingKey, message)`
- 接收：`@RabbitListener(queues = "queueName")`
- 对象传输：配置 `Jackson2JsonMessageConverter` 消息转换器

### 消费者配置要点
- `prefetch: 1`：每次只取一条消息，处理完再取，实现能者多劳
- 绑定关系可通过 Java Config 或 `@RabbitListener` 注解声明
- 消息确认模式和死信队列待补充

## 引用来源
- [[../raw/Back-end/RabbitMQ.md]]
- [[../raw/Back-end/Springboot.md]]（第 5 节 - 消息）

## 关联页面
- [[spring]]

## 待补充/疑问
- 消息可靠性（生产者确认、消费者 ACK、持久化）待补充
- 延迟队列、死信队列、优先级队列
