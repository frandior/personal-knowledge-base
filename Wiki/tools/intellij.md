---
title: IntelliJ IDEA
aliases:
  - IDEA
  - IntelliJ
  - IDE 配置
  - IDEA 快捷键
  - IDEA 插件
status: draft
source: [[../raw/Back-end/Intellij.md]]
tags:
  - domain/tools
  - concept/ide
---

## 核心内容

### 常用快捷键（macOS / Windows）
| 功能 | macOS | Windows |
|------|-------|---------|
| 生成构造方法/getter/setter | `Cmd + N` | `Alt + Insert` |
| 导包/快速修复 | `Alt + Enter` | `Alt + Enter` |
| 查看源码 | `Ctrl + B` | `Ctrl + B` |
| 查看方法参数 | `Cmd + P` | `Ctrl + P` |
| 自动补全变量声明 | `Cmd + Alt + V` | `Ctrl + Alt + V` |
| 整行删除 | `Cmd + Delete` | `Ctrl + Y` |
| 向下复制一行 | `Ctrl + D` | `Ctrl + D` |
| 格式化代码 | `Ctrl + Alt + L` | `Ctrl + Alt + L` |
| 批量重命名 | `Shift + F6` | `Shift + F6` |
| 重写父类方法 | `Ctrl + O` | `Ctrl + O` |
| 实现接口方法 | `Ctrl + I` | `Ctrl + I` |
| 查看类继承关系 | `Ctrl + H` | `Ctrl + H` |
| 查看类 UML 关系图 | `Ctrl + Alt + U` | `Ctrl + Alt + U` |
| 全局搜索 | `Ctrl + Shift + F` | `Ctrl + Shift + F` |
| 返回前一个页面 | `Cmd + Alt + ←` | `Ctrl + Alt + ←` |
| 方法注释模板 | `/** + Enter` | `/** + Enter` |

### 推荐配置
| 配置项 | 路径 | 说明 |
|--------|------|------|
| 代码提示不区分大小写 | Settings → Editor → General → Code Completion → 取消 Match case | 提高补全命中率 |
| 自动导入 | Settings → Editor → General → Auto Import → 勾选两项 | 减少手动导包 |
| 自动编译 | Settings → Build → Compiler → Build automatically + parallel | 热部署前提 |
| 保存自动格式化 | Settings → Tools → Actions on Save → Reformat code | 统一代码风格 |
| 文件编码 UTF-8 | Settings → Editor → File Encodings | 避免乱码 |
| serialVersionUID 提示 | Settings → Editor → Inspections → serializable class without... | Serializable 类的安全检查 |
| 取消双击 Shift | Settings → Advanced Settings → Disable double modifier key shortcuts | 避免误触全局搜索 |

### 推荐插件
| 插件 | 用途 |
|------|------|
| **Alibaba Java Coding Guidelines** | 阿里巴巴 Java 开发规范检查 |
| **MyBatisX** | 数据库 → POJO 生成，Mapper 跳转 |
| **Rainbow Brackets** | 括号颜色分层，嵌套一目了然 |
| **Translation** | 右键翻译，英文文档辅助 |
| **GenerateAllSetter** | 自动生成 setter 调用和默认值 |
| **Key Promoter X** | 快捷键使用统计与提示 |
| **CodeGlance** | 代码缩略图（类似 Sublime） |
| **any-rule** | 常用正则表达式搜索 |
| **apifox** | API 文档助手 |

### 自定义代码模板
- **后缀补全**：Settings → Editor → Postfix Completion → 自定义快捷补全（如 `.list` → `new ArrayList<>()`）
- **实时模板**：Settings → Editor → Live Templates → 自定义 Group → 添加缩写（如 `test` → `@Test` 方法模板）

### Debug 断点类型
| 断点类型 | 用途 |
|---------|------|
| 行断点 | 最常用，代码执行到该行暂停 |
| 方法断点 | 进入/退出方法时暂停 |
| 属性断点 | 字段值被读写时暂停 |
| 条件断点 | 满足表达式条件才暂停 |
| 异常断点 | 抛出指定异常时暂停 |
| 线程断点 | 指定线程执行时暂停 |

## 引用来源
- [[../raw/Back-end/Intellij.md]]

## 关联笔记
- [[java/java-oop]] — IDEA 快捷键在 Java 面向对象编码中的使用场景
- [[spring/spring-boot-autoconfig]] — Spring Boot 项目的 IDEA 配置与 DevTools 热部署
- [[ops/vim-basics]] — 命令行编辑器 vs IDE 对比

## 待补充/疑问
- macOS 快捷键基于源素材，部分可能有误（源素材混用了 Cmd/Ctrl），需实际验证
- VS Code 等其他 IDE 配置待补充
- IDEA 的 VM Options 调优（-Xms/-Xmx）待补充
