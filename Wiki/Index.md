---
title: Wiki 页面索引
status: ready
owners: 个人知识库
source_count: 0
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - index
  - meta
---

## 摘要
Wiki 知识库的统一导航页面。整合分类索引、状态概览、页面列表和关联矩阵，LLM 查询时优先读取本页定位相关页面。

## 关键词 → 原子笔记

| 关键词 | 目标笔记 | 领域 |
|--------|---------|------|
| 线程池, ThreadPoolExecutor, 拒绝策略, execute, submit, 线程池参数, Thread Pool | [[java/thread-pool]] | Java |
| JVM, 内存分配, 堆, 栈, 元空间, GC ROOTs | [[java/jvm-memory]] | Java |
| 数据类型, 基本类型, 引用类型, 包装类, 拆装箱 | [[java/java-data-types]] | Java |
| 集合, ArrayList, HashMap, 红黑树, ConcurrentHashMap | [[java/java-collections]] | Java |
| Stream, 流式编程, filter, map, collect | [[java/java-stream]] | Java |
| IO 流, 字节流, 字符流, NIO, BIO | [[java/java-io]] | Java |
| 多线程, synchronized, ReentrantLock, 线程状态 | [[java/java-thread]] | Java |
| 反射, Class 对象, 动态代理, InvocationHandler | [[java/java-reflection]] | Java |
| IoC, DI, 依赖注入, Bean 生命周期, ApplicationContext | [[spring/spring-ioc]] | Spring |
| AOP, 切面, Pointcut, JoinPoint, 动态代理 | [[spring/spring-aop]] | Spring |
| 自动装配, @EnableAutoConfiguration, @Conditional, SPI | [[spring/spring-boot-autoconfig]] | Spring |
| Nacos, 注册中心, 配置中心, 服务发现 | [[spring/spring-cloud-nacos]] | Spring |
| Feign, 声明式调用, 负载均衡, OpenFeign | [[spring/spring-cloud-feign]] | Spring |
| Gateway, 网关, 路由, 断言, 过滤器 | [[spring/spring-cloud-gateway]] | Spring |
| 缓存, @Cacheable, @CacheEvict, Redis, Caffeine, 缓存穿透, 缓存雪崩, Spring Cache, 缓存注解, 缓存抽象 | [[spring/spring-cache]] | Spring |
| @Transactional, 事务传播, 事务隔离, 事务失效 | [[spring/spring-transaction]] | Spring |
| InnoDB, 存储引擎, 行锁, 事务, MyISAM | [[database/storage-engine]] | 数据库 |
| B+ 树, 聚簇索引, 二级索引, 页存储, 自适应哈希 | [[database/innodb-btree]] | 数据库 |
| MVCC, Undo Log, ReadView, 快照读, 当前读, 多版本并发控制 | [[database/innodb-mvcc]] | 数据库 |
| 索引优化, 最左前缀, 覆盖索引, 索引下推, Explain, 批量插入, 分页优化, 锁升级 | [[database/mysql-index-optimize]] | 数据库 |
| MySQL 运维, mysqld, mysqlbinlog, 备份, 远程连接 | [[database/mysql-ops]] | 数据库 |
| 分库分表, 分片, 雪花算法, 垂直拆分, 水平拆分 | [[database/sharding]] | 数据库 |
| Redis, redis-cli, 数据结构, String, Hash, List, Set, SortedSet, GEO, BitMap, HyperLogLog, key 规范, 缓存 | [[database/redis-basics]] | 数据库 |
| OAuth2, 授权码, PKCE, 刷新令牌, 四种授权模式 | [[architecture/oauth2]] | 架构 |
| JWT, Token, 签名, 无状态认证, Header/Payload | [[architecture/jwt]] | 架构 |
| SSO, 单点登录, CAS, Session 共享 | [[architecture/sso-comparison]] | 架构 |
| Docker, 容器, Dockerfile, 镜像, Docker Compose | [[docker/_moc]] | Docker |
| Elasticsearch, ES, 倒排索引, IK 分词器, Mapping | [[elasticsearch/_moc]] | Elasticsearch |
| RabbitMQ, 消息队列, AMQP, Exchange, Queue | [[message-queue/_moc]] | 消息队列 |
| MyBatis, MyBatis-Plus, BaseMapper, 动态 SQL | [[mybatis/_moc]] | MyBatis |
| 测试, 单元测试, E2E, Vitest, Playwright, 测试金字塔 | [[testing/_moc]] | 测试 |
| Yudao, 若依, BaseMapperX, MapStruct, 代码生成 | [[yudao/_moc]] | Yudao |
| Nginx, nginx 命令, systemd, 开机自启 | [[ops/nginx-basics]] | 运维 |
| PM2, pm2 命令, Node.js 进程管理 | [[ops/pm2-basics]] | 运维 |
| iptables, firewall-cmd, 防火墙, netstat | [[ops/firewall-basics]] | 运维 |
| Crontab, 定时任务, cron, 计划任务 | [[ops/crontab-basics]] | 运维 |
| vim, vi, 编辑器, vim 命令 | [[ops/vim-basics]] | 运维 |
| Linux 文件操作, mkdir, tar, rsync, tail | [[ops/file-operations]] | 运维 |
| nohup, 后台进程, shell 脚本, shebang | [[ops/process-management]] | 运维 |
| Obsidian, Obsidian 环境搭建, Obsidian 插件, Web Clipper, Obsidian Web Clipper, Obsidian setup | [[obsidian/obsidian-basics]] | Obsidian |

## 领域入口（MOC 导航）
- [[java/_moc|Java 领域]]
- [[spring/_moc|Spring 领域]]
- [[database/_moc|数据库领域]]
- [[architecture/_moc|架构领域]]
- [[docker/_moc|Docker 领域]]
- [[elasticsearch/_moc|Elasticsearch 领域]]
- [[message-queue/_moc|消息队列领域]]
- [[mybatis/_moc|MyBatis 领域]]
- [[testing/_moc|测试领域]]
- [[yudao/_moc|Yudao 领域]]
- [[ops/_moc|运维工具领域]]
- [[obsidian/_moc|Obsidian 领域]]

## 页面清单

| 页面 | 说明 |
|------|------|
| [[Index]] | 本页 — 统一导航索引 |
| [[log]] | 操作日志 — 追加式时间线记录 |
| [[../Raw/Index]] | Raw 素材索引 — 全部素材摄入状态与优先级 |

## 孤立页面检查
- 无孤立页面

## 查询流程

```mermaid
graph TD
    A[用户查询] --> B{Index 关键词匹配}
    B -->|精确命中 1 个| C[直读原子笔记]
    B -->|命中多个| D[综合多笔记]
    B -->|命中 MOC| E[读 MOC 判断下钻]
    B -->|未命中| F[回退搜 Raw/ 素材]
    C --> G[引用来源标注 → 回答]
    D --> G
    E --> H[下钻具体原子笔记]
    H --> G
    F --> I[建议从 Raw/ 摄入]
```

## 页面状态总览

```dataview
TABLE title, status, file.tags AS tags
FROM "Wiki"
WHERE status != "废弃" AND file.name != "_template"
SORT status ASC
```

## 引用来源
- 汇总自 Wiki 目录下全部原子笔记和 MOC
- Raw 素材索引：[[../Raw/Index]]

## 关联页面
- [[log]]
- [[../Raw/Index]]

## 待补充/疑问
- 前端技术（Vue3/TS/Vite 等）Wiki 页待创建（详见 [[../Raw/Index]] 摄入优先级）
- 项目管理、工具链页面待创建（详见 [[../Raw/Index]]）
- 基础理论（网络/算法/OOP）Wiki 页待创建
