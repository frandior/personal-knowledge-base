---
title: 摄入报告 — 第一批高优先级
date: 2026-07-08
type: ingest
batch: 第一批（高优先级）
status: pending-review
---

## 涉及文件

| Raw 源文件 | Wiki 目标 | 操作 |
|-----------|----------|------|
| `Raw/Base/Network.md` | `Wiki/base/network.md` | 新建 |
| `Raw/Base/算法.md` | `Wiki/base/algorithms.md` | 新建 |
| `Raw/Base/面向对象.md` | `Wiki/java/java-oop.md` | 新建 |
| `Raw/Back-end/Intellij.md` | `Wiki/tools/intellij.md` | 新建 |

## 新建页面（6 个原子笔记 + 2 个 MOC）

| 页面 | 领域 | 行数 | 状态 |
|------|------|:--:|------|
| `Wiki/base/_moc.md` | 基础理论 | 28 | draft |
| `Wiki/base/network.md` | 基础理论 | 64 | draft |
| `Wiki/base/algorithms.md` | 基础理论 | 43 | draft |
| `Wiki/java/java-oop.md` | Java | 68 | draft |
| `Wiki/tools/_moc.md` | 开发工具 | 31 | draft |
| `Wiki/tools/intellij.md` | 开发工具 | 74 | draft |

## 更新页面（2 个）

| 页面 | 变更内容 |
|------|---------|
| `Wiki/java/_moc.md` | 新增 `java-oop` 原子笔记条目 |
| `Wiki/Index.md` | 新增 5 组关键词映射 + 2 个领域入口 + 6 个页面清单 |

## 变更摘要

### 1. 计算机网络基础（`base/network.md`）
- 提炼 OSI 七层模型为表格化呈现
- TCP 三次握手/四次挥手流程说明
- DNS 查询链路 + 浏览器缓存机制（强缓存 + 协商缓存）
- sendBeacon API、OPTIONS 预检请求、网络监听 API
- 标记 TCP 拥塞控制、HTTP/2/3、HTTPS 握手等为「待补充」

### 2. 算法基础（`base/algorithms.md`）
- 时间复杂度 7 个量级（O(1) → O(N!)）的场景说明
- 空间复杂度 3 个量级（O(1)/O(N)/O(N²)）
- 关联 Java 集合、B+ 树等已有笔记
- 标记排序算法、数据结构、DP 等为「待补充」（源素材仅 19 行）

### 3. Java 面向对象（`java/java-oop.md`）
- 三大特征 + 权限修饰符矩阵
- static/final/abstract 关键字对照
- 重载 vs 重写对比表
- 接口演进（JDK 8 default/static + JDK 9 private）
- 内部类 5 种速览 + instanceof 模式匹配（JDK 16+）
- JS/TS OOP 对比标记为后续前端摄入时处理

### 4. IntelliJ IDEA（`tools/intellij.md`）
- macOS/Windows 双列快捷键对照
- 推荐配置清单（7 项核心设置）
- 推荐插件清单（9 个精选插件）
- 自定义代码模板（后缀补全 + 实时模板）
- 6 种 Debug 断点类型

## 未确定项

| 问题 | 建议 |
|------|------|
| `base/algorithms.md` 内容极简 | 建议用户补充学习材料（排序算法、数据结构）后二次摄入 |
| `tools/intellij.md` macOS 快捷键 | 源素材混用 Cmd/Ctrl，部分快捷键可能不准确，需实际验证 |
| `java/java-oop.md` 是否应放 base/ | 当前选择归入 Java 域；如后续有跨语言 OOP 需求可在 base/ 建对比页 |
| JS/TS OOP 内容（源素材约 150 行） | 暂未摄入，标记为前端批次处理 |

## 符合性检查

- [x] 所有关键结论标注了 `../raw/xxx/xxx.md` 引用来源
- [x] 不确定内容已标记「待补充/疑问」
- [x] Diff 文件已生成 → `Diff/20260708-1807-wiki-ingest.diff`
- [x] Index.md 已同步更新
- [x] MOC 已同步更新
- [x] 无删除已有 Wiki 页面
- [x] 无修改 Raw/ 目录

## Diff 文件
- [[20260708-1807-wiki-ingest.diff]]
