---
title: Spring IoC/DI 容器
aliases:
  - 控制反转
  - 依赖注入
  - IoC Container
  - DI
  - Bean 生命周期
  - ApplicationContext
  - BeanFactory
status: ready
source: [[../raw/Back-end/Spring.md]]
tags:
  - domain/spring
  - concept/ioc
---
## 核心内容

### IoC 容器两大接口

- **BeanFactory**：基础容器，延迟加载，适合资源受限环境
- **ApplicationContext**：继承 BeanFactory，预加载单例 Bean，提供 AOP/国际化/事件发布等高级功能

### Bean 生命周期（5 步）

1. 实例化 Bean（构造方法或工厂方法）
2. 属性赋值（DI 注入）
3. 初始化（@PostConstruct / init-method）
4. 使用 Bean
5. 销毁（@PreDestroy / destroy-method）

### 依赖注入方式

- **setter 注入**：`<property>` 或 `@Autowired` 字段注入
- **构造器注入**：`<constructor-arg>` 或构造方法参数注入，推荐方式
- **注解注入**：`@Resource`（按名称）、`@Autowired` + `@Qualifier`（按类型+名称）

### 循环依赖三级缓存

- 一级缓存 `singletonObjects`：存储完整初始化的 Bean
- 二级缓存 `earlySingletonObjects`：存储早期暴露的半成品 Bean 引用
- 三级缓存 `singletonFactories`：存储生成 AOP 代理的工厂
- **解决原理**：A 依赖 B 且 B 依赖 A 时，Spring 在 A 未完全初始化时将早期引用放入二级缓存，使 B 能先完成注入，再回调完成 A 的初始化

## 引用来源

- [[../raw/Back-end/Spring.md]]

## 关联笔记
- [[spring/spring-aop]] — AOP 基于 IoC 容器实现动态代理
- [[spring/spring-transaction]] — 事务管理依赖 IoC 的 AOP 机制

## 待补充/疑问

- 构造器注入的循环依赖无法通过三级缓存解决，需手动调整设计
