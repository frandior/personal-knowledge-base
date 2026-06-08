---
title: 实体定义与数据模型
status: draft
owners: 个人知识库
source_count: 2
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - backend
  - data-model
---

## 摘要
Spring Boot 项目标准分层架构和实体类设计规范，涵盖包结构约定、MyBatis-Plus 字段映射、MyBatis 多表映射关系。

## 核心内容

### 标准包结构
```
com.hd
├── controller/    # 请求处理层（REST API）
├── service/       # 业务逻辑层（接口 + impl 实现）
├── mapper/        # 数据访问层（MyBatis Mapper 接口）
├── domain/        # 实体类（DO/DTO/VO）
├── config/        # 配置类
└── utils/         # 工具类
```

### MyBatis-Plus 字段映射注解
| 注解 | 作用 | 示例 |
|------|------|------|
| `@TableName("tb_user")` | 表名映射 | 指定数据库表名 |
| `@TableId(type = IdType.AUTO)` | 主键策略 | AUTO/ASSIGN_ID(雪花)/ASSIGN_UUID |
| `@TableField("field_name")` | 字段名映射 | 指定数据库列名 |
| `@TableField(exist = false)` | 非数据库字段 | 业务扩展字段 |
| `@TableLogic(value="0",delval="1")` | 逻辑删除标记 | 0未删除/1已删除 |
| `@Version` | 乐观锁版本号 | 更新时自动+1 |

### MyBatis 多表映射关系
| 关系 | XML 标签 | 注解 |
|------|---------|------|
| 一对一 | `<association>` | `@One` |
| 一对多 | `<collection>` | `@Many` |
| 多对多 | `<collection>` + 中间表 | `@Many` + 中间表查询 |

> 示例：订单（Order）对应用户（User）是一对一，用户对应多个订单是一对多。

## 引用来源
- [[../raw/Back-end/Mybatis.md]]
- [[../raw/Back-end/Springboot.md]]

## 关联页面
- [[mybatis]]
- [[spring]]

## 待补充/疑问
- DTO/VO/DO 分层转换规范（MapStruct）
- 通用字段设计（createTime/updateTime/createBy 等）
