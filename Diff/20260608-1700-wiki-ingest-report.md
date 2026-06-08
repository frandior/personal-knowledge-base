# Wiki 摄入报告
日期：2026-06-08

## 变更概述
从 Raw/ 目录首次批量摄入原始素材，创建 Wiki 页面共 13 个内容页 + 3 个索引页。

## 新建页面（9个）

| 文件名 | 来源 Raw 文件 | Wiki 分类 |
|--------|-------------|----------|
| `spring.md` | Spring.md + Springboot.md + SpringCloud.md | 后端核心 |
| `database.md` | SQL.md | 后端核心 |
| `mybatis.md` | Mybatis.md + Yudao Cloud.md | 后端核心 |
| `message-queue.md` | RabbitMQ.md + Springboot.md | 后端核心 |
| `docker.md` | Docker.md | 基础设施 |
| `elasticsearch.md` | Elasticsearch.md | 基础设施 |
| `architecture.md` | Architecture Design.md + SpringCloud.md | 架构设计 |
| `testing.md` | Unit Tests.md | 架构设计 |
| `yudao.md` | Yudao Cloud.md | 框架专项 |

## 更新页面（4个）

| 文件名 | 变更说明 |
|--------|---------|
| `Concepts.md` | 从空页面填充 Java 核心语言基础内容 |
| `Entities.md` | 从空页面填充实体定义和包结构规范 |
| `Practice.md` | 从空页面填充部署和 SQL 优化实践技巧 |
| `Resource.md` | 从空页面填充工具链和 Maven 坐标参考 |

## 索引页更新

| 文件名 | 变更说明 |
|--------|---------|
| `Overview.md` | 新建总览导航，按技术领域分类展示所有页面 |
| `Links.md` | 新建关联矩阵，记录页面间引用关系 |
| `Index.md` | 新建页面索引，按状态和分类汇总全部页面 |

## 待审核事项
- [ ] 各页面的「核心内容」结构化程度是否满意
- [ ] 引用来源路径是否正确
- [ ] 页面关联是否合理
- [ ] 是否需要追加前端技术（Vue3/TS）及相关工具（Git/MacOS）的 Wiki 页面

## 未摄入的 Raw 文件
以下 Raw 文件本次未处理，可作为下一批摄入目标：
- Raw/Base/：网络、正则、算法、面向对象
- Raw/Front-end/：Vue3、TS、ES6、Vite、SCSS 等（14个文件）
- Raw/Utils/：Git、MacOS、Claude Code、运维工具等
- Raw/Project Management/：项目管理、PRD

## 原始 diff 文件
`Diff/20260608-1700-wiki-ingest.diff`
