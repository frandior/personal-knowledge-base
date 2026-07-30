---
title: "find-skills: 使用 skills 快速找到最匹配 skills"
source: "https://juejin.cn/post/7614566158142259209"
author:
  - "[[多厘]]"
published: 2026-03-08
created: 2026-07-30
description: "find-skills 解决了我们找 skills 的难题, 并且可以直接安装到 Amp, Cline, Codex, Cursor, Gemini CLI, GitHub Copilot, Kimi"
tags:
  - "clippings"
---
find-skills 解决了我们找 skills 的难题, 并且可以直接安装到 Amp, Cline, Codex, Cursor, Gemini CLI, GitHub Copilot, Kimi Code CLI, OpenCode, Claude Code 等等工具中方便复用.

以前找 skills，可能是通过他人的分享，或者自己在各种仓库中搜索亦或是搜索 [https:// skillsmp.com/](https://link.juejin.cn/?target=https%3A%2F%2Fskillsmp.com%2F "https://skillsmp.com/")

而 find-skills 只需要运行在单个 Agent 中，就可以完成 Skills 从搜索、安装到后续检查、更新的全过程。

接下来介绍如何在 Claude Code 使用 find-skills

## 安装 find-skills skill

这是 find-skills 的项目地址： [github.com/vercel-labs…](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2Fvercel-labs%2Fskills%2Ftree%2Fmain%2Fskills%2Ffind-skills "https://github.com/vercel-labs/skills/tree/main/skills/find-skills")

安装 skills

```ruby
代码解读复制代码$ npx skills
Need to install the following packages:
skills@1.4.4
Ok to proceed? (y)
```

安装 find-skills

```csharp
代码解读复制代码npx skills add https://github.com/vercel-labs/skills --skill find-skills
```

运行后，它有如下几个选项

- 选择安装的Agent (Which agents do you want to install to?)

> Amp, Cline, Codex, Cursor, Gemini CLI, GitHub Copilot, Kimi Code CLI, OpenCode, Claude Code

- 安装范围 (Installation scope)

> 全局/项目

- 安装方法(Installation method)

> **SymLink** \*\*\*\*：通过创建符号链接实现集中管理，保证单一真实来源且便于统一更新
> 
> **Copy to all agents** ：将文件直接复制到所有 Agent 节点，每个节点独立存储

![](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/df31b853d0e94717a5f0792177fff381~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5aSa5Y6Y:q75.awebp?rk3s=f64ab15b&x-expires=1785641981&x-signature=fizez0cDePBd9o0bgQ61dLNe%2Fcw%3D)

## 用 find-skills 找 skills

### npx 方式

```arduino
代码解读复制代码npx skills find "{your keyword}"
```

示例

```arduino
代码解读复制代码npx skills find "laravel package quality analysis"
```

![](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/123b64d35ca74503a325e0efda93d885~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5aSa5Y6Y:q75.awebp?rk3s=f64ab15b&x-expires=1785641981&x-signature=RG4Il4%2Fk3pa6%2BXMSFmveqRpAGGI%3D)

### agent 中

使用自然语言搜索

```shell
代码解读复制代码$ claude 
> 查找可以检测 laravel 扩展质量的技能
```

![](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/6a4c76fa47884724bbddad0cf2dc7cc0~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5aSa5Y6Y:q75.awebp?rk3s=f64ab15b&x-expires=1785641981&x-signature=yWpyneI4rfS1pTuG%2BlZUrznXP3c%3D)

- 无论你是用 npx skills find "skills关键词" 指令还是用自然语言，搜索词都尽可能细化
- 如果用英文提问的，只会搜索相关的英文关键词，但如果你用中文提问的话， 它会同时搜索中文关键词以及相关英文关键词

## 命令清单

```ruby
代码解读复制代码$ npx skills add <package>    
    添加新技能

$ npx skills remove    
    移除已安装的技能

$ npx skills list    
    列出已安装的技能

$ npx skills find [query]    
    搜索技能

$ npx skills check    
    检查更新

$ npx skills update    
    更新所有技能

$ npx skills experimental_install    
    从 skills-lock.json 恢复安装

$ npx skills init [name]    
    创建新技能

$ npx skills experimental_sync    
    从 node_modules 同步技能
```