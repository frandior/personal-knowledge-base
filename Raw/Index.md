---
title: Raw 素材索引
status: ready
source_count: 42
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - index
  - meta
  - raw
---

## 摘要
Raw/ 目录下全部原始素材的索引。标注每个文件的摄入状态（已摄入 → 对应 Wiki 页面 / 未摄入 → 建议目标），供 Agent 在 Query 回退搜索和 Ingest 计划时使用。

## 素材清单

### 🟢 Back-end（后端技术）

| 文件 | 一句话描述 | 摄入状态 | Wiki 目标                       |
|------|-----------|---------|----------|
| [[Java]] | Java 基础：JVM/数据类型/集合/IO/多线程/反射 | ✅ 已摄入 | [[java-core]]                 |
| [[Spring]] | Spring 框架：IoC/AOP/MVC/事务 | ✅ 已摄入 | [[spring]]                    |
| [[Springboot]] | Spring Boot 自动装配/Starter/配置 | ✅ 已摄入 | [[spring]]                    |
| [[SpringCloud]] | 微服务组件：Nacos/Gateway/Feign/Sentinel | ✅ 已摄入 | [[spring]] + [[architecture]] |
| [[SQL]] | MySQL：CRUD/索引/InnoDB/分库分表 | ✅ 已摄入 | [[database]]                  |
| [[Mybatis]] | MyBatis/MyBatis-Plus：XML映射/分页/BaseMapper | ✅ 已摄入 | [[mybatis]]                   |
| [[RabbitMQ]] | 消息队列：五种工作模式/Spring集成 | ✅ 已摄入 | [[message-queue]]             |
| [[Docker]] | 容器技术：命令/数据卷/Dockerfile/Compose | ✅ 已摄入 | [[docker]]                    |
| [[Elasticsearch]] | 全文搜索：倒排索引/Mapping/IK分词器 | ✅ 已摄入 | [[elasticsearch]]             |
| [[Yudao Cloud]] | Yudao Cloud 基础：BaseMapperX/MapStruct | ✅ 已摄入 | [[Yudao Cloud]]               |
| [[Yudao Cloud]] | Yudao Cloud 进阶：微服务模块/Feign/RPC | ✅ 已摄入 | [[Yudao Cloud]]               |
| [[Architecture Design]] | 架构设计：OAuth2/JWT/SSO/分布式事务 | ✅ 已摄入 | [[architecture]]              |
| [[Intellij]] | IntelliJ IDEA 配置与快捷键 | ❌ 未摄入 |                               |

### 🟡 Front-end（前端技术）

| 文件 | 一句话描述 | 摄入状态 | Wiki 目标 |
|------|-----------|---------|----------|
| [[Vue3]] | Vue3 组合式 API：ref/reactive/watch/computed | ❌ 未摄入 | 建议新建 `vue3` |
| [[TS]] | TypeScript 类型系统与工程实践 | ❌ 未摄入 | 建议新建 `typescript` |
| [[Vite]] | Vite 构建工具：配置/插件/优化 | ❌ 未摄入 | 建议新建 `vite` 或并入 `vue3` |
| [[ES6]] | ES6+ 新特性：箭头函数/解构/Promise/模块化 | ❌ 未摄入 | 建议新建 `es6` |
| [[HTML&CSS]] | HTML5/CSS3 布局与样式 | ❌ 未摄入 | 建议新建 `html-css` |
| [[JS Fun]] | JavaScript 函数式编程技巧 | ❌ 未摄入 | 建议并入 `es6` |
| [[Scss]] | SCSS 预处理器：变量/嵌套/Mixin | ❌ 未摄入 | 建议并入 `html-css` |
| [[Eslint9]] | ESLint 9 扁平配置 | ❌ 未摄入 | 建议并入 `typescript` |
| [[Coding Standards]] | 前端编码规范 | ❌ 未摄入 | 建议并入对应的技术页面 |
| [[Design Patterns]] | 前端设计模式 | ❌ 未摄入 | 建议新建 `frontend-patterns` |
| [[Browser]] | 浏览器原理：渲染/事件循环/存储 | ❌ 未摄入 | 建议新建 `browser` |
| [[Vue Plugin]] | Vue 插件开发 | ❌ 未摄入 | 建议并入 `vue3` |
| [[Uni-app]] | Uni-app 跨端开发 | ❌ 未摄入 | 建议新建 `uni-app` |
| [[Weapp]] | 微信小程序开发 | ❌ 未摄入 | 建议新建 `weapp` |
| [[Tests]] | 前端测试工具链：Vitest → Cypress → Playwright | ✅ 已摄入 | [[../Wiki/testing]] |

### 🔵 Base（基础理论）

| 文件 | 一句话描述 | 摄入状态 | Wiki 目标            |
|------|-----------|---------|----------|
| [[Network]] | 计算机网络：OSI七层/TCP/UDP/HTTP/DNS | ❌ 未摄入 | 建议新建 `network`     |
| [[算法]] | 算法基础：时间/空间复杂度/排序/搜索 | ❌ 未摄入 | 建议新建 `algorithms`  |
| [[面向对象]] | OOP 核心：封装/继承/多态/设计原则 | ❌ 未摄入 | 建议补充 [[java-core]] |
| [[正则]] | 正则表达式语法与常用模式 | ❌ 未摄入 |                    |

### 🟣 Utils（工具链）

| 文件                       | 一句话描述                                | 摄入状态  | Wiki 目标              |
| ------------------------ | ------------------------------------ | ----- | -------------------- |
| [[Git]]                  | Git 版本控制：分支/合并/回滚/工作流                | ❌ 未摄入 | 建议新建 `git`           |
| [[MacOS]]                | macOS 开发环境配置与技巧                      | ❌ 未摄入 | 建议新建 `macos`         |
| [[Claude Code]]          | Claude Code CLI 使用指南                 | ❌ 未摄入 | 建议新建 `claude-code`   |
| [[Nexus]]                | Nexus 私有仓库搭建与使用                      | ❌ 未摄入 |                      |
| [[运维工具]]                 | 运维工具链：Nginx/PM2/防火墙/Crontab/Vim/文件操作 | ✅ 已摄入 | [[../Wiki/ops/_moc]] |
| [[Zettelkasten （原子笔记法）]] | Zettelkasten 笔记方法论                   | ❌ 未摄入 |                      |

### 🟠 Project Management（项目管理）

| 文件 | 一句话描述 | 摄入状态 | Wiki 目标 |
|------|-----------|---------|----------|
| [[Project Management]] | 规范驱动开发（SSD）方法论 | ❌ 未摄入 | 建议新建 `ssd-methodology` |
| [[PRD-2B]] | 2B 产品 PRD 模板与规范 | ❌ 未摄入 | 建议新建 `prd` |

## 统计摘要

| 分类 | 文件数 | 已摄入 | 未摄入 |
|------|--------|--------|--------|
| Back-end | 13 | 12 | 1 |
| Front-end | 15 | 1 | 14 |
| Base | 4 | 0 | 4 |
| Utils | 6 | 1 | 5 |
| Project Management | 2 | 0 | 2 |
| **合计** | **40** | **14** | **26** |

> 注：统计数据不含本 Index.md。Tests.md 已从 Back-end 移入 Front-end。

## 摄入优先级建议

### 第一批（高优先级，建议立即摄入）
| 优先级 | 文件 | 原因                         |
|--------|------|------|
| 🔴 | `Base/Network.md` | 后端架构/微服务通信的基础依赖            |
| 🔴 | `Base/面向对象.md` | [[java-core]] 标注待补充 OOP 章节 |
| 🔴 | `Base/算法.md` | [[java-core]] 标注待补充算法基础    |
| 🔴 | `Back-end/Intellij.md` | 工具链欠缺 IDEA 配置              |

### 第二批（中优先级，建议逐批摄入）
| 优先级 | 分类 | 文件数 | 建议策略 |
|--------|------|--------|---------|
| 🟡 | Front-end/ | 15 | 先摄入 Vue3/TS/Vite 核心三件，建立 `frontend-overview` 索引 |
| 🟡 | Utils/ | 6 | Git + Claude Code 优先，其余按需 |

### 第三批（低优先级，按需摄入）
| 优先级 | 分类 | 文件数 | 触发条件 |
|--------|------|--------|---------|
| 🟢 | Project Management/ | 2 | 用户有项目管理需求时摄入 |

## 引用来源
- 本页为 Raw/ 目录元索引，内容源自目录文件扫描

## 关联页面
- [[../Wiki/Index]] — Wiki 端统一索引
- [[../CLAUDE.md]] — Agent 行为规则

## 待补充/疑问
- 部分文件一句话描述基于文件名推断，摄入时需读全文确认
- Front-end/ 15 个文件需建立 `frontend-overview` Wiki 页面作为入口
