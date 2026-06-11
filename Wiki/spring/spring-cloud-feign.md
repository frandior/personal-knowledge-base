---
title: Feign 声明式 HTTP 客户端
status: ready
source: [[../raw/Back-end/SpringCloud.md]]
tags:
  - domain/spring
  - concept/microservice
aliases:
  - Feign
  - OpenFeign
  - 声明式远程调用
  - HTTP 客户端
---

## 核心内容

### @FeignClient 使用

- `@FeignClient("service-name")` 声明远程服务调用客户端接口
- 接口方法使用 Spring MVC 注解（`@GetMapping`、`@PostMapping`）映射远程端点
- 通过 `@EnableFeignClients(clients = {XxxClient.class})` 在启动类开启扫描

### Ribbon 负载均衡整合

- Feign 默认整合 Ribbon，实现客户端负载均衡
- 支持多种策略：RoundRobinRule（轮询）、RandomRule（随机）、NacosRule（同集群优先）
- 可通过配置文件指定服务级别的负载均衡规则

### Sentinel 熔断整合

- Feign 支持 `@FeignClient` 的 `fallback` 和 `fallbackFactory` 属性配置熔断降级
- 远程服务不可用时自动触发熔断逻辑，返回降级响应
- 需在配置中开启 `feign.sentinel.enabled=true`

### 性能优化

- 开启 HTTP 连接池：引入 `feign-httpclient` 依赖，配置 `feign.httpclient.enabled=true`
- 配置日志级别：`feign.client.config.default.logger-level` 可选 NONE/BASIC/HEADERS/FULL

## 引用来源

- [[../raw/Back-end/SpringCloud.md]]

## 关联笔记

- [[spring/spring-cloud-nacos]]
- [[spring/spring-cloud-gateway]]

## 待补充/疑问

- Feign 的请求拦截器（RequestInterceptor）使用场景
- Feign 与 WebClient 响应式调用的对比分析
