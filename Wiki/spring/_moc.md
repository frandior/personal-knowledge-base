---
title: Spring 领域地图
status: ready
moc: true
domain: spring
source:
  - [[../raw/Back-end/Spring.md]]
  - [[../raw/Back-end/Springboot.md]]
  - [[../raw/Back-end/SpringCloud.md]]
tags:
  - moc
  - domain/spring
aliases:
  - Spring 知识索引
  - Spring 领域导航
  - Spring Map of Content
---

## 原子笔记清单

| 笔记 | 核心主题 | 优先级 |
|------|---------|--------|
| [[spring/spring-ioc]] | IoC/DI 容器原理、BeanFactory vs ApplicationContext、Bean 生命周期、循环依赖三级缓存 | P0 |
| [[spring/spring-aop]] | AOP 切面编程、JoinPoint/Pointcut/Advice、JDK 动态代理 vs CGLIB、@Aspect | P0 |
| [[spring/spring-boot-autoconfig]] | @EnableAutoConfiguration、@Conditional 系列、spring.factories SPI | P0 |
| [[spring/spring-cloud-nacos]] | 注册中心、配置中心、临时实例 vs 永久实例、命名空间/Group | P0 |
| [[spring/spring-cloud-feign]] | 声明式 HTTP 客户端、@FeignClient、Ribbon 负载均衡、Sentinel 熔断 | P1 |
| [[spring/spring-cloud-gateway]] | Route/Predicate/Filter 三核心、过滤器链、Gateway vs Zuul | P1 |
| [[spring/spring-cache]] | @Cacheable/@CacheEvict/@CachePut、缓存雪崩/穿透/击穿、Redis/Caffeine | P1 |
| [[spring/spring-transaction]] | @Transactional、7 种传播行为、5 种隔离级别、事务失效场景 | P0 |

## 引用来源

- [[../raw/Back-end/Spring.md]]
- [[../raw/Back-end/Springboot.md]]
- [[../raw/Back-end/SpringCloud.md]]

## 关联领域

- [[../Wiki/java/_moc|Java 领域]]
- [[../Wiki/database/_moc|数据库领域]]

## 待补充/疑问

- Spring Security 认证授权待补充
- Spring Cloud Alibaba 其他组件（Sentinel、Seata）待补充
- Spring Reactor 响应式编程待补充
