---
title: MySQL 存储引擎对比
aliases:
  - 存储引擎
  - InnoDB 特性
  - MyISAM 特性
  - 数据库引擎选择
  - Storage Engine Comparison
status: ready
source: [[../raw/Back-end/SQL.md#存储引擎]]
tags:
  - domain/database
  - concept/storage-engine
---

## 核心内容

MySQL 支持多种存储引擎，常用引擎对比：

| 特性 | InnoDB（默认） | MyISAM | Memory |
|------|------|--------|--------|
| 事务支持 | ✓（redo log + undo log） | ✗ | ✗ |
| 锁级别 | 行锁（支持并发写入） | 表锁（写入串行化） | 表锁 |
| 外键 | ✓ | ✗ | ✗ |
| 聚簇索引 | ✓（必须且唯一） | ✗ | ✗ |
| 全文索引 | ≥ 5.6 支持 | ✓ | ✗ |
| 数据存储 | 表空间（.ibd 文件） | 独立文件 | 内存（重启丢失） |

**InnoDB 关键特性**：
- **行锁**：通过索引实现，未命中索引时升级为表锁（`update` 无索引条件导致全表锁）。
- **Redo Log**：WAL（日志先行）机制，提交时刷盘确保持久性；系统崩溃后通过 LSN 检查点重放恢复。
- **Undo Log**：实现事务原子性和 MVCC 版本链，存储原始版本记录。

**适用场景**：InnoDB 通用业务高并发写入；MyISAM 适合只读/日志类场景；Memory 适合临时缓存（参考 Redis）。

## 引用来源
- [[../raw/Back-end/SQL.md#存储引擎]]
- [[../raw/Back-end/SQL.md#InnoDB引擎]]

## 关联笔记
- [[database/innodb-btree]] — B+树索引是 InnoDB 存储引擎的核心索引结构
- [[database/innodb-mvcc]] — MVCC 是 InnoDB 实现事务隔离的关键机制

## 待补充/疑问
- MyISAM 在 MySQL 8.0 中仅支持精简版，实际使用场景极为有限
