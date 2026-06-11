---
title: Nacos 注册中心与配置中心
status: ready
source: [[../raw/Back-end/SpringCloud.md]]
tags:
  - domain/spring
  - concept/microservice
aliases:
  - Nacos
  - 注册中心
  - 配置中心
  - Alibaba Nacos
---

## 核心内容

### 注册中心功能

- **服务注册与发现**：微服务启动时向 Nacos Server 注册地址，消费者通过服务名发现实例
- **健康检查**：临时实例基于心跳检测（客户端主动发送），永久实例基于服务端主动探测
- **同集群优先**：通过 `NacosRule` 负载均衡策略实现同集群内优先调用
- **权重控制**：在 Nacos 控制台调节实例权重，权重越高分配的流量越大，适用于灰度发布

### 配置中心功能

- **动态刷新**：配置变更后自动推送到客户端，`@ConfigurationProperties` + `@RefreshScope` 生效
- **命名空间（Namespace）**：隔离不同环境（dev/test/prod），不同命名空间的服务不可互相发现
- **Group**：同一命名空间内的配置分组，默认 DEFAULT_GROUP
- **配置优先级**：`<application>-<profile>.yaml` > `<application>.yaml` > `application.yaml`

### 临时实例 vs 永久实例

| 类型 | 健康检查方式 | 实例状态 |
|------|-------------|---------|
| 临时实例（默认） | 客户端心跳，超时即删除 | 不持久化 |
| 永久实例（ephemeral=false） | 服务端主动探测 | 持久化存储 |

## 引用来源

- [[../raw/Back-end/SpringCloud.md]]

## 关联笔记

- [[spring/spring-cloud-gateway]]
- [[spring/spring-cloud-feign]]

## 待补充/疑问

- Nacos 2.x 的 gRPC 连接机制与 1.x HTTP 长轮询的对比
