---
title: Yudao Cloud 开发笔记
status: ready
owners: 个人知识库
source_count: 2
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - backend
  - framework
---

## 摘要
Yudao Cloud 微服务开发框架的定制增强和常见开发约定，包含 BaseMapperX 扩展、MapStruct 编译、自定义包名扫描配置。

## 核心内容

### BaseMapperX vs BaseMapper
`BaseMapperX` = MyBatis-Plus `BaseMapper` + `MPJBaseMapper`（连表 Join）+ 项目自定义增强

关键扩展功能：
- **连表分页**：`selectJoinPage(pageParam, clazz, lambdaWrapper)`，连表查询 + 分页同时支持数据权限
- **安全查询**：`selectFirstOne()` 取第一条不抛异常，`selectOneForUpdate()` 行锁查询
- **批量操作**：`insertBatch()` / `updateBatch()` / `deleteBatch()`，SQL Server 自动降级
- **空值保护**：`selectList(field, values)` values 为空时返回空列表而非查全表

### MapStruct 重新编译
修改 `yudao-module-xxx` 模块下的 Convert 映射类后，需要：
1. 选中 `yudao-module-xxx` 模块
2. Build → Build Module 'yudao-module-xxx'

### 非框架包名的 Bean 注册
若业务代码不在 `cn.iocoder.yudao.module.*` 包名下，需在启动类中扩展扫描包：
```java
@SpringBootApplication(scanBasePackages = {
    "${yudao.info.base-package}.server",
    "${yudao.info.base-package}.module",
    "xxx.xxx.xxx"  // 自定义包名
})
```

### 安全配置
- **免登陆 URL**：`yudao.security.permit-all_urls` 配置白名单，或使用 `@PermitAll` 注解
- **登录校验**：`@PreAuthenticated` 注解标记需认证接口
- **自定义规则**：扩展抽象类 `AuthorizeRequestsCustomizer`
- **三方登录**：集成 JustAuth 组件

> 详见 [[../raw/Back-end/yudao.md]]

## 引用来源
- [[../raw/Back-end/Yudao Cloud.md]]
- [[../raw/Back-end/yudao.md]]

## 关联页面
- [[mybatis]]
- [[spring]]

## 待补充/疑问
- Yudao Cloud 完整模块结构和启动流程
- 数据权限、多租户的设计原理
