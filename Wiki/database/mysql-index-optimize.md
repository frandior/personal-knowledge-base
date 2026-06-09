---
title: MySQL 索引优化
aliases:
  - 索引优化
  - 最左前缀原则
  - 覆盖索引
  - 索引下推
  - Explain 分析
  - ICP
status: ready
source: [[../raw/Back-end/SQL.md#sql性能分析]]
tags:
  - domain/database
  - concept/optimization
---

## 核心内容

**最左前缀原则**：联合索引 `(a, b, c)` 按字段顺序匹配。查询条件必须从最左列开始，跳列会导致后续索引失效。SQL 优化器会自动调整条件顺序（如 `WHERE b = ? AND a = ?` 可命中索引）。

**覆盖索引**：查询所需字段全部在索引中，避免回表。`Extra` 显示 `Using Index`。示例：`SELECT id, username, status FROM user WHERE username = ?`，建联合索引 `(username, status)` 即可覆盖。

**索引下推（ICP，Index Condition Pushdown）**：MySQL 5.6+ 特性，将 `WHERE` 条件中部分过滤下推到存储引擎层，减少回表次数。`Extra` 显示 `Using Index Condition`。

**Explain Extra 字段分析**：

| Extra 值 | 含义 | 优化方向 |
|----------|------|----------|
| `Using Index` | 覆盖索引，无需回表 | ✓ 理想状态 |
| `Using Index Condition` | 使用了索引下推 | 可进一步扩大覆盖列 |
| `Using Where` | 回表后过滤 | 考虑覆盖索引 |
| `Using filesort` | 非索引排序，性能差 | 为 `ORDER BY` 字段建索引 |
| `Using temporary` | 使用临时表，效率极低 | 优化 GROUP BY / DISTINCT |
| NULL | 回表查询 | 扩大索引覆盖范围 |

**索引失效常见场景**：联合索引顺序错乱、索引字段函数运算、隐式类型转换（`WHERE str_col = 123`）、模糊查询前导 `%`（`LIKE '%xx'`）、`OR` 条件中部分字段无索引。

**区分度测试**：`select count(distinct col)/count(*) from table`；区分度越高索引效果越好，低于 20% 的字段不适合建索引。

**联合索引排序**：`create index idx on t(a asc, b desc)` 支持 `order by a asc, b desc` 排序优化。

**批量插入优化**：手动开启事务 + 批量 insert values，500-1000 条一批。

**大数据分页优化**：使用覆盖索引+子查询代替直接 offset-limit，避免大量回表。示例：`SELECT * FROM t WHERE id > (SELECT id FROM t ORDER BY id LIMIT 1000000, 1) LIMIT 20`。

**锁升级陷阱**：UPDATE 语句必须走索引，否则行锁升级为表锁，并发性能骤降。

**索引设计原则**：数据量大/查询频繁的字段优先；针对 `WHERE` / `ORDER BY` / `GROUP BY` 建索引；长字符串优先前缀索引；更新频繁的字段避免过多索引。

## 引用来源
- [[../raw/Back-end/SQL.md#sql性能分析]]
- [[../raw/Back-end/SQL.md#索引]]
- [[../raw/Back-end/SQL.md#SQL优化]]

## 关联笔记
- [[database/innodb-btree]] — B+ 树结构决定了索引的可优化空间
- [[database/innodb-mvcc]] — 当前读的锁行为受索引影响（无索引升级表锁）

## 待补充/疑问
