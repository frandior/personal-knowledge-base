---
title: MyBatis-Plus 增强特性
aliases:
  - BaseMapper
  - LambdaQueryWrapper
  - PaginationInnerInterceptor
  - @TableLogic
  - @Version
  - BaseMapperX
status: ready
source:
  - [[../raw/Back-end/Mybatis.md]]
  - [[../raw/Back-end/Yudao Cloud.md]]
tags:
  - domain/mybatis
  - concept/enhancement
---

## 核心内容

MyBatis-Plus（MP）在 MyBatis 核心基础上提供了免 SQL 的 CRUD 和其他企业级增强：

**标准 CRUD**：继承 `BaseMapper<T>` 即可获得 insert/delete/update/select 全套方法，无需编写任何 XML。

**LambdaQueryWrapper**：类型安全的条件查询构建器，通过 Lambda 表达式引用实体字段，避免字段名字符串硬编码带来的重构风险。

**分页功能**：配置 `PaginationInnerInterceptor` 拦截器后，直接使用 `IPage<T>` 接口进行分页查询，自动生成 COUNT 语句。

**逻辑删除**：`@TableLogic(value="0", delval="1")` 注解标记逻辑删除字段，DELETE 操作自动转为 UPDATE 设置删除标记。

**乐观锁**：`@Version` 注解标记版本字段，UPDATE 时自动 CAS 校验版本号，检测到并发冲突时更新失败。

### Yudao Cloud 扩展：BaseMapperX

Yudao Cloud 在 MP `BaseMapper` 上进一步封装 `BaseMapperX`，提供连表分页、行锁查询（`selectForUpdate`）、批量操作和空值保护等企业级特性。详见 [[yudao/_moc|Yudao Cloud 文档]]。

## 引用来源
- [[../raw/Back-end/Mybatis.md]]
- [[../raw/Back-end/Yudao Cloud.md]]

## 关联笔记
- [[mybatis/mybatis-config-overview]] — MP 的自动配置依赖 MyBatis 核心配置
- [[mybatis/mybatis-dynamic-sql]] — MP 依然支持 XML 动态 SQL 编写复杂查询
- [[yudao/_moc|Yudao Cloud]] — BaseMapperX 扩展的完整说明

## 待补充/疑问
- MyBatis-Plus 代码生成器（AutoGenerator）使用说明
