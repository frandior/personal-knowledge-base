---
title: MyBatis 核心配置
aliases:
  - mybatis-config.xml
  - Mapper 代理
  - @Param
status: ready
source: [[../raw/Back-end/Mybatis.md]]
tags:
  - domain/mybatis
  - concept/configuration
---

## 核心内容

**核心配置文件** `mybatis-config.xml` 管理数据源（DataSource）、类型别名（typeAliases）和映射文件注册（mappers）。

**Mapper 代理机制**：MyBatis 通过动态代理为 Mapper 接口生成实现类。接口与 XML 映射文件必须**同名同包**（接口文件在 `com/hd/mapper`，XML 必须在资源目录的 `com/hd/mapper` 保持层级一致），否则运行期报绑定异常。

**参数传递方式**有三种：
1. **散装参数**：方法参数前加 `@Param("name")`，XML 中通过 `#{name}` 引用。
2. **实体类封装**：参数为 Java 对象，XML 中直接使用属性名 `#{fieldName}`。
3. **Map 集合**：适用于动态组装查询条件，通过 key 引用值。

## 引用来源
- [[../raw/Back-end/Mybatis.md]]

## 关联笔记
- [[mybatis/mybatis-dynamic-sql]] — XML 中的 SQL 动态构建依赖核心配置的映射文件注册
- [[mybatis/mybatis-plus-features]] — MP 基于 MyBatis 核心配置之上提供无 SQL CRUD

## 待补充/疑问
