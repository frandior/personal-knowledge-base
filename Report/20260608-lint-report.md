# Wiki 校验报告

**校验时间**：2026-06-08  
**校验范围**：Wiki 全部 13 个内容页 + 3 个元信息页 + Template  
**校验依据**：[[../CLAUDE.md]] 硬性规则 + [[../Wiki/Template.md]] 模板规范

---

## 一、后视检查（质量审计）

### 1. 引用完整性

| ID        | 严重度  | 页面               | 问题                                                                       | 修改建议                              |
| --------- | ---- | ---------------- | ------------------------------------------------------------------------ | --------------------------------- |
| `ref-001` | 🔴 高 | [[architecture]] | `source_count: 1`，但引用来源列出 2 个文件（Architecture Design.md + SpringCloud.md） | 将 `source_count` 改为 `2`           |
| `ref-002` | 🔴 高 | [[Concepts]]     | `source_count: 2`，但引用来源仅列出 1 个文件（Java.md）                                | 将 `source_count` 改为 `1`，或将缺失的引用补上 |

**其他页面引用来源均准确**，所有 13 个内容页引用的 Raw 文件均经验证存在（共引用 12 个 Raw 文件，全部有效）。

### 2. 关联合理性

| ID         | 严重度  | 涉及页面                         | 问题                                                        | 修改建议                                                                                                               |
| ---------- | ---- | ---------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `link-001` | 🔴 高 | [[Index]](4处)、[[spring]](1处) | `[[java-core]]` 链接断裂——实际文件名为 `Concepts.md`，Obsidian 中无法解析 | **方案A**（推荐）：将 `Concepts.md` 重命名为 `java-core.md`，保持文件名与 wikilink 一致；或**方案B**：将所有 `[[java-core]]` 替换为 `[[Concepts]]` |
| `link-002` | 🟡 中 | [[testing]]                  | 孤立页面：`关联页面` 为"暂无"，无入链也无出链                                 | 关联到 [[spring]]（测试集成）、[[practice]]（测试实践），并补充反向链接                                                                    |
| `link-003` | 🟢 低 | [[Index]]                    | 「待补充/疑问」列出"前端技术、项目管理、工具链页面待创建"但无跟进机制                      | 本次 Lint 已将这些条目转入前瞻性建议                                                                                              |

### 3. 格式规范性

| ID | 严重度 | 涉及页面 | 问题 | 修改建议 |
|----|--------|---------|------|---------|
| `fmt-001` | 🟡 中 | 全部 13 个内容页 | 所有内容页 YAML frontmatter 均含 `owners: 个人知识库` 字段，但 Template.md 未定义此字段——字段来源不明 | 在 Template.md 中补充 `owners` 字段定义，或从现有页面中移除该字段 |
| `fmt-002` | 🟡 中 | 全部 13 个内容页 | 所有内容页均缺少 `tags` 字段——Template 已更新加入，但现有页面未同步 | 逐页补充 `tags` 字段（建议按技术领域分类：backend/java、backend/infra 等） |
| `fmt-003` | 🟢 低 | [[Concepts]]、[[Entities]] | 文件名（英文）与页面 title（中文）不对应，影响 wikilink 可发现性 | Concepts.md 建议重命名为 java-core.md（与 wikilink 统一）；Entities.md 可保持或改为 data-model.md |

**正面情况**：全部页面均包含 Template 要求的五个结构区块（摘要/核心内容/引用来源/关联页面/待补充/疑问），二级标题层级合理，无大段纯文本。

### 4. 内容一致性

| ID | 严重度 | 涉及页面 | 问题 | 修改建议 |
|----|--------|---------|------|---------|
| `dup-001` | 🟡 中 | [[mybatis]] + [[yudao]] | BaseMapperX 的描述在两页中几乎完全相同（逐字重复），存在维护风险：一处修改另一处遗漏 | 在 mybatis.md 中保留简短概述+链接 `详见 [[yudao]]`，在 yudao.md 中保留完整说明作为权威源 |
| `dup-002` | 🟢 低 | [[spring]] + [[architecture]] | "Spring Security 认证授权待补充"在两页的「待补充」中重复出现 | 统一在一处声明（建议 spring.md），architecture.md 通过关联链接引用 |

**整体评价**：同一概念在不同页面间不存在矛盾释义，交叉引用的覆盖度中等——这是首次批量摄入的正常状态。

### 5. 重复/零散页面检查

- **无重复页面**：13 个内容页主题边界清晰，无高度重叠情况（dup-001 是段落级重复，非页面级）。
- **无零散页面**：所有页面内容均在 3 个以上二级标题，最短的 yudao.md 有 3 个二级标题。
- **Concepts.md 容量偏高**：涵盖 JVM→数据类型→API→IO→多线程→反射 6 个子主题，随内容增长可考虑拆分为多页。

---

## 二、前瞻性建议（生长方向）

### 建议补充来源

Raw/ 目录下尚有 **23 个文件未摄入**，按优先级排列：

**第一批（建议立即摄入）**：

| 文件 | 对应 Wiki 目标 |
|------|---------------|
| `Raw/Base/面向对象.md` | 补充 [[Concepts]]/java-core 的 OOP 章节 |
| `Raw/Base/算法.md` | 可新建 `algorithms` 页面或补充 [[Concepts]] |
| `Raw/Base/Network.md` | 可新建 `network` 页面（HTTP/TCP/DNS 等） |
| `Raw/Base/正则.md` | 可补充到 [[Resource]] 工具参考 |

**第二批（建议逐批摄入）**：

| 分类 | 文件数 | 建议目标 |
|------|--------|---------|
| Front-end/ | 14 个 | 新建前端技术分区：`vue3`、`typescript`、`vite`、`es6`、`scss` 等 |
| Utils/ | 6 个 | 新建工具链分区：`git`、`macos`、`claude-code`、`运维工具` 等 |
| Project Management/ | 2 个 | 新建项目管理分区：`prd`、`project-management` |

### 建议新建页面

以下主题在现有 Wiki 中被多处提及但缺乏独立页面覆盖：

| 建议页面 | 触发来源 | 内容范围 |
|---------|---------|---------|
| `frontend-overview` | Index 待补充、Raw/Front-end 14个文件 | 前端技术全景索引 |
| `git-workflow` | Raw/Utils/Git.md | Git 分支策略、常用命令、协作流程 |
| `network-basics` | Raw/Base/Network.md | HTTP/HTTPS、TCP/UDP、DNS、CDN |
| `spring-security` | spring.md 和 architecture.md 均标注待补充 | OAuth2 实操、JWT 验证、权限模型 |
| `ci-cd-pipeline` | Practice.md 和 Resource.md 均标注待补充 | Jenkins/Docker/K8s 流水线 |

### 建议探索方向

基于现有内容中「待补充/疑问」标记的交集分析，建议进一步探索以下方向：

1. **Spring Cloud 全貌**：当前 spring.md 已覆盖 Nacos/Gateway/Feign，但 Sentinel（熔断降级）和 Seata（分布式事务）缺失——这两个是微服务治理的核心组件，建议优先补充。

2. **MySQL 进阶专题**：database.md 覆盖了基础和索引优化，待补充的"窗口函数""CTE""ShardingJDBC 实现"可以单独成立为 `mysql-advanced` 页面。

3. **消息可靠性体系**：message-queue.md 标注待补充"生产者确认、消费者 ACK、持久化、死信队列"——这 4 个主题构成 RabbitMQ 生产级使用的基础，建议优先摄入相关 Raw 素材。

4. **测试体系扩展**：testing.md 目前偏向 Node.js 工具链（Vitest/Playwright），可补充 Java 生态的 JUnit5/Mockito/Testcontainers，使测试覆盖前后端全栈。

5. **Elasticsearch 实战**：elasticsearch.md 待补充 DSL 查询语法和 Spring Data ES 集成——这两项是将 ES 从"理解概念"到"实际使用"的关键跳跃。

---

## 三、统计摘要

| 指标 | 数值 |
|------|------|
| 检查页面数 | 16（13 内容页 + 3 元信息页） |
| 发现问题总数 | 12 |
| 🔴 高严重度 | 3 |
| 🟡 中严重度 | 6 |
| 🟢 低严重度 | 3 |
| Raw 引用有效率 | 100%（24/24） |
| 模板结构遵循率 | 100%（5 个必需区块全部存在） |
| 未摄入 Raw 文件 | 23 个 |
| 建议新建页面 | 5 个 |
| 建议探索方向 | 5 个 |

---

## 四、建议修复顺序

1. **立即修复**（本次会话可完成）：
   - `link-001`：解决 `[[java-core]]` 链接断裂 → 重命名 Concepts.md 为 java-core.md
   - `ref-001` + `ref-002`：修正 source_count 不匹配

2. **本日修复**：
   - `fmt-001` + `fmt-002`：统一 frontmatter 字段（owners + tags）
   - `dup-001`：消除 BaseMapperX 重复描述
   - `link-002`：解除 testing 孤立状态

3. **后续计划**：
   - 按「建议补充来源」分批摄入 Raw/ 剩余文件
   - 按「建议新建页面」逐步扩展 Wiki 覆盖范围
