# 个人知识库

基于 "LLM Wiki" 模式的 Obsidian 知识管理系统。核心理念：**LLM 增量构建和维护结构化 Wiki，人类负责策展素材、提出问题和决策方向。**

## 三层架构

```
Raw/ ──────────→ Wiki/ ──────────→ 查询 & 沉淀
（只读源素材）     （LLM 维护的知识页）   （基于 Wiki 回答并回流）
       ↑                                    │
       └──── CLAUDE.md (Schema) ────────────┘
             行为规则 + 工作流定义
```

| 层 | 目录 | 角色 | 操作 |
|----|------|------|------|
| **素材层** | `Raw/` | 只读，不可修改 | 人类收集、剪藏、放入 |
| **知识层** | `Wiki/` | LLM 维护，人类浏览 | LLM 创建/更新/关联页面 |
| **规则层** | `CLAUDE.md` + `Prompt/` | 人类与 LLM 共同演化 | 定义目录结构、页面规范、操作流程 |

## 三种操作

| 操作         | 说明                           | 提示词                | 触发方式              |
| ---------- | ---------------------------- | ------------------ | ----------------- |
| **Ingest** | 读取 Raw 素材 → 提炼写入 Wiki → 更新索引 | `Prompt/Ingest.md` | "摄入 xxx" / 放入新素材后 |
| **Query**  | 基于 Wiki 回答 → 有价值答案沉淀回 Wiki   | `Prompt/Query.md`  | 直接提问              |
| **Lint**   | 质量检查 + 断链/矛盾检测 + 前瞻性建议       | `Prompt/Lint.md`   | "校验 Wiki"         |

## 关键文件

| 文件 | 用途 |
|------|------|
| `CLAUDE.md` | LLM 行为总纲：架构、规范、硬性规则 |
| `Wiki/Index.md` | 统一导航：分类索引 + 状态概览 + 关联矩阵 + Dataview 查询 |
| `Wiki/log.md` | 追加式操作日志，每次 ingest/query/lint 后追记 |
| `Wiki/Template.md` | 新页面模板（含 YAML frontmatter 规范） |
| `Prompt/Ingest.md` | 摄入流程细则 |
| `Prompt/Query.md` | 查询与沉淀流程细则 |
| `Prompt/Lint.md` | 校验流程细则 + 前瞻性建议 |

## 核心规则

1. `Raw/` 只读，禁止修改
2. 优先更新已有 Wiki 页面，不新建重复页面
3. 所有结论必须标注来源，无来源标记「待补充/疑问」
4. 禁止删除 Wiki 页面，废弃时标记 `status: 废弃`
5. 更新 Wiki 后同步维护 `Index.md` 和追记 `log.md`

## 技术栈

- **编辑器**：Obsidian
- **版本控制**：Git（obsidian-git 插件）
- **动态索引**：Dataview 插件
- **LLM 集成**：Claude Code（realclaudian 插件）
