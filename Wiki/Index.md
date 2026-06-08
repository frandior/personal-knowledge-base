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

## 分类索引

### 🟢 后端核心
| 页面 | 说明 |
|------|------|
| [[java-core]] | Java 语言基础：内存模型、集合、IO流、多线程、反射 |
| [[spring]] | Spring 全家桶：IoC/AOP、Boot 自动装配、Cloud 微服务、缓存策略 |
| [[mybatis]] | MyBatis & MyBatis-Plus：动态SQL、分页、代码生成、BaseMapperX |
| [[database]] | MySQL：SQL四类语言、索引优化、InnoDB引擎、分库分表、主从复制 |
| [[message-queue]] | RabbitMQ 五种工作模式与 Spring Boot 集成 |

### 🟡 基础设施
| 页面 | 说明 |
|------|------|
| [[docker]] | Docker 容器技术：命令、数据卷、Dockerfile、Compose、私有仓库 |
| [[elasticsearch]] | ES 全文搜索：倒排索引、Mapping、IK分词器、Docker部署 |

### 🔵 架构与设计
| 页面 | 说明 |
|------|------|
| [[architecture]] | 架构设计：OAuth2、JWT、SSO 三种模式对比、微服务全景 |
| [[testing]] | 测试体系：金字塔模型、Vitest、Playwright E2E |

### 🟣 框架专项
| 页面 | 说明 |
|------|------|
| [[yudao]] | Yudao Cloud 开发：BaseMapperX 增强、MapStruct、包扫描配置 |

### 📋 参考
| 页面 | 说明 |
|------|------|
| [[entities]] | 实体定义与数据模型：包结构、MyBatis-Plus 字段映射、多表关系 |
| [[practice]] | 实践技巧：部署流程、配置优先级、SQL优化速查 |
| [[resource]] | 资源与工具：IDEA插件、Maven坐标、运维命令 |

### 🗂 元信息
| 页面 | 说明 |
|------|------|
| [[Index]] | 本页 — 统一导航索引 |
| [[log]] | 操作日志 — 追加式时间线记录 |
| [[../Raw/Index]] | Raw 素材索引 — 全部素材摄入状态与优先级 |

## 状态概览

| 状态 | 页面 | 数量 |
|------|------|------|
| `draft` | 暂无 | 0 |
| `ready` | java-core, spring, mybatis, database, message-queue, docker, elasticsearch, architecture, testing, yudao, entities, practice, resource, Index, log | 15 |
| `review` | 暂无 | 0 |
| `废弃` | Concepts, Overview, Links | 3 |

## 全部页面列表

1. [[java-core]]
2. [[spring]]
3. [[mybatis]]
4. [[database]]
5. [[message-queue]]
6. [[docker]]
7. [[elasticsearch]]
8. [[architecture]]
9. [[testing]]
10. [[yudao]]
11. [[entities]]
12. [[practice]]
13. [[resource]]
14. [[Index]]
15. [[log]]
16. [[../Raw/Index]]
17. [[Concepts]] ⚠️ 废弃 → 已重命名为 [[java-core]]

## 关联矩阵

| 页面 | 关联页面（出链） |
|------|-----------------|
| [[java-core]] | spring, mybatis, database, architecture |
| [[spring]] | java-core, database, message-queue, testing |
| [[mybatis]] | spring, database, yudao |
| [[database]] | spring, mybatis, practice, resource |
| [[message-queue]] | spring |
| [[docker]] | elasticsearch, resource |
| [[elasticsearch]] | docker, spring |
| [[architecture]] | spring, docker |
| [[testing]] | spring, practice, architecture |
| [[yudao]] | mybatis, spring |
| [[entities]] | mybatis, spring |
| [[practice]] | spring, database, mybatis, testing |
| [[resource]] | docker, database |

## 孤立页面检查
- 无孤立页面
- `Overview`、`Links`、`Concepts` 已废弃，不计入孤立检查

## Dataview 动态查询

```dataview
TABLE title, status, source_count, last_reviewed
FROM "Wiki"
WHERE status != "废弃" AND file.name != "Template"
SORT status ASC, last_reviewed DESC
```

## 引用来源
- 汇总自 Wiki 目录下全部内容页面
- 废弃页面 `Overview`、`Links` 内容已合并到本页
- Raw 素材索引：[[../Raw/Index]]

## 关联页面
- [[log]]
- [[../Raw/Index]]

## 待补充/疑问
- 前端技术（Vue3/TS/Vite 等）Wiki 页待创建（详见 [[../Raw/Index]] 摄入优先级）
- 项目管理、工具链页面待创建（详见 [[../Raw/Index]]）
- 基础理论（网络/算法/OOP）Wiki 页待创建
