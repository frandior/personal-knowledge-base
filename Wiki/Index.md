---
title: Wiki 页面索引
aliases:
  - Index
  - 首页
  - 索引页
  - 关键词索引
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
| 网络, OSI, TCP, UDP, 三次握手, 四次挥手, DNS, 浏览器缓存, 强缓存, 协商缓存, Network | [[base/network]] | 基础理论 |
| 算法, 时间复杂度, 空间复杂度, 大O表示法, Big O, Algorithm | [[base/algorithms]] | 基础理论 |
| OOP, 面向对象, 封装继承多态, static, abstract, interface, 内部类, 重载, 重写 | [[java/java-oop]] | Java |
| IDEA, IntelliJ, IDE 配置, IDEA 快捷键, IDEA 插件 | [[tools/intellij]] | 开发工具 |
| Git, 版本控制, 分支, merge, worktree, stash | [[tools/git]] | 开发工具 |
| Claude Code, Claude CLI, Claude 命令行, Claude Code 配置 | [[tools/claude-code]] | 开发工具 |
| Vue3, Composition API, 组合式 API, ref, reactive, Pinia, defineModel, v-model | [[frontend/vue3]] | 前端 |
| TS, TypeScript, 类型体操, 泛型, Utility Types, 实用类型 | [[frontend/typescript]] | 前端 |
| Vite, 构建工具, 打包优化, Vite 插件, Vite 配置 | [[frontend/vite]] | 前端 |
| 正则, Regex, RegExp, 正则表达式, 表单校验 | [[base/regex]] | 基础理论 |
| MacOS, macOS, Mac 快捷键, Mac 键盘, Apple 键盘符号 | [[tools/macos]] | 开发工具 |
| Zettelkasten, 卡片盒笔记法, 原子笔记, 笔记标准化 | [[obsidian/zettelkasten]] | Obsidian |
| SSD, 规范驱动开发, spec-driven development, AI 开发工作流 | [[project-management/ssd]] | 项目管理 |
| PRD, 产品需求文档, ToB PRD, 需求文档模板, 权限体系, 埋点方案 | [[project-management/prd-template]] | 项目管理 |
| ES6, 防抖, 节流, 柯里化, WebSocket, SSE, Set, reduce | [[frontend/es6]] | 前端 |
| HTML, CSS, Grid, Canvas, SVG, 层叠上下文, 响应式图片 | [[frontend/html-css]] | 前端 |
| Scss, Sass, SCSS, CSS 预处理器, @use, @forward, @mixin | [[frontend/scss]] | 前端 |
| Browser, 浏览器, 渲染流程, Cookie, 关键渲染路径 | [[frontend/browser]] | 前端 |
| 编码规范, 命名规范, ESLint, Stylelint, Commitlint, 前端工程化 | [[frontend/coding-standards]] | 前端 |
| Weapp, 小程序, 微信小程序, 分包, 预加载, 性能优化 | [[frontend/weapp]] | 前端 |
| Uni-app, uniapp, 跨端, 跨平台 | [[frontend/uni-app]] | 前端 |
| Vue 插件, 富文本, ECharts, 拖拽, 截图, 二维码 | [[frontend/vue-plugins]] | 前端 |

## 领域入口（MOC 导航）
- [[java/_moc|Java 领域]]
- [[spring/_moc|Spring 领域]]
- [[database/_moc|数据库领域]]
- [[architecture/_moc|架构领域]]
- [[base/_moc|基础理论领域]]
- [[frontend/_moc|前端技术领域]]
- [[tools/_moc|开发工具领域]]
- [[docker/_moc|Docker 领域]]
- [[elasticsearch/_moc|Elasticsearch 领域]]
- [[message-queue/_moc|消息队列领域]]
- [[mybatis/_moc|MyBatis 领域]]
- [[testing/_moc|测试领域]]
- [[yudao/_moc|Yudao 领域]]
- [[ops/_moc|运维工具领域]]
- [[obsidian/_moc|Obsidian 领域]]
- [[project-management/_moc|项目管理领域]]

## 页面清单

| 页面 | 说明 |
|------|------|
| [[Index]] | 本页 — 统一导航索引 |
| [[log]] | 操作日志 — 追加式时间线记录 |
| [[../Raw/Index]] | Raw 素材索引 — 全部素材摄入状态与优先级 |
| [[base/_moc]] | 基础理论领域入口 — 网络、算法 |
| [[base/network]] | 计算机网络基础：OSI 七层、TCP/UDP、DNS、浏览器缓存 |
| [[base/algorithms]] | 算法基础：时间/空间复杂度、大O表示法 |
| [[java/java-oop]] | Java 面向对象：封装继承多态、接口演进、内部类 |
| [[tools/_moc]] | 开发工具领域入口 — IDE、版本控制 |
| [[tools/intellij]] | IntelliJ IDEA：快捷键、配置、插件、Debug |
| [[tools/git]] | Git 版本控制：分支管理、远程仓库、Worktree |
| [[tools/claude-code]] | Claude Code CLI：安装配置、会话命令、MCP |
| [[frontend/_moc]] | 前端技术领域入口 — Vue3、TypeScript、Vite |
| [[frontend/vue3]] | Vue3 组合式 API：响应式、组件通信、Pinia |
| [[frontend/typescript]] | TypeScript 类型系统：泛型、Utility Types |
| [[frontend/vite]] | Vite 构建工具：环境变量、插件钩子、构建优化 |
| [[frontend/es6]] | ES6+ 核心：Set/Reduce/Flat、防抖节流、WebSocket |
| [[frontend/html-css]] | HTML & CSS：Grid 布局、Canvas vs SVG、层叠上下文 |
| [[frontend/scss]] | SCSS 预处理器：@use/@forward、@mixin/@include |
| [[frontend/browser]] | 浏览器原理：Cookie、7 阶段渲染路径 |
| [[frontend/coding-standards]] | 前端编码规范：ESLint 9/antfu、Stylelint、Commitlint |
| [[frontend/weapp]] | 微信小程序：分包策略、性能优化 |
| [[frontend/uni-app]] | Uni-app 跨端开发：$attrs 差异处理 |
| [[frontend/vue-plugins]] | Vue3 常用插件速查：富文本/图表/拖拽/截图 |
| [[base/regex]] | 正则表达式速查：常用校验正则、核心语法 |
| [[tools/macos]] | macOS 键盘符号：修饰键、编辑键、常用组合键 |
| [[obsidian/zettelkasten]] | 原子笔记法（Zettelkasten）：标准化知识管理方法论 |
| [[project-management/_moc]] | 项目管理领域入口 — SSD、PRD 模板 |
| [[project-management/ssd]] | 规范驱动开发：spec → plan → task → code |
| [[project-management/prd-template]] | ToB PRD 标准模板：14 章节、权限体系、埋点 |
| [[docker/_moc]] | Docker 领域入口 — 命令、Dockerfile、Compose、网络、存储卷 |
| [[docker/docker-command]] | Docker 常用命令速查 |
| [[docker/dockerfile]] | Dockerfile 指令与多阶段构建 |
| [[docker/docker-compose]] | Docker Compose 服务编排 |
| [[docker/docker-network]] | Docker 网络模式：bridge/host/overlay |
| [[docker/docker-volume]] | Docker 数据卷与持久化 |
| [[elasticsearch/_moc]] | Elasticsearch 领域入口 — 倒排索引、DSL、分词、集群 |
| [[elasticsearch/es-core-concept]] | ES 核心概念：索引/文档/分片/副本 |
| [[elasticsearch/es-inverted-index]] | 倒排索引原理与结构 |
| [[elasticsearch/es-mapping]] | Mapping 映射与字段类型 |
| [[elasticsearch/es-dsl]] | Query DSL 查询语法 |
| [[elasticsearch/es-ik]] | IK 分词器安装与配置 |
| [[elasticsearch/es-docker]] | ES + Kibana Docker 部署 |
| [[message-queue/_moc]] | 消息队列领域入口 — RabbitMQ 核心概念与工作模式 |
| [[message-queue/rabbitmq-core-concepts]] | RabbitMQ 核心概念：Exchange/Queue/Binding |
| [[message-queue/rabbitmq-work-modes]] | 五种工作模式：简单/工作/发布订阅/路由/主题 |
| [[message-queue/rabbitmq-spring-boot]] | Spring Boot 集成 RabbitMQ |
| [[mybatis/_moc]] | MyBatis 领域入口 — 配置、动态 SQL、MyBatis-Plus |
| [[mybatis/mybatis-config-overview]] | MyBatis 配置概览与核心组件 |
| [[mybatis/mybatis-dynamic-sql]] | 动态 SQL：if/where/foreach/sql片段 |
| [[mybatis/mybatis-plus-features]] | MyBatis-Plus 核心功能：BaseMapper/分页/条件构造器 |
| [[testing/_moc]] | 测试领域入口 — 测试金字塔、Vitest、Cypress、Playwright |
| [[testing/test-pyramid]] | 测试金字塔：单元/集成/E2E 分层策略 |
| [[testing/vitest]] | Vitest：Vite 原生单元测试框架 |
| [[testing/cypress]] | Cypress：E2E 测试框架 |
| [[testing/playwright]] | Playwright：微软跨浏览器 E2E 测试 |
| [[yudao/_moc]] | Yudao 领域入口 — BaseMapperX、MapStruct、模块结构 |
| [[yudao/yudao-basemapperx]] | BaseMapperX：增强版 MyBatis-Plus BaseMapper |
| [[yudao/yudao-mapstruct]] | MapStruct：Java Bean 映射与代码生成 |
| [[yudao/yudao-module]] | Yudao 微服务模块结构与职责 |
| [[yudao/yudao-security]] | Yudao 安全框架：Spring Security + Token |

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
