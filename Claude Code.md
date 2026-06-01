[TOC]

# 安装

## 依赖

1.  node
2.  git

## 安装
* mac
```shell
brew install --cask claude-code@latest
```
* win
```shell
winget install Anthropic.ClaudeCode
```

## 配置

> \~/.claude.json

```json
{
    "env": {
    //模型配置
        "ANTHROPIC_AUTH_TOKEN": ,
        "ANTHROPIC_BASE_URL": ,
        "ANTHROPIC_MODEL": 
    },
    //跳过地区验证
    "hasCompletedOnboarding":true
}
```
> \~/.claude/setting.json

```json
{
    //跳过域名安全检查
    "skipWebFetchPreflight": true
}
```

## 权重

Local > Project > User

# 操作

## 管理命令

*   `npx ccusave@latest`： 查看用量
*   批量任务执行： 先创建一个TASK.md文件，输入任务列表（一行一个），让AI执行

## 会话命令

| 命令               | 功能                        | 示例                                |
| ---------------- | ------------------------- | --------------------------------- |
| claude           | 启动交互模式（最常用）               | claude                            |
| claude "任务描述"    | 执行一次性任务后退出交互模式            | claude "fix the build error"      |
| claude -p "查询内容" | 执行单次查询后立即退出（适合脚本集成）       | claude -p "explain this function" |
| claude -c        | 继续当前目录的最近一次对话             | claude -c                         |
| claude -r        | 从历史中选择并恢复一次对话             | claude -r                         |
| claude commit    | 让 Claude 自动生成 Git 提交信息并提交 | claude commit                     |
| claude update    | 手动更新 Claude Code 到最新版本    | claude update                     |

## 前缀触发器

| 符号 | 类型      | 场景          |
| -- | ------- | ----------- |
| /  | Command | 执行内置命令      |
| @  | Context | 引用文件/代码/目录  |
| ！  | Bash    | 直接执行终端命令    |
| #  | Memory  | 写入CLAUDE.md |
| &  | Async   | 后台执行异步任务    |

## 执行命令

| 命令              | 解释       | 场景            |
| --------------- | -------- | ------------- |
| /clear          | 清空上下文    | 重新开始或者AI出现幻觉  |
| /reset          | 重置会话     | 切换任务          |
| /compact        | 压缩对话     | 重开对话，但保留之前记忆  |
| /cost           | 花费       | max不需要看，API需要 |
| /logout         | 登出       | 切换账号          |
| /login          | 登录       | 新安装           |
| /model          | 切换模型     | 经济性考虑         |
| /status         | 状态       | 查看当前状态        |
| /doctor         | 检测       | 检测安装状态        |
| /memory         | 查看记忆     | 执行长任务         |
| /init           | 初始化      | 新建项目          |
| /resume         | 恢复到上次对话  | 中断            |
| /docs           | 索引文档     | 参考指定文档        |
| /review         | 代码审查     | 检查git暂存区改动    |
| /tasks          | 管理后台任务   | 多任务执行         |
| /btw            | 开一个并行任务  | 执行长任务         |
| /rewind         | 开启回退选项   | 撤回任务          |
| /insights       | 输出html报告 | 总结使用习惯        |
| /loop           | 循环任务     | 需要定时执行        |
| /export         | 导出对话     | 技术会议          |
| /remote-control | 生成URL    | 远程控制          |
| /permissions    | 权限管理     | 添加规则          |

## 场景切换

> `Shfit+Tab`或者`Alt + t`

1.  `auto-accept edits on`：会自动执行，无需确认
2.  `plan mode on`：计划模式制作方案
3.  `bypass permissions on`：YOLO最高权限模式,开启方式如下：

```bash
claude --dangerously-skip-permissions
```

## 自定义命令
*   location：.claude/commands
*   命令名称.md
*   编写内容：如下
```
给代码加注释 $FILE_NAME$

1. 每行代码上方加注释
2. 注释内容需要简介，使用中文
```
*   重启claude会话
*   使用：/命令名称 参数

# 插件

## claude-hub

```bash
/plugin marketplace add jarrodwatts/claude-hud
/plugin install claude-hud
/claude-hud:setup
/claude-hud:configure
```

# MCP
*   在项目根目录下创建.mcp.json
*   复制mcp配置json
*   重启claude

| 命令             | 功能                      |
| ---------------- | ------------------------- |
| claude mcp add    | 添加一个 MCP 服务器      |
| claude mcp list    | 查看所有已配置服务器    |
| claude mcp get <name> | 查看某个服务器详情   |
| claude mcp remove <name>     | 删除服务器    |
| /mcp      | 在 Claude Code 中查看状态 / 认证 |

# RULES

# SKILLS

> find-skills

```bash
npx skills add https://github.com/vercel-labs/skills --skill find-skills
```

# 快捷键

*   换行：`Ctrl + J` 或 `⌥ + ⏎` 或者 `\+Enter`
*   搜索提示词历史：`Ctrl + R`
*   删除整行：`Ctrl + U`

# 补充

*   光标选中代码后，直接提问："帮我修复下我选中的代码"

