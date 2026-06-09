---
title: InnoDB MVCC 多版本并发控制
aliases:
  - MVCC 原理
  - Undo Log 版本链
  - ReadView 规则
  - 快照读
  - 当前读
  - 多版本并发控制
status: ready
source: [[../raw/Back-end/SQL.md#MVCC原理]]
tags:
  - domain/database
  - concept/mvcc
---

## 核心内容

MVCC 通过 Undo Log 版本链 + ReadView 实现无锁一致性读，是 InnoDB 实现高并发事务隔离的核心机制。

**隐藏字段**：每行数据包含 `db_trx_id`（最近修改事务 ID）和 `db_roll_ptr`（回滚指针，指向上一版本），构成版本链链表。

**Undo Log 版本链**：每次事务修改生成新版本记录，通过 `db_roll_ptr` 串联成链（类似栈）。事务提交后不会立即删除（MVCC 仍需访问旧版本）。

**ReadView 生成规则（快照读时）**：

| 字段 | 含义 |
|------|------|
| `m_ids` | 当前活跃事务 ID 集合 |
| `min_trx_id` | 最小活跃事务 ID |
| `max_trx_id` | 预分配事务 ID（已使用最大 ID + 1） |
| `creator_trx_id` | 创建 ReadView 的事务 ID |

**可见性判断**（从版本链头部逐条匹配）：

| 条件 | 可见 | 说明 |
|------|------|------|
| `trx_id == creator_trx_id` | ✓ | 当前事务自身修改 |
| `trx_id < min_trx_id` | ✓ | 版本在 ReadView 创建前已提交 |
| `trx_id > max_trx_id` | ✗ | 异常或未来事务 |
| `trx_id ∈ (min_trx_id, max_trx_id]` 且不在 `m_ids` | ✓ | ReadView 创建前已提交的事务 |
| `trx_id ∈ m_ids` | ✗ | 其他活跃事务未提交 |

**快照读 vs 当前读**：
- **快照读**：普通 `SELECT` 无锁，读取可见版本。
- **当前读**：`SELECT ... FOR UPDATE` / `LOCK IN SHARE MODE` / `UPDATE` / `DELETE`，读取最新已提交版本并加锁。

**RC vs RR 差异**：
- **RC（Read Committed）**：每次快照读都生成新的 ReadView，可能出现不可重复读。
- **RR（Repeatable Read，MySQL 默认）**：事务内第一次快照读生成 ReadView 后复用，保证同一事务多次读取结果一致。

## 引用来源
- [[../raw/Back-end/SQL.md#MVCC原理]]
- [[../raw/Back-end/SQL.md#ReadView]]

## 关联笔记
- [[database/storage-engine]] — Undo Log 是 InnoDB 特有的存储引擎实现
- [[database/innodb-btree]] — MVCC 的隐藏字段存储在 B+ 树的行结构中
- [[database/mysql-index-optimize]] — 当前读的锁机制影响索引选择

## 待补充/疑问
