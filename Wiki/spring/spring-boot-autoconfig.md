---
title: Spring Boot 自动装配原理
aliases:
  - 自动装配
  - Auto Configuration
  - 条件注解
  - EnableAutoConfiguration
  - Spring Boot 自动配置
  - 配置优先级
  - 配置属性覆盖
status: ready
source: [[../raw/Back-end/Springboot.md]]
tags:
  - domain/spring
  - concept/autoconfig
---

## 核心内容

**@EnableAutoConfiguration 原理：**
- 由 `@SpringBootApplication` 组合注解引入，等价于 `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`
- 通过 `@Import(AutoConfigurationImportSelector.class)` 加载候选配置
- `selectImports()` 方法扫描 `META-INF/spring.factories` 文件

**@Conditional 条件注解系列：**
- `@ConditionalOnClass` / `@ConditionalOnMissingClass`：classpath 类存在性
- `@ConditionalOnBean` / `@ConditionalOnMissingBean`：容器 Bean 存在性
- `@ConditionalOnProperty`：配置文件属性
- 多个条件叠加为逻辑与关系

**spring.factories SPI 加载机制：**
- 文件路径：`META-INF/spring.factories`
- 键名：`org.springframework.boot.autoconfigure.EnableAutoConfiguration`
- Spring Boot 3.0+ 改用 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`

**配置属性优先级（从高到低）：**
命令行参数 → jar 包外 `config/application.yaml` → jar 包外 `application.yaml` → jar 包内 `config/` → jar 包内根目录

## 引用来源
- [[../raw/Back-end/Springboot.md]]

## 关联笔记
- [[spring/spring-ioc]] — 自动装配依赖于 IoC 容器的 Bean 注册能力
- [[spring/spring-cloud-nacos]] — Nacos 配置中心与本地配置的覆盖关系

## 待补充/疑问
- Spring Boot 3.0+ 自动配置新机制的具体变化细节
