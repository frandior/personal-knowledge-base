---
title: BaseMapperX 扩展
status: ready
aliases:
  - BaseMapperX
  - basemapperx
  - MPJBaseMapper
  - 连表分页
  - 批量操作
source:
  - ../raw/Back-end/Yudao Cloud.md
tags:
  - domain/yudao
  - concept/mybatis
  - concept/database
---

## 核心内容

### 继承关系
`BaseMapperX` = MyBatis-Plus `BaseMapper` + `MPJBaseMapper`（连表）+ 项目自定义增强

### 关键扩展

| 功能 | 方法 | 说明 |
|------|------|------|
| 连表分页 | `selectJoinPage()` | 连表 + 分页 + 数据权限 |
| 安全查询 | `selectFirstOne()` | 取第一条不抛异常 |
| 安全查询 | `selectOneForUpdate()` | 行锁查询 |
| 批量操作 | `insertBatch()` / `updateBatch()` / `deleteBatch()` | SQL Server 自动降级 |
| 空值保护 | `selectList(field, values)` | values 为空返回空列表 |

## 引用来源
- [[../raw/Back-end/Yudao Cloud.md]]

## 关联笔记
- [[yudao/yudao-module]]
- [[yudao/yudao-security]]
- [[mybatis/_moc|MyBatis 领域]]

## 待补充/疑问
- 自定义增强的源码实现
- 连表 Join 分页的数据权限注入
