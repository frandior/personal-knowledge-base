---
title: Yudao 模块结构与包扫描
status: ready
aliases:
  - Yudao模块
  - yudao module
  - 包扫描
  - scanBasePackages
  - yudao模块结构
source:
  - ../raw/Back-end/Yudao Cloud.md
tags:
  - domain/yudao
  - concept/architecture
  - concept/spring-boot
---

## 核心内容

### 包扫描配置
若业务代码不在 `cn.iocoder.yudao.module.*` 包名下，需扩展扫描：
```java
@SpringBootApplication(scanBasePackages = {
    "${yudao.info.base-package}.server",
    "${yudao.info.base-package}.module",
    "xxx.xxx.xxx"  // 自定义包名
})
```

### 模块命名
- 模块前缀统一：`yudao-module-xxx`
- 对应业务：`xxx` 为业务模块名（如 `system`、`infra`、`member`）

## 引用来源
- [[../raw/Back-end/Yudao Cloud.md]]

## 关联笔记
- [[yudao/yudao-basemapperx]]
- [[yudao/yudao-mapstruct]]
- [[yudao/yudao-security]]
- [[spring/_moc|Spring 领域]]

## 待补充/疑问
- 完整模块依赖关系图
- 启动类与配置类扫描顺序
