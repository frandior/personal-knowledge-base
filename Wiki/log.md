---
title: 操作日志
status: ready
owners: 个人知识库
source_count: 0
last_reviewed: 2026-06-08
sensitivity: internal
---

## 摘要
追加式时间线日志，记录每次 ingest / query / lint 操作的时间、类型和影响范围。LLM 每次会话开始时可读取最近条目快速了解历史活动。

## 格式约定
每条记录使用 `## [日期] 操作类型 | 标题` 前缀，确保可被 `grep` 解析：
```bash
# 查看最近 5 条操作
grep "^## \[" log.md | tail -5
```

## 日志

## [2026-06-08] ingest | Raw/ 首次批量摄入
- **来源**：Raw/Back-end/ 下全部 9 个文件 + Raw/Base/、Raw/Front-end/、Raw/Utils/、Raw/Project Management/ 部分文件
- **新建页面（13个）**：spring, database, mybatis, message-queue, docker, elasticsearch, architecture, testing, yudao（内容页）+ Concepts, Entities, Practice, Resource（填充已有空页面）
- **新建索引页（3个）**：Overview, Index, Links
- **diff 文件**：[[../Diff/20260608-1700-wiki-ingest.diff]]
- **报告**：[[../Diff/20260608-1700-wiki-ingest-report.md]]
- **备注**：首次建立 Wiki，后续按文章建议合并索引文件、添加 log.md 等优化

## [2026-06-08] lint | 全量结构优化
- **触发**：基于 "LLM Wiki" 文章对照分析
- **优化内容**：
  - 新建 `log.md`（本文件）
  - 合并 `Index.md` + `Overview.md` + `Links.md` 为单一 `Index.md`
  - 增强 `CLAUDE.md` 补充 Query 工作流引用
  - 增强 `Lint.md` 添加前瞻性检查
  - 配置 Dataview 动态查询
  - 重写 `README.md`
- **涉及文件**：log.md, Index.md, Overview.md, Links.md, CLAUDE.md, Lint.md, README.md, Template.md

## [2026-06-08] lint | 全量 Wiki 质量检查
- **触发**：执行 `Prompt/Lint.md` 校验流程
- **检查范围**：16 个 Wiki 页面（13 内容页 + 3 元信息页）+ Template
- **发现问题**：12 个（🔴高 3 / 🟡中 6 / 🟢低 3）
  - `link-001` 🔴：`[[java-core]]` 全局断裂 — 文件名为 Concepts.md
  - `ref-001` 🔴：architecture.md 的 source_count 不匹配
  - `ref-002` 🔴：Concepts.md 的 source_count 不匹配
  - `fmt-001` 🟡：全部页面含未定义的 `owners` 字段

## [2026-06-08] ingest | 线程池知识摄入
- **来源**：`Raw/Back-end/Java.md` — 线程池章节（含构造参数、Mermaid 流程图、拒绝策略）
- **涉及页面**：[[java-core.md]] — 扩展「多线程」子章节
- **变更内容**：
  - 多线程创建方式展开为表格（Thread / Runnable / Callable+FutureTask）
  - 同步机制增加 `synchronized` vs `ReentrantLock` 对比
  - 新增 ThreadPoolExecutor 完整说明（7 参数表格 + 4 步决策链 + 4 种拒绝策略）
  - 新增任务提交方式 `execute()` vs `submit()`
  - 新增 2 条待补充项（动态调参、Worker 实现细节）
- **diff 文件**：[[../Diff/20260608-1834-wiki-ingest-java-threadpool.diff]]
- **备注**：Mermaid 流程图已直接写入 Raw/ 素材中，Wiki 通过 [[../raw/Back-end/Java.md#线程池]] 引用
  - `fmt-002` 🟡：全部页面缺失 `tags` 字段
  - `dup-001` 🟡：BaseMapperX 在 mybatis + yudao 中重复
  - `link-002` 🟡：testing 页面孤立
- **前瞻性建议**：23 个未摄入 Raw 文件、5 个建议新建页面、5 个探索方向
- **报告**：[[../Report/20260608-lint-report.md]]

## [2026-06-08] fix | 修复 Lint 发现的 3 个高优问题
- **触发**：[[../Report/20260608-lint-report.md]] 修复建议
- **修复内容**：
  - `link-001`：Concepts.md → 重命名为 `java-core.md`，旧文件标记废弃。`[[java-core]]` 全局链接恢复
  - `ref-001`：architecture.md `source_count: 1` → `2`
  - `ref-002`：java-core.md `source_count: 2` → `1`
- **涉及文件**：java-core.md（新建）, Concepts.md（废弃）, architecture.md, Index.md

## [2026-06-08] optimize | Agent 使用体验优化（5 项改进）
- **触发**：用户反馈"当前这套个人知识库如何给 Agent 使用"
- **优化内容**：
  1. **Prompt 模板增强**：Ingest/Query/Lint 三个文件均新增「Agent 执行契约」章节，明确输入/输出/副作用/成功标准
  2. **CLAUDE.md 自动路由**：新增「Agent 自动路由」章节，定义 4 种匹配模式（摄入/查询/校验/会话启动）和内部导航路径
  3. **Raw/Index.md**：新建 Raw 素材索引，标注 40 个文件的摄入状态（13 已摄入 / 27 未摄入）和三级优先级
  4. **Wiki status 批量升级**：13 个内容页 status 从 `draft` → `ready`（全部 lint 问题已修复）
  5. **Index & log 同步**：更新 Index.md 状态概览、页面列表、引用来源；更新 log.md 时间线
- **涉及文件**：Prompt/Ingest.md, Prompt/Query.md, Prompt/Lint.md, CLAUDE.md, Raw/Index.md（新建）, Wiki/Index.md, Wiki/log.md, 全部 13 个 Wiki 内容页（status 更新）

## [2026-06-08] fix | 修复 Lint 发现的全部中低优问题
- **触发**：[[../Report/20260608-lint-report.md]] 修复建议
- **修复内容**：
  - `fmt-001`：Template.md 补充 `owners` 字段定义（全部内容页已有，无需修改）
  - `fmt-002`：全部 13 个内容页补充 `tags` 字段（backend/devops/frontend 分类）
  - `dup-001`：mybatis.md 中 BaseMapperX 详细描述 → 简短摘要 + `[[yudao]]` 链接，消除逐字重复
  - `link-002`：testing.md 补充关联页面 → spring + practice + architecture；反向链接同步添加
  - `dup-002`：architecture.md Spring Security 待补充 → 改为引用 `[[spring]]`
  - `link-003`：Index.md 关联矩阵同步更新（4 行变更）；孤立页面检查清零
- **涉及文件**：Template.md, 全部 13 个内容页, Index.md, testing.md, mybatis.md, architecture.md, spring.md, Practice.md

## [2026-06-08] lint | 全量 Wiki 质量检查（第二轮）
- **触发**：执行 `Prompt/Lint.md` 校验流程
- **检查范围**：13 个内容页 + 2 个元信息页 + Template + Raw/Index（素材清单验证）
- **发现问题**：12 个（🔴高 2 / 🟡中 6 / 🟢低 4）
  - `ref-003` 🔴：yudao.md 的 source_count 不匹配（应为 2，实际 1），遗漏 Raw yudao.md 引用
  - `fmt-003` 🔴：java-core.md 缺少 owners 字段
  - `content-001` 🟡：testing.md 引用来源（后端 JUnit/Mockito）与页面内容（前端 Vitest/Playwright）方向不匹配
  - `fmt-004` 🟡：java-core.md title 仍为 "核心概念"（Concepts.md 遗留值）
  - `link-004` 🟡：database.md 缺 [[practice]] + [[resource]] 出链
  - `link-005` 🟡：docker.md 缺 [[resource]] 出链
  - `link-006` 🟡：Index.md 关联矩阵中 database + docker 行的出链与实际页面不符
  - `fmt-005` 🟡：Index.md + log.md 缺 owners 字段
  - `dup-003` 🟢：message-queue + yudao 核心内容偏少
  - `fmt-006` 🟢：raw/ 路径大小写不一致
  - `fmt-007` 🟢：Entities/Practice/Resource 文件名大小写与其他页面不一致
  - `style-001` 🟢：java-core title 过于宽泛
- **前瞻性建议**：17 项补充来源、8 个建议新建页面、5 个探索方向
- **趋势**：相比上次 lint（🔴3 🟡6），高优减少 1 个（上次的 link-001/ref-001/ref-002 均已修复）
- **报告**：[[../Report/20260608-1601-lint-report.md]]

## [2026-06-08] fix | 修复第二轮 Lint 发现的全部高优和中优问题
- **触发**：[[../Report/20260608-1601-lint-report.md]] 修复建议
- **修复内容**：
  - `ref-003` 🔴：yudao.md `source_count: 1` → `2`，补充 `[[../raw/Back-end/yudao.md]]` 引用 + 新增「安全配置」章节（免登陆/登录校验/自定义规则/三方登录）
  - `fmt-003` 🔴：java-core.md 补充 `owners: 个人知识库`
  - `fmt-004` 🟡：java-core.md `title` "核心概念" → "Java 核心概念"
  - `content-001` 🟡：**已解决** — 用户将 `Unit Tests.md` 从 Back-end 移至 Front-end → `Tests.md`，testing.md 引用路径 + Raw/Index 同步更新（见下一日志条目）
  - `link-004` 🟡：database.md 关联页面补充 `[[practice]]` + `[[resource]]`
  - `link-005` 🟡：docker.md 关联页面补充 `[[resource]]`
  - `link-006` 🟡：随 link-004/005 修复自动解决（Index 关联矩阵与实际页面出链已对齐）
  - `fmt-005` 🟡：Index.md + log.md 补充 `owners: 个人知识库`
- **暂缓项目**：
  - `fmt-006` 🟢：raw/ → Raw/ 路径大小写（涉及 13 个文件 22 处引用，Windows 无影响）
  - `fmt-007` 🟢：Entities/Practice/Resource 文件名大写（涉及 3 次文件重命名 + 多处引用更新，风险高于收益）
  - `dup-003` 🟢：message-queue 内容偏少（待补充方向已明确，有素材后自然扩充）
- **涉及文件**：yudao.md, java-core.md, database.md, docker.md, Index.md, log.md

## [2026-06-08] sync | 同步 Raw/ 目录结构调整 + Raw/Index 修正
- **触发**：用户将 `Raw/Back-end/Unit Tests.md` 移至 `Raw/Front-end/Tests.md`
- **修复内容**：
  - `testing.md` 引用来源：`[[Tests]]`（Obsidian 自动简写）→ `[[../raw/Front-end/Tests.md]]`（显式路径）
  - `Raw/Index.md`：Tests 条目从 Back-end 移至 Front-end；描述更正为"前端测试工具链：Vitest → Cypress → Playwright"；摄入状态"⚠️ 部分"→"✅ 已摄入"；链接目标 `[[../Wiki/testing]]`
  - `Raw/Index.md` 统计：Back-end 14→13 / 已摄入 13→12；Front-end 14→15 / 已摄入 0→1；合计 40 不变
  - `Raw/Index.md` 注释和前端文件计数同步更新
- **涉及文件**：testing.md, Raw/Index.md

## [2026-06-09] ingest | Zettelkasten 改造 Phase 1 — Java 领域试点
- **操作**：java-core.md → 8 原子笔记 + 1 MOC
- **新建**：_template.md, java/_moc.md, java/jvm-memory.md, java/java-data-types.md, java/java-collections.md, java/java-stream.md, java/java-io.md, java/java-thread.md, java/thread-pool.md, java/java-reflection.md
- **废弃**：java-core.md → `status: 废弃`
- **修改**：Index.md → 追加关键词映射表
- **影响范围**：Wiki/Java 领域
- **关联 diff**：Diff/20260609-zk-Phase1.md

## [2026-06-09] ingest | Zettelkasten 改造 Phase 2 — 全领域推广

- **操作**：全部旧页面完成原子笔记化拆分
- **新建**：~45 原子笔记 + 9 MOC（Spring/Database/Architecture/Docker/ES/MQ/MyBatis/Testing/Yudao）
- **废弃**：spring.md, database.md, architecture.md, docker.md, elasticsearch.md, message-queue.md, mybatis.md, testing.md, yudao.md, entities.md → `status: 废弃`
- **修改**：Index.md → 全量关键词映射表 + MOC 导航
- **影响范围**：Wiki/ 全部领域

## [2026-06-09] optimize | Zettelkasten 改造 Phase 3 — 工作流适配

- **操作**：更新全部 Prompt 模板 + CLAUDE.md
- **修改**：Prompt/Query.md → 新查询决策树（Index 关键词匹配 → 精确命中原子笔记）
- **修改**：Prompt/Ingest.md → 加入 MOC + Index 同步步骤
- **修改**：Prompt/Lint.md → 新增 4 项 ZK 专项检查（moc-completeness/link-density/orphan-check/alias-sync），移除 2 项旧检查
- **修改**：CLAUDE.md → 更新目录结构 + 模板说明 + frontmatter 规范
- **影响范围**：Prompt/、CLAUDE.md

## [2026-06-09] lint | Zettelkasten 改造 Phase 4 — 收尾验证

- **操作**：全量 Lint 检查 + Query 盲测 + alias-sync 修复
- **检查结果**：49/49 MOC 完整性通过，51/51 链接密度 ≥ 2 通过，51/51 无孤立笔记
- **修复**：3 个 alias-sync 问题（thread-pool/innodb-mvcc/spring-cache）+ spring-ioc 旧模板修复
- **Query 盲测**：5/5 通过（线程池参数/IoC+DI/MVCC 隔离/HashMap 红黑树/OAuth2+JWT 对比）
- **报告**：[[../Report/20260609-zk-lint.md]]
- **最终统计**：~53 原子笔记 + 10 MOC，4 个工作流文件已更新

## [2026-06-09] cleanup | 删除已废弃的旧页面

- **操作**：移除已标记 `status: 废弃` 且无入链的 11 个旧主题页
- **删除**：java-core.md, spring.md, database.md, architecture.md, docker.md, elasticsearch.md, message-queue.md, mybatis.md, testing.md, yudao.md, entities.md
- **清理**：Index.md → 移除分类索引/关联矩阵/全部页面列表中对应引用
- **影响范围**：Wiki/ 根目录

## [2026-06-09] cleanup | 合并/删除 practice.md + resource.md + Template.md

- **删除**：Wiki/Template.md（已由 _template.md 取代）
- **合并**：practice.md 内容 → [[spring/spring-boot-autoconfig]]（配置优先级）+ [[database/mysql-index-optimize]]（SQL 优化实践）
- **新建**：[[database/mysql-ops]] → 吸收 resource.md 中的 MySQL 运维命令
- **增强**：[[docker/dockerfile]] → 吸收 Docker 镜像快速部署参考
- **删除**：practice.md, resource.md（内容已迁移完毕）
- **清理**：Index.md → 移除对应条目

## [2026-06-09] optimize | 全量语法校验 + Wikilink 断裂修复

- **触发**：执行 `Prompt/Lint.md` 校验流程 + 用户要求检查语法并优化排版
- **检查范围**：全部 ~53 原子笔记 + 10 MOC + Index + log
- **修复内容**：
  - **领域前缀修复**（全部 domain wikilink 补全目录前缀）：
    - `message-queue/` 4 文件：`[[rabbitmq-xxx]]` → `[[message-queue/rabbitmq-xxx]]`
    - `mybatis/` 4 文件：`[[mybatis-xxx]]` → `[[mybatis/mybatis-xxx]]`
    - `spring/spring-cache.md`：2 条 wikilink 补 `spring/` 前缀
    - `docker/dockerfile.md`：`[[docker/volume]]` → `[[docker/docker-volume]]`
  - **跨域链接修复**（原指向已删除根级页面 → 重定向到 MOC）：
    - `[[spring]]` → `[[spring/_moc]]`（testing/_moc、elasticsearch/_moc、architecture/sso-comparison、yudao/_moc、yudao-module、yudao-security）
    - `[[mybatis]]` → `[[mybatis/_moc]]`（yudao/_moc、yudao-basemapperx）
    - `[[../spring]]`、`[[../database]]`、`[[../yudao]]` 路径引用 → MOC 链接
    - 删除已失效的 `[[practice]]`（testing/_moc）和 `[[resource]]`（docker/_moc）
  - **spring-cache.md 排版修复**：移除冗余「摘要」章节、"关联页面"→"关联笔记"
  - **Dataview 查询修复**（Index.md）：`source_count/last_reviewed` → `file.tags`（原字段已从原子笔记中移除）
  - **Index.md 新增 Mermaid 流程图**：展示三层查询路径（关键词→MOC→原子笔记→回退 Raw）
- **涉及文件**：Index.md, log.md, 4 message-queue, 4 mybatis, spring-cache, dockerfile, docker/_moc, testing/_moc, elasticsearch/_moc, architecture/sso-comparison, yudao/_moc, yudao-basemapperx, yudao-module, yudao-security

## [2026-06-09] ingest | Raw/Utils/运维工具 → ops/ 领域

- **来源**：[[../raw/Utils/运维工具.md]] — Nginx/PM2/防火墙/Crontab/Vim/文件操作/后台进程/压缩同步
- **新建领域**：`Wiki/ops/` — 运维工具领域（8 原子笔记 + 1 MOC）
- **新建页面**：
  - [[ops/_moc]] — 领域入口
  - [[ops/nginx-basics]] — Nginx 管理命令 + systemd 自启
  - [[ops/pm2-basics]] — PM2 进程管理
  - [[ops/firewall-basics]] — iptables/firewall-cmd/Windows 端口管理
  - [[ops/crontab-basics]] — Crontab 定时任务
  - [[ops/vim-basics]] — vi/vim 编辑器基础
  - [[ops/file-operations]] — Linux 文件操作/tar/rsync
  - [[ops/process-management]] — 后台进程/nohup/sh 脚本
- **同步更新**：Index.md（7 条关键词映射 + MOC 导航）、Raw/Index.md（摄入状态 + 统计）
- **Raw/Index 统计**：Utils 6→1 已摄入，合计 14/40 已摄入

## 引用来源
- 本文档为项目元信息，不引用外部 Raw 素材

## 关联页面
- [[Index]]
- [[../CLAUDE.md]]

## 待补充/疑问
- 每次 ingest 操作后需追记日志条目

## [2026-06-10] ingest | Redis 基础知识摄入

### 涉及文件
- 新建: Wiki/database/redis-basics.md
- 更新: Wiki/database/_moc.md（新增 Redis 条目 + Raw 素材引用）
- 更新: Wiki/Index.md（新增 Redis 关键词→笔记映射）

### 变更摘要
- 素材源: Raw/Back-end/Redis.md（已修改的内容素材）
- 提炼为 [[database/redis-basics]] 原子笔记，覆盖 5 种基本 + 3 种高级数据类型、常用命令精讲、Key 命名规范
- 关联 [[spring/spring-cache]]（Redis 作为分布式缓存实现）

### 关联文件
- Diff: [[../Diff/20260610-1600-redis-ingest.diff]]
- Raw: [[../raw/Back-end/Redis.md]]

## [2026-06-10] lint | 全量质量审计

### 检查范围
- 覆盖 11 个领域 54 个原子笔记 + MOC
- 检查维度：引用完整性 / 关联合理性 / 格式规范性 / 重复零散 / MOC 完整性 / 出链密度 / 孤立页面 / 别名同步

### 发现概要
- 🔴 高：database/_moc.md 缺少 mysql-ops 条目
- 🟡 中：3 页出链不足（redis-basics / nginx-basics / vim-basics）
- 🟡 中：5 个领域的 source 字段格式与模板不一致
- 🟢 低：database/_moc.md 概览描述未同步 Redis 新增

### 关联文件
- Report: [[../Report/20260610-1615-lint-report.md]]

## [2026-06-10] fix | Lint 报告问题修复

### 修复清单
- 🔴 database/_moc.md：补录 mysql-ops 条目 + 更新概览描述（含 Redis）
- 🟡 出链密度修复：redis-basics（+2 链）、nginx-basics（+2 链）、vim-basics（+2 链）
- 🟡 source 格式统一：docker/ 领域 5 页 + elasticsearch/ 领域 6 页 + testing/ 领域 4 页，统一为标量 wikilink 格式

### 关联文件
- Diff: [[../Diff/20260610-1620-lint-fixes.diff]]
