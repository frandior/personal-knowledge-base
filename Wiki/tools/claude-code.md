---
title: Claude Code CLI
aliases:
  - Claude Code
  - Claude CLI
  - Claude
  - Claude 命令行
  - Claude Code 配置
status: ready
source: [[../raw/Utils/Claude Code.md]]
tags:
  - domain/tools
  - concept/claude-code
---

## 核心内容

### 安装与配置
| 平台 | 命令 |
|------|------|
| macOS | `brew install --cask claude-code@latest` |
| Windows | `winget install Anthropic.ClaudeCode` |

**配置文件优先级**：Local > Project > User

| 文件 | 用途 |
|------|------|
| `~/.claude.json` | API 密钥、模型配置、`ANTHROPIC_AUTH_TOKEN` |
| `~/.claude/settings.json` | 权限、域名安全检查等 |
| 项目 `.mcp.json` | MCP 服务器配置 |

### 会话命令
| 命令 | 用途 |
|------|------|
| `claude` | 启动交互模式（最常用） |
| `claude "任务描述"` | 执行一次性任务后退出 |
| `claude -p "查询"` | 单次查询即退出（适合脚本集成） |
| `claude -c` | 继续最近一次对话 |
| `claude commit` | 自动生成 Git 提交信息并提交 |
| `claude update` | 手动更新到最新版 |

### 前缀触发器
| 符号 | 类型 | 场景 |
|:--:|------|------|
| `/` | Command | 执行内置命令 |
| `@` | Context | 引用文件/代码/目录 |
| `!` | Bash | 直接执行终端命令 |
| `#` | Memory | 写入 CLAUDE.md |
| `&` | Async | 后台执行异步任务 |

### 常用内置命令
| 命令 | 用途 |
|------|------|
| `/clear` | 清空上下文（AI 出现幻觉时使用） |
| `/compact` | 压缩对话（保留记忆重开） |
| `/model` | 切换 AI 模型 |
| `/init` | 初始化项目 CLAUDE.md |
| `/memory` | 查看 AI 记忆 |
| `/cost` | 查看 API 花费 |
| `/doctor` | 诊断安装状态 |

### 场景切换（`Shift+Tab`）
| 模式 | 说明 |
|------|------|
| `auto-accept edits on` | 自动执行，无需确认 |
| `plan mode on` | 计划模式，只出方案不动代码 |
| `bypass permissions on` | YOLO 模式，跳过所有权限确认 |

### 自定义命令
- 命令文件放 `.claude/commands/`，文件名即命令名
- 内容写执行指令，支持 `$FILE_NAME$` 等参数占位

### MCP 管理
```bash
claude mcp add    # 添加 MCP 服务器
claude mcp list   # 查看所有服务器
claude mcp remove <name>  # 删除服务器
```

### 快捷键
| 快捷键 | 功能 |
|--------|------|
| `Ctrl+J` / `⌥+⏎` / `\+Enter` | 换行输入 |
| `Ctrl+R` | 搜索提示词历史 |
| `Ctrl+U` | 删除整行 |

## 引用来源
- [[../raw/Utils/Claude Code.md]]

## 关联笔记
- [[tools/intellij]] — IDE 开发 + Claude Code 辅助编程的工作流
- [[tools/git]] — `claude commit` 自动生成提交信息
- [[obsidian/obsidian-basics]] — Obsidian + Claude Code 知识库管理

## 待补充/疑问
- CLAUDE.md 的详细编写规范（rules/skills/hooks 配置）
- SKILLS 的创建和使用（自定义 Agent 能力）
- MCP 服务器的详细配置示例（文件系统、数据库、浏览器等）
- `npx ccusave@latest` 用量监控
