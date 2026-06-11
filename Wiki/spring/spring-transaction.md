---
title: Spring 声明式事务管理
status: ready
source: [[../raw/Back-end/Spring.md]]
tags:
  - domain/spring
  - concept/transaction
aliases:
  - 事务管理
  - @Transactional
  - 声明式事务
  - 传播行为
  - 事务隔离级别
---

## 核心内容

### @Transactional 注解

- 可标注在类或方法上，类级别为方法级事务的默认值
- 通过 `@EnableTransactionManagement` 开启注解事务（Spring Boot 自动配置）
- 基于 AOP 代理拦截方法执行，在方法前后自动执行 commit/rollback

### 7 种事务传播行为

| 传播行为 | 说明 |
|---------|------|
| REQUIRED（默认） | 有事务则加入，无则新建 |
| SUPPORTS | 有事务则加入，无则非事务执行 |
| MANDATORY | 必须有已有事务，否则抛异常 |
| REQUIRES_NEW | 挂起当前事务，新建独立事务 |
| NOT_SUPPORTED | 挂起当前事务，以非事务方式执行 |
| NEVER | 必须无事务，否则抛异常 |
| NESTED | 存在事务则嵌套执行（基于 JDBC 保存点） |

### 5 种隔离级别

ISOLATION_DEFAULT（使用数据库默认）、READ_UNCOMMITTED、READ_COMMITTED、REPEATABLE_READ、SERIALIZABLE

### 事务失效的 5 种常见场景

1. **未开启事务管理**：缺少 `@EnableTransactionManagement` 或启动类未扫描
2. **方法非 public**：`@Transactional` 基于代理实现，仅对 public 方法生效
3. **自调用绕过代理**：同类中方法 A 调用方法 B，B 的 `@Transactional` 不生效
4. **异常类型不匹配**：默认仅回滚 RuntimeException 和 Error，checked exception 不回滚（需配置 `rollbackFor`）
5. **捕获异常未抛出**：方法内 try-catch 吃掉异常，事务管理器无法感知失败

## 引用来源

- [[../raw/Back-end/Spring.md]]

## 关联笔记

- [[spring/spring-aop]]
- [[spring/spring-ioc]]

## 待补充/疑问

- `@Transactional` 与 `@Cacheable` 混合使用时的注意事项
- 分布式事务（Seata/XA/TCC）的适用场景对比
