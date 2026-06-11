---
title: Spring Cloud Gateway 网关
status: ready
source: [[../raw/Back-end/SpringCloud.md]]
tags:
  - domain/spring
  - concept/microservice
aliases:
  - Gateway
  - API 网关
  - 服务网关
  - Spring Cloud Gateway
---

## 核心内容

### 三核心模型

- **Route（路由）**：网关的基本构建块，包含 ID、目标 URI、断言集合和过滤器集合
- **Predicate（断言）**：匹配 HTTP 请求的规则，支持 Path/Cookie/Header/Host/Method/时间等多种断言工厂
- **Filter（过滤器）**：对请求或响应进行修改，分为 GatewayFilter（路由级）和 GlobalFilter（全局级）

### 过滤器链执行顺序

- 执行顺序：`default-filters` → 路由级 filters → GlobalFilter
- 同一阶段内的过滤器按 `@Order` 注解值或 `Ordered` 接口返回值升序执行
- pre 类型过滤器在请求转发前执行，post 类型在响应返回前执行

### Gateway vs Zuul 对比

| 对比项 | Spring Cloud Gateway | Zuul 1.x |
|--------|--------------------|----------|
| 底层实现 | WebFlux + Netty 异步非阻塞 | Servlet + Tomcat 同步阻塞 |
| 性能 | 高吞吐、低延迟 | 较差 |
| 长连接 | 原生支持 WebSocket | 不支持 |
| 限流 | 内置 RequestRateLimiter | 需自行集成 |

## 引用来源

- [[../raw/Back-end/SpringCloud.md]]

## 关联笔记

- [[spring/spring-cloud-nacos]]
- [[spring/spring-cloud-feign]]

## 待补充/疑问

- Gateway 与 Kubernetes Ingress 的关系和替代场景
- 自定义 GatewayFilter 工厂的开发方式
