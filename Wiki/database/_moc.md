---
title: 数据库领域地图
status: ready
tags:
  - moc
  - domain/database
---

## 领域概览
MySQL 数据库核心知识体系，涵盖存储引擎、InnoDB 引擎原理（B+树索引、MVCC、锁机制）、SQL 索引优化策略以及数据库分库分表方案。

## 原子笔记清单
| 笔记 | 摘要 | 优先级 |
|------|------|--------|
| [[database/storage-engine]] | InnoDB vs MyISAM vs Memory：事务、锁级别、聚簇索引、适用场景 | 基础 |
| [[database/innodb-btree]] | B+树结构、聚簇索引 vs 二级索引、自适应哈希索引、页分裂与合并 | 🔥 热点 |
| [[database/innodb-mvcc]] | Undo Log 版本链、ReadView 规则、快照读 vs 当前读、RC/RR 差异 | 🔥 热点 |
| [[database/mysql-index-optimize]] | 最左前缀原则、覆盖索引、索引下推（ICP）、Explain Extra 分析 | 🔥 热点 |
| [[database/sharding]] | 垂直拆分 vs 水平拆分、分片策略、全局主键、跨分片查询问题 | 进阶 |

## 关联 Raw 素材
- [[../raw/Back-end/SQL.md]]

## 关联领域
- [[java/_moc|Java 领域]]
- [[spring/_moc|Spring 领域]]
