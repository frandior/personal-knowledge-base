---
title: Redis 基础
aliases:
  - Redis 数据结构
  - Redis 命令
  - Redis 数据类型
  - 远程字典服务
status: draft
source: [[../raw/Back-end/Redis.md]]
tags:
  - domain/database
  - concept/cache
---

## 核心内容

### 数据结构类型

| 类型 | 说明 | 等级 |
|------|------|------|
| String | 字符串/数值，支持 INCR 自增 | 基本 |
| Hash | 字段-值映射，适合对象存储 | 基本 |
| List | 双向链表，支持 LPUSH/RPOP 阻塞操作 | 基本 |
| Set | 无序集合，支持交/并/差集运算 | 基本 |
| SortedSet | 有序集合，按 score 排序，适合排行榜 | 基本 |
| GEO | 地理坐标存储和距离计算 | 高级 |
| BitMap | 位图操作，适合签到/布隆过滤器 | 高级 |
| HyperLogLog | 基数统计（去重计数），有误差 | 高级 |

### 常用命令精选

- **通用**：`KEYS` / `DEL` / `EXISTS` / `EXPIRE` / `TTL`
- **String**：`SET key value [NX\|XX] [EX seconds]` / `GET` / `INCR` / `INCRBY`
- **Hash**：`HSET key field value` / `HGET` / `HGETALL`
- **List**：`LPUSH` / `RPUSH` / `LPOP` / `BLPOP key seconds`（阻塞）
- **Set**：`SADD` / `SMEMBERS` / `SINTER`（交集）/ `SDIFF`（差集）
- **SortedSet**：`ZADD key score member` / `ZRANGE` / `ZREVRANGE` / `ZINCRBY`

### Key 命名规范

`<项目名>:<业务名>:<类型>:<ID>`，如 `myapp:user:profile:1001`

## 引用来源

- [[../raw/Back-end/Redis.md]]

## 关联笔记

- [[spring/spring-cache]] — Spring 缓存抽象将 Redis 作为分布式缓存实现，结合 @Cacheable 注解使用
- [[database/_moc]] — 数据库领域全貌
- [[spring/_moc|Spring 领域]] — Redis 在 Spring 生态中的缓存集成

## 待补充/疑问

- Redis 持久化机制（RDB vs AOF）的对比和选型
- Redis 集群方案（主从/哨兵/Cluster）的原理
- Redis 内存淘汰策略详解
