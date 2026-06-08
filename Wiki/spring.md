---
title: Spring Ecosystem
status: ready
owners: 个人知识库
source_count: 3
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - backend
  - spring
---

## 摘要
Spring 全家桶的核心知识汇总，包含 Spring Framework、Spring Boot 和 Spring Cloud 三个层次的关键概念与实践。

## 核心内容

### Spring Framework（IoC + AOP ）
- **IoC 容器**：通过 Bean 工厂管理对象生命周期，默认单例
- **DI 注入方式**：set 方法注入（property）、构造方法注入（constructor-arg）、注解注入（@Autowired）
- **AOP**：面向切面编程，动态代理实现。切点表达式 `execution(修饰符 返回值 包名.类名.方法名(参数))`
- **事务控制**：声明式事务 `@Transactional`，事务传播行为默认 REQUIRED

### Spring Boot（简化配置）
- **自动装配**：`@SpringBootApplication` = `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`
- **配置优先级**：命令行参数 > jar包外配置 > jar包内配置
- **多环境切换**：`spring.profiles.active` 配合 `application-{profile}.yaml`
- **热部署**：引入 devtools 依赖即可

### Spring Cloud（微服务）
- **服务发现**：Nacos 作为注册中心和配置中心
- **远程调用**：RestTemplate（基础）→ Feign（声明式，推荐）
- **负载均衡**：Ribbon（默认轮询），NacosRule 支持同集群优先
- **服务网关**：Gateway，路由断言+过滤器链
- **配置热更新**：`@ConfigurationProperties` + `@RefreshScope`（需要 Nacos Config）

### 缓存策略
| 方案 | 适用场景 |
|------|---------|
| Spring Cache 默认 | 简单缓存（ConcurrentHashMap） |
| Ehcache | 单机缓存，磁盘持久化 |
| Redis | 分布式缓存 |
| JetCache | 本地+远程两级缓存，支持编程式和注解式 |

## 引用来源
- [[../raw/Back-end/Spring.md]]
- [[../raw/Back-end/Springboot.md]]
- [[../raw/Back-end/SpringCloud.md]]

## 关联页面
- [[java-core]]
- [[database]]
- [[message-queue]]
- [[testing]]

## 待补充/疑问
- Spring Security 认证授权待补充
- Spring Cloud Alibaba 其他组件（Sentinel、Seata）待补充
