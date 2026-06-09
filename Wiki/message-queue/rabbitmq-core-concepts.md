---
title: RabbitMQ 核心概念
aliases:
  - AMQP
  - RabbitMQ Channel
  - Exchange
  - 虚拟主机
  - Virtual Host
status: ready
source: [[../raw/Back-end/RabbitMQ.md]]
tags:
  - domain/message-queue
  - concept/architecture
---

## 核心内容

RabbitMQ 基于 AMQP（Advanced Message Queuing Protocol）实现消息路由。消息生产者发送消息到 Exchange（交换机），由 Exchange 根据 Binding 规则路由到 Queue（队列），消费者从 Queue 拉取或订阅消息。

**核心组件：**
- **Channel（通道）**：建立在 TCP 连接之上的虚拟连接，每个 Channel 独立处理逻辑，复用 TCP 连接减少开销。
- **Exchange（交换机）**：消息路由中枢，支持 Direct/Fanout/Topic 三种类型（对应不同路由规则）。
- **Queue（队列）**：消息存储容器，消费者订阅的目标。
- **Virtual Host（虚拟主机）**：租户隔离单元，一个 VHost 内有独立的 Exchange/Queue 命名空间，权限独立。

**消息流向：** Producer → Exchange（+RoutingKey） → Binding → Queue → Consumer

## 引用来源
- [[../raw/Back-end/RabbitMQ.md]]

## 关联笔记
- [[message-queue/rabbitmq-work-modes]] — 各工作模式对应不同的 Exchange 类型和绑定策略
- [[message-queue/rabbitmq-spring-boot]] — Spring Boot 中如何声明 Exchange/Queue/Binding

## 待补充/疑问
