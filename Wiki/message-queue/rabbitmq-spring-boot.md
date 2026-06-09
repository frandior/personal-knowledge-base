---
title: RabbitMQ Spring Boot 集成
aliases:
  - Spring AMQP
  - RabbitTemplate
  - RabbitListener
  - Jackson2JsonMessageConverter
status: ready
source:
  - [[../raw/Back-end/RabbitMQ.md]]
  - [[../raw/Back-end/Springboot.md]]
tags:
  - domain/message-queue
  - concept/integration
---

## 核心内容

Spring Boot 通过 `spring-boot-starter-amqp` 提供 RabbitMQ 集成。

**消息发送：** 使用 `rabbitTemplate.convertAndSend(exchange, routingKey, message)` 发送消息，自动完成 Java 对象到 AMQP 消息的转换。

**消息接收：** 使用 `@RabbitListener(queues = "queueName")` 注解标记消费者方法，支持在方法参数中直接注入消息体。

**消息转换器：** 默认使用 SimpleMessageConverter（仅支持 String/byte[]）。传输 Java 对象时需配置 `Jackson2JsonMessageConverter` 实现 JSON 序列化。

**消费者配置：** 设置 `spring.rabbitmq.listener.simple.prefetch: 1` 实现能者多劳，确保消费快的节点处理更多消息。

**绑定声明：** 可通过 Java Config 定义 Exchange、Queue、Binding 的 `@Bean`，或在 `@RabbitListener` 注解中通过 bindings 属性声明绑定关系。

## 引用来源
- [[../raw/Back-end/RabbitMQ.md]]
- [[../raw/Back-end/Springboot.md]]

## 关联笔记
- [[message-queue/rabbitmq-core-concepts]] — Exchange、Queue、Binding 的基础概念
- [[message-queue/rabbitmq-work-modes]] — 五种模式的绑定策略对比

## 待补充/疑问
- 消息可靠性（生产者确认、消费者 ACK、持久化）待补充
- 延迟队列、死信队列、优先级队列
