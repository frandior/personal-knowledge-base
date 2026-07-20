# Yudao Cloud 开发笔记

---

## BaseMapperX 与 BaseMapper 的区别

### 概述

| 项目            | 来源                                                                  | 说明                           |
| ------------- | ------------------------------------------------------------------- | ---------------------------- |
| `BaseMapper`  | MyBatis-Plus (`com.baomidou.mybatisplus.core.mapper.BaseMapper`)    | MP 原生接口，提供基础 CRUD            |
| `BaseMapperX` | 项目扩展 (`cn.iocoder.yudao.framework.mybatis.core.mapper.BaseMapperX`) | 在 MP 基础上增强，融合 Join 能力 + 项目规范 |

### 继承链差异

```
BaseMapperX<T>
  ├── extends MPJBaseMapper<T>   ← 来自 mybatis-plus-join，提供连表 Join 能力
  └── (间接拥有 BaseMapper<T>)   ← MPJBaseMapper 本身继承了 BaseMapper
```

所以 `BaseMapperX` = **BaseMapper + MPJBaseMapper + 自定义扩展**

### 功能对比

| 能力 | BaseMapper (原生) | BaseMapperX (扩展) |
|------|-------------------|-------------------|
| **基础 CRUD** | insert / delete / update / selectById / selectList / selectPage | 全部继承 |
| **多表 Join** | 不支持（需手写 XML） | 继承 MPJBaseMapper，支持 `selectJoinPage` / `selectJoinList` |
| **分页返回类型** | `IPage<T>`（MP 专有类型） | 统一返回项目 `PageResult<T>` |
| **不分页模式** | 不支持 | `pageSize = PAGE_SIZE_NONE` 时自动切换全量查询 |
| **便捷单条查询** | 需手动构建 Wrapper | `selectOne(field, value)` / `selectOne(f1,v1, f2,v2)` / `selectOne(f1,v1, f2,v2, f3,v3)` |
| **锁查询** | 需手写 `.last("FOR UPDATE")` | `selectOneForUpdate(field, value)` 直接使用 |
| **安全首条查询** | 无（`selectOne` 多条会报错） | `selectFirstOne(field, value)` 取第一条，不抛异常 |
| **批量插入** | 无 | `insertBatch(entities)` / `insertBatch(entities, size)`，SQL Server 自动降级为逐条插入 |
| **批量更新** | 无 | `updateBatch(entities)` / `updateBatch(entities, size)` |
| **批量删除** | 无 | `deleteBatch(field, values)`，values 为空时直接返回 0 |
| **空集合保护** | 无（查所有） | `selectList(field, values)` 当 values 为空返回空列表，不查数据库 |
| **join 分页** | 不支持 | `selectJoinPage(pageParam, clazz, lambdaWrapper)` |

### 源码位置

- `BaseMapperX`: `yudao-framework/yudao-spring-boot-starter-mybatis/src/main/java/cn/iocoder/yudao/framework/mybatis/core/mapper/BaseMapperX.java`
- `BaseMapper`: `com.baomidou.mybatisplus.core.mapper.BaseMapper`（外部依赖 jar）

### 使用建议

- 项目中**所有子模块的 Mapper 都应 extends `BaseMapperX`**，不要直接 extends `BaseMapper`
- 这样才能拿到 `PageResult` 分页、`selectJoinPage` 连表查询、`selectOneForUpdate` 行锁等能力
- 例如 `CrmClueMapper extends BaseMapperX<CrmClueDO>`，直接调用 `selectJoinPage()` 处理后端分页 + 数据权限连表查询


## mapstruct

yudao-module-xxx 修改convert之后需要,重新编译：
* 选中 yudao-module-xxx
* Build ->Build Module ‘yudao-module-xxx’

## 非 cn.iocoder.yudao.module.* 包名的注册

```java
// ydao-server/**/YudaoServerApplication.java
@SpringBootApplication(scanBasePackages = {"${yudao.info.base-package}.server", "${yudao.info.base-package}.module","xxx.xxx.xxx"},
```

## 新建模块

1. File -> new -> module

## 免登陆配置

*   application.yaml


```java
yudao:
    security:
        permit-all_urls:
            - /admin-ui/**
```

*  注解
```java
@permitAll
```


## 校验登录

*  注解
```java
@PreAuthenticated
```

## 自定义规则

* 抽象类 AuthorizeRequestsCustomizer

## 三方登录依赖

JustAuth