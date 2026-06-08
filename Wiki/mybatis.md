---
title: MyBatis & MyBatis-Plus
status: draft
owners: 个人知识库
source_count: 2
last_reviewed: 2026-06-08
sensitivity: internal
---

## 摘要
MyBatis 是半自动 ORM 框架，MyBatis-Plus（MP）在其基础上增强，支持无 SQL 的 CRUD 操作。本文涵盖配置、动态 SQL、分页、条件查询、代码生成等核心功能。

## 核心内容

### MyBatis 配置要点
- 核心配置文件 `mybatis-config.xml`：数据源、别名、映射文件注册
- Mapper 代理：接口与 XML 文件必须**同名同包**（资源目录需层级一致）
- 参数传递方式：散装参数（`@Param`）、实体类封装、Map 集合

### 动态 SQL
| 标签 | 作用 |
|------|------|
| `<if>` | 条件判断 |
| `<where>` | 自动处理 AND/OR 前缀 |
| `<choose>/<when>/<otherwise>` | 多分支选择 |
| `<set>` | UPDATE 自动处理逗号 |
| `<foreach>` | 数组/集合拼接 |
| `<sql>/<include>` | SQL 片段复用 |

### MyBatis-Plus 增强能力
- **标准 CRUD**：继承 `BaseMapper<T>` 即可获得 insert/delete/update/select 方法
- **LambdaQueryWrapper**：类型安全的条件构建，避免字段名字符串硬编码
- **分页**：配置 `PaginationInnerInterceptor` 拦截器后直接用 `IPage`
- **逻辑删除**：`@TableLogic` 注解或全局配置，DELETE 自动转为 UPDATE
- **乐观锁**：`@Version` 注解，UPDATE 时自动 CAS 校验

### Yudao Cloud 扩展：BaseMapperX
`BaseMapperX` = MyBatis-Plus `BaseMapper` + `MPJBaseMapper`（连表 Join）+ 项目自定义增强
- `selectJoinPage()`：连表查询 + 分页
- `selectOneForUpdate()`：行锁查询
- `insertBatch()`：批量插入（SQL Server 自动降级）
- 空集合保护：values 为空时返回空列表，不查数据库

## 引用来源
- [[../raw/Back-end/Mybatis.md]]
- [[../raw/Back-end/Yudao Cloud.md]]

## 关联页面
- [[spring]]
- [[database]]

## 待补充/疑问
- MyBatis 插件机制（PageHelper 等）可独立成页
- MyBatis-Plus 代码生成器（AutoGenerator）使用说明
