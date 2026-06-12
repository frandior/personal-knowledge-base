[TOC]
## 环境搭建
1. [官网下载](https://obsidian.md/zh/)
2. 准备一个git仓库，最好是github or gitee，方便手机端拉取。
3. 创建一个空文件，打开Obsidian指定该文件夹为Vault工作区。
4. 构建文件结构。
```
/
├── CLAUDE.md          # 本文件 — LLM 行为规则（Schema）
├── README.md          # 仓库架构说明
├── Raw/               # 【只读】原始素材，禁止修改
│   ├── Index.md       # 关键词映射表
|   └── ...
├── Wiki/              # 【可写】LLM 维护的知识页面
│   ├── _template.md           # 原子笔记模板（aliases + 精简 frontmatter）
│   ├── Index.md               # 关键词映射表 + MOC 导航
│   ├── log.md                 # 操作日志
│   └── Domain                 # 按领域划分文件夹              
│       ├── _moc.md            # 索引文件
│       └── ...
├── Prompt/            # LLM 工作流提示词模板
│   ├── Ingest.md      # 摄入流程：Raw → Wiki
│   ├── Query.md       # 查询流程：Wiki → 回答 → 沉淀回 Wiki
│   └── Lint.md        # 校验流程：Wiki 质量检查 + 前瞻性建议
├── Diff/              # 待审核的 diff 文件（重要修改需走此目录）
├── Report/            # 校验报告输出目录
└── Clippings/         # 网页剪藏暂存
```
5. 按领域(domain)在Raw下进行创建文件进行分类
### 文档管理
详细使用步骤，请阅读[[README]]

### MCP调用

* 自带MCP：Obsidian自带的mcp，不需要额外插件，不需要启动Obsidian，但无法控制只读模式
```JSON
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": [
        "-y",
        "@mauricio.wolff/mcp-obsidian@latest",
        "<vault path>"
      ]
    }
  }
}
```
* Native MCP：可以对操作权限进行控制，但使用时要求开启Obsidian，url从插件中复制
```JSON
{
  "mcpServers": {
    "obsidian-native": {
      "type": "http",
      "url": "http://127.0.0.1:27125/sse?token=<token>"
    }
  }
}
```
* Local RESTAPI with MCP：全部操作权限，可以绑定IP，对外提供服务
```JSON
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": [
        "-y", 
        "mcp-remote",
        "http://<ip>:<port>/mcp/",
        "--header",
        "Authorization: Bearer YOUR_API_KEY"
      ]
    }
  }
}
```
### 第三方插件：
* git：版本控制，同步MacOS/Windows/Android/IOS
* Claudian：claude code GUI 实现AI自动化笔记整理
* DataView：将笔记视为数据记录，方便查询
* Advanced Tables：表格操作工具
* Local RESTAPI with MCP：操作工作区的MCP工具
* Native MCP：对外开放的查询MCP工具
### 浏览器扩展：
* Obsidian Web Clipper：爬取网页转为markdown格式的文章，存放到Clippings文件夹
### 参考文献：
* [LLM Wiki – Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
* [用 Obsidian 践行 Zettelkasten -- 打造你的第二大脑 - 知乎](https://zhuanlan.zhihu.com/p/2010790891590288674)