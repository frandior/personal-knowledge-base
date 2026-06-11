---
title: Spring AOP 切面编程
status: ready
source: [[../raw/Back-end/Spring.md]]
tags:
  - domain/spring
  - concept/aop
aliases:
  - 面向切面编程
  - Aspect Oriented Programming
  - 动态代理
  - AOP
---

## 核心内容

### 核心概念

- **JoinPoint（连接点）**：被拦截的方法
- **Pointcut（切入点）**：实际被增强的方法集合，由切点表达式定义
- **Advice（通知/增强）**：拦截后执行的方法，包括 before、after、around、throwing 等类型
- **Aspect（切面）**：Pointcut + Advice 的组合体
- **Weaving（织入）**：将切面应用到目标对象创建代理对象的过程

### 代理机制

- **JDK 动态代理**：目标类必须实现接口，基于 `Proxy.newProxyInstance` 反射生成代理对象
- **CGLIB**：目标类无需接口，基于字节码增强生成子类代理
- Spring AOP 默认策略：目标类实现接口则用 JDK 动态代理，否则用 CGLIB

### @Aspect 注解使用

- `@Aspect` 声明切面类
- `@Before/@After/@Around/@AfterReturning/@AfterThrowing` 定义通知类型
- `@Pointcut` 统一切点表达式，格式：`execution(修饰符 返回值 包名.类名.方法名(参数))`
- XML 中需配置 `<aop:aspectj-autoproxy/>` 启用注解 AOP

## 引用来源

- [[../raw/Back-end/Spring.md]]

## 关联笔记

- [[spring/spring-ioc]]
- [[spring/spring-transaction]]

## 待补充/疑问

- 同一切面内多个 Advice 的执行顺序问题
- `@DeclareParents` 引入增强的使用场景
