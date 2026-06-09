# 摄入提示词（Ingest Prompt）

## 摄入流程（Raw → 原子笔记）

读 Raw → 判断原子概念归属
  → 已有原子笔记？更新内容（保持 15-30 行，不增胖）
  → 新概念？新建原子笔记（遵循 _template.md 格式）
  → 同步更新 domain/_moc.md（新增条目到原子笔记清单）
  → 同步更新 Index.md（新增关键词→笔记映射）
  → 重要修改生成 diff 到 Diff/ 目录
  → 追记 log.md

### 关键约束
- 每个原子笔记恒定 15-30 行，严禁「增胖」—— 内容超限则拆分为多个原子笔记
- 新建笔记门槛低：概念独立即可开新页
- 摄入后必须同时维护 MOC + Index（避免知识失联）
- 同领域笔记使用域前缀命名（java-xxx, spring-xxx）
- 旧页面（status: 废弃）不要修改，直接跟随其重定向提示
- aliases 字段必填，确保 LLM 关键词匹配精度
- 关联笔记必须带说明（1 句，帮助 LLM 判断是否需要跳转）

---

## Agent 执行契约

### 触发条件
- 用户消息以「摄入」「Ingest」「处理 Raw」开头
- 用户消息指定了 Raw/ 路径要求处理
- 用户将新文件放入 Raw/ 后要求处理

### 输入
| 参数 | 来源 | 说明 |
|------|------|------|
| `target_files` | 用户指定 或 自动检测 | Raw/ 下待处理的新文件列表（通过 git diff / 文件时间戳判断） |
| `wiki_index` | `Wiki/Index.md` | 当前 Wiki 页面索引，用于判断是更新还是新建 |
| `template` | `Wiki/Template.md` | 页面结构模板 |

### 输出
| 产物 | 路径 | 说明 |
|------|------|------|
| `wiki_changes` | `Wiki/*.md` | 新建或更新的 Wiki 页面（通过 Diff 审核后合并） |
| `diff_file` | `Diff/YYYYMMDD-HHMM-wiki-ingest.diff` | 变更 diff，供人类审核 |
| `report` | `Diff/YYYYMMDD-HHMM-wiki-ingest-report.md` | 摄入报告：涉及文件、变更摘要、未确定项 |
| `index_update` | `Wiki/Index.md` | 同步更新的统一索引 |
| `log_entry` | `Wiki/log.md` | 追加操作日志条目 |

### 副作用
- ✅ 创建/更新 Wiki 页面
- ✅ 更新 Index.md 分类索引和关联矩阵
- ✅ 追记 log.md
- ✅ 生成 Diff 审核文件
- ❌ 禁止直接修改 Raw/ 目录
- ❌ 禁止删除已有 Wiki 页面

### 成功标准
- [ ] 所有新素材的关键结论已提炼到 Wiki
- [ ] 每个结论标注了 `../raw/xxx/xxx.md` 格式的引用来源
- [ ] 不确定内容已标记「待补充/疑问」
- [ ] Diff 文件已生成供人类审核
- [ ] Index.md 已同步更新
- [ ] log.md 已追记操作记录
