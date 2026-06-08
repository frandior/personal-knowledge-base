---
title: 数据库与 SQL
status: ready
owners: 个人知识库
source_count: 1
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - backend
  - database
---

## 摘要
MySQL 数据库从安装部署到开发运维的系统知识，包含 SQL 四类语言、索引优化、InnoDB 引擎原理、分库分表和主从复制。

## 核心内容

### SQL 快速参考
- **DQL 执行顺序**：FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT

### 存储引擎对比
| 引擎 | 事务 | 锁级别 | 适用场景 |
|------|------|-------|---------|
| InnoDB（默认） | ✓ | 行锁 | 通用业务，高并发写入 |
| MyISAM | ✗ | 表锁 | 只读/日志类 |
| Memory | ✗ | 表锁 | 临时缓存 |

### InnoDB 关键特性
- **B+Tree 索引**：所有数据存储在叶子节点，形成双向链表，适合范围查询
- **MVCC 多版本并发控制**：通过 undo log 版本链 + ReadView 实现快照读，RR 级别下避免幻读
- **Redo Log（持久性）**+ **Undo Log（原子性+MVCC）**

### 索引优化要点
1. 联合索引遵循**最左前缀原则**
2. 避免索引失效：函数运算、隐式类型转换、模糊查询前导 `%`
3. 覆盖索引避免回表：查询字段全部在索引中
4. `explain` 分析 type 字段：`const > eq_ref > ref > range > index > ALL`

### 事务隔离级别
| 级别 | 脏读 | 不可重复读 | 幻读 |
|------|-----|-----------|------|
| Read Uncommitted | ✓ | ✓ | ✓ |
| Read Committed | ✗ | ✓ | ✓ |
| Repeatable Read（MySQL 默认） | ✗ | ✗ | ✓（MVCC 解决多数情况） |
| Serializable | ✗ | ✗ | ✗ |

### 分库分表
- **垂直拆分**：按业务/字段拆分
- **水平拆分**：按数据行拆分，需要路由规则
- **实现方案**：ShardingJDBC（应用层，Java专用）、MyCat（中间件，多语言）

## 引用来源
- [[../raw/Back-end/SQL.md]]

## 关联页面
- [[spring]]
- [[mybatis]]
- [[practice]]
- [[resource]]

## 待补充/疑问
- MySQL 8.0 新特性（窗口函数、CTE）待补充
- 分库分表的 ShardingJDBC 实现代码待补充
