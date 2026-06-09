---
title: Spring 缓存抽象
aliases:
  - Spring Cache
  - 缓存注解
  - 缓存抽象
  - @Cacheable
  - @CacheEvict
  - 缓存雪崩
  - 缓存穿透
status: ready
source: [[../raw/Back-end/Springboot.md]]
tags:
  - domain/spring
  - concept/cache
---

## 核心内容

### 核心注解

- **`@Cacheable`**：先查缓存，命中则直接返回；未命中则执行方法并将结果写入缓存
- **`@CacheEvict`**：执行方法后清除指定缓存，支持 `allEntries` 清空整个分区、`beforeInvocation` 控制清除时机
- **`@CachePut`**：始终执行方法并将返回值更新到缓存，不影响方法执行
- **`@Caching`**：组合多个缓存操作于同一方法
- 需在启动类添加 `@EnableCaching` 启用缓存

### 缓存雪崩/穿透/击穿

- **缓存穿透**：查询不存在的数据。解决方案：布隆过滤器或缓存空值
- **缓存击穿**：热点 key 过期，大并发请求直击 DB。解决方案：互斥锁或逻辑过期
- **缓存雪崩**：大量 key 同时过期或 Redis 宕机。解决方案：随机过期时间、集群部署、本地缓存兜底

### 缓存实现方案

| 方案 | 特点 | 适用场景 |
|------|------|---------|
| Redis | 分布式，支持高并发 | 多实例共享缓存 |
| Caffeine | 本地内存，W-TinyLFU 淘汰策略 | 单机高性能场景 |
| Ehcache | 本地内存+磁盘持久化，XML 配置 | 需要持久化的本地缓存 |

## 引用来源

- [[../raw/Back-end/Springboot.md]]

## 关联笔记

- [[spring/spring-boot-autoconfig]]
- [[spring/spring-transaction]]

## 待补充/疑问

- Spring Cache 中 Redis 默认 JDK 序列化与 JSON 序列化的对比
- JetCache 两级缓存（本地+远程）的最佳实践
