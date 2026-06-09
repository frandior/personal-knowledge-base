---
title: MyBatis 动态 SQL
aliases:
  - 动态 SQL 标签
  - MyBatis 标签
  - foreach
  - choose when otherwise
status: ready
source: [[../raw/Back-end/Mybatis.md]]
tags:
  - domain/mybatis
  - concept/dynamic-sql
---

## 核心内容

MyBatis 的动态 SQL 通过 XML 标签实现条件组合，避免手动拼接 SQL 字符串：

| 标签 | 作用 |
|------|------|
| `<if test="条件">` | 条件判断，满足时拼接片段 |
| `<where>` | 自动处理 AND/OR 前缀，避免多余连接词 |
| `<choose>/<when>/<otherwise>` | 多分支选择，类似 Java switch |
| `<set>` | UPDATE 语句中自动处理逗号分隔 |
| `<foreach collection="list" item="item">` | 数组/集合遍历拼接（IN 查询、批量插入） |
| `<sql id="...">` / `<include refid="...">` | SQL 片段定义与引用，复用公共子查询 |

**组合示例**：`<where>` 配合多个 `<if>` 实现查询条件的灵活拼接，避免 WHERE 1=1 的写法。

## 引用来源
- [[../raw/Back-end/Mybatis.md]]

## 关联笔记
- [[mybatis/mybatis-config-overview]] — 动态 SQL 依赖 Mapper XML 的正确注册
- [[mybatis/mybatis-plus-features]] — MP 的 LambdaQueryWrapper 可替代原生动态 SQL 编写

## 待补充/疑问
