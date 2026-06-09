---
title: MapStruct 重新编译
status: ready
aliases:
  - MapStruct
  - mapstruct
  - 编译配置
  - Convert映射
  - Build Module
source:
  - ../raw/Back-end/Yudao Cloud.md
tags:
  - domain/yudao
  - concept/java
  - concept/build
---

## 核心内容

### 编译步骤
修改 `yudao-module-xxx` 模块下的 Convert 映射类后：
1. 选中 `yudao-module-xxx` 模块
2. Build → Build Module 'yudao-module-xxx'

### 原理
MapStruct 在编译期生成映射实现代码，因此修改接口定义后需触发模块重编译，否则运行时仍使用旧的实现类。

## 引用来源
- [[../raw/Back-end/Yudao Cloud.md]]

## 关联笔记
- [[yudao/yudao-module]]
- [[yudao/yudao-basemapperx]]

## 待补充/疑问
- IntelliJ 注解处理器配置
- Maven 命令行编译：`mvn compile -pl yudao-module-xxx -am`
