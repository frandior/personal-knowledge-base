---
title: 数据库领域地图
aliases:
  - 数据库
  - Database
  - SQL
  - MySQL
  - Redis
status: ready
source:
  - [[../raw/Back-end/SQL.md]]
  - [[../raw/Back-end/Redis.md]]
tags:
  - moc
  - domain/database
---

## 领域概览
数据库核心知识体系：MySQL 存储引擎、InnoDB 引擎原理（B+树索引、MVCC、锁机制）、SQL 索引优化策略以及数据库分库分表方案；Redis 缓存数据库基础。

## 原子笔记清单
| 笔记 | 摘要 | 优先级 |
|------|------|--------|
| [[database/storage-engine]] | InnoDB vs MyISAM vs Memory：事务、锁级别、聚簇索引、适用场景 | 基础 |
| [[database/innodb-btree]] | B+树结构、聚簇索引 vs 二级索引、自适应哈希索引、页分裂与合并 | 🔥 热点 |
| [[database/innodb-mvcc]] | Undo Log 版本链、ReadView 规则、快照读 vs 当前读、RC/RR 差异 | 🔥 热点 |
| [[database/mysql-index-optimize]] | 最左前缀原则、覆盖索引、索引下推（ICP）、Explain Extra 分析 | 🔥 热点 |
| [[database/sharding]] | 垂直拆分 vs 水平拆分、分片策略、全局主键、跨分片查询问题 | 进阶 |
| [[database/mysql-ops]] | MySQL 启动/状态/备份/日志查看等运维命令速查 | 基础 |
| [[database/redis-basics]] | Redis 数据类型、常用命令、key 规范；分布式缓存基础 | 基础 |

## 关联 Raw 素材
- [[../raw/Back-end/SQL.md]]
- [[../raw/Back-end/Redis.md]]

## 关联领域
- [[java/_moc|Java 领域]]
- [[spring/_moc|Spring 领域]]
