---
title: ToB PRD 模板
aliases:
  - PRD
  - 产品需求文档
  - ToB PRD
  - 需求文档模板
  - 权限体系
  - 埋点方案
status: ready
source: [[../raw/Project Management/PRD-2B.md]]
tags:
  - domain/project-management
  - concept/prd
---

## 核心内容

### 文档结构（14 章节）
| 章节 | 核心内容 | ToB 特色 |
|------|---------|---------|
| 0. 文档信息 | 版本/状态/作者/评审人/变更记录/术语表 | 多人协作必备 |
| 1. 背景与问题 | 行业背景、痛点、目标与原则 | 要量化证据（数据/工单） |
| 2. 需求范围 | In/Out Scope、约束与假设、里程碑 | 明确"不做"比"做什么"同样重要 |
| 3. 相关方 RACI | R(负责)/A(拍板)/C(协作)/I(知会) | ToB 多团队协作 |
| 4. 用户角色场景 | 租户/角色/核心场景 | **按岗位职责定义角色，非页面权限** |
| 5. 流程对比 | As-Is → To-Be + 改进点 | 流程图 + 阻塞点 |
| 6. 需求总览 | 功能清单 + 优先级 + 依赖矩阵 | |
| 7. 详细需求 | 逐模块展开：目标→流程→规则→异常→权限→数据→埋点→验收 | **每功能点 10 段统一结构** |
| 8. 权限体系 | RBAC/ABAC 模型、权限矩阵、数据范围、审计日志 | 🔥 ToB 必备章节 |
| 9. 埋点指标 | 指标定义、事件表、漏斗与看板 | 含 ToB 通用属性规范 |
| 10. 接口集成 | API 清单、数据同步/导入导出 | |
| 11. 非功能性 | 性能/稳定性/安全/可观测性 | |
| 12. 测试验收 | 功能/权限/埋点/性能验收标准 | |
| 13. 风险依赖 | 风险矩阵 + 依赖清单 + Open Issues | |
| 14. 附录 | 原型/流程图/字段字典/权限矩阵链接 | |

### ToB PRD 关键差异点
| 维度 | ToC PRD | ToB PRD |
|------|---------|---------|
| 角色建模 | 用户画像 | **租户→组织→角色→用户** 四级模型 |
| 权限 | 简单登录态 | **RBAC + 数据范围 + 审计日志** |
| 埋点 | 用户行为漏斗 | **租户/角色分层 + 功能渗透率** |
| 数据 | 用户数据 | **多租户隔离 + 脱敏 + 合规** |
| 集成 | API 调用 | **SSO/OAuth + 数据导入导出 + SLA** |

### 权限点命名规范
推荐格式：`资源:动作`，如 `invoice:read` / `invoice:approve`

### 埋点通用属性
`tenant_id` / `user_id` / `role` / `resource_id` / `page_name` / `action_result` / `duration_ms`

## 引用来源
- [[../raw/Project Management/PRD-2B.md]]

## 关联笔记
- [[project-management/ssd]] — PRD 是 SSD 四阶段流水线的起点
- [[architecture/oauth2]] — ToB 权限体系的认证基础
- [[architecture/sso-comparison]] — 企业级 SSO 集成方案

## 待补充/疑问
- 小型团队 PRD 简化版（哪些章节可裁剪）
- PRD 评审 Checklist
