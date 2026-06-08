# 摄入提示词（Ingest Prompt）

请读取 raw/ 目录下的新文档，按照以下规则处理：

1.  优先更新Wiki中已有的相关页面，不新建重复页面；
2.  撰写摘要（不超过7句话），核心内容结构化拆分，避免大段文字；
3.  所有关键结论必须标注引用来源（格式：../raw/xxx/xxx.md）；
4.  不确定的内容，标记为「待补充/疑问」，不强行下结论；
5.  更新对应Wiki页面后，同步更新 overview.md 和 links.md 的索引；
6.  不直接修改Wiki页面，生成diff文件（放在 diff/ 目录），等待人类审核。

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
