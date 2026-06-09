---
title: InnoDB B+ 树索引
aliases:
  - B+Tree 索引
  - 聚簇索引
  - 二级索引
  - 自适应哈希索引
  - 页分裂与合并
status: ready
source: [[../raw/Back-end/SQL.md#索引结构]]
tags:
  - domain/database
  - concept/index
---

## 核心内容

**B+ 树结构特性**：
- **多叉平衡树**：n 阶 B+ 树有 n 个指针和 n-1 个 key，非叶子节点只存 key + 指针，不存数据。
- **页存储**：MySQL 默认页大小 16KB，每页最多约 1170 条指针（key 8B + 指针 6B），层高 n 时最末叶子存数据。
- **双向链表**：MySQL 在经典 B+ 树基础上增加叶子节点的双向链表指针，优化范围查询。

**聚簇索引 vs 二级索引**：
- **聚簇索引**：数据与索引同存储，叶子节点存整行数据。每张表必须有且只有一个（主键 → 第一个唯一索引 → 隐藏 rowid）。
- **二级索引**：叶子节点存主键值，查询需回表（通过主键再到聚簇索引取行数据）。
- **回表优化**：覆盖索引（查询字段全在索引中）避免回表，`Extra` 显示 `Using Index`。

**自适应哈希索引（AHI）**：
- InnoDB 自动在 Buffer Pool 中为热点页建立哈希索引，等值查询时提速（避免 B+ 树逐层查找）。
- 仅支持等值匹配（`=` / `IN`），不支持范围查询。
- 由全局变量 `adaptive_hash_index` 控制开关。

**页分裂与合并**：
- **页分裂**：乱序插入时，目标页已满则新开页，一半数据移入新页并重排链表。
- **页合并**：删除数据占页数据达 `MERGE_THRESHOLD`（默认 50%）时，与相邻页合并。
- 主键推荐自增顺序插入以减少页分裂。

## 引用来源
- [[../raw/Back-end/SQL.md#索引结构]]
- [[../raw/Back-end/SQL.md#主键优化]]

## 关联笔记
- [[database/storage-engine]] — B+ 树是 InnoDB 默认索引结构，不同引擎支持情况不同
- [[database/mysql-index-optimize]] — 索引优化实践建立在对 B+ 树结构理解之上
- [[database/innodb-mvcc]] — B+ 树行结构与 MVCC 隐藏字段协同工作

## 待补充/疑问
