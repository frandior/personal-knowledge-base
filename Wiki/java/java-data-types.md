---
title: Java 数据类型
aliases:
  - 基本类型
  - 引用类型
  - 包装类
  - 自动拆装箱
  - Data Types
status: ready
source: [[../raw/Back-end/Java.md#Java 基础]]
tags:
  - domain/java
  - concept/language-basics
---

## 核心内容

**基本类型（8 种）：**
- byte(1B) / short(2B) / int(4B) / long(8B) / float(4B) / double(8B) / char(2B) / boolean(未定)
- 存储在栈上（局部变量）或堆中（实例字段）

**引用类型：**
- 类 / 接口 / 数组 / 枚举
- 变量存的是对象引用（指针），对象本身在堆上

**自动拆装箱：**
- `Integer i = 100` → `Integer.valueOf(100)`（缓存 -128~127）
- `int n = i` → `i.intValue()`
- 循环中避免拆装箱（性能损耗）

**String：**
- 不可变（final char[]），线程安全
- 字符串常量池（堆中），`new String("a")` 创建新对象
- StringBuilder（线程不安全）vs StringBuffer（线程安全，加锁）

→ 详见 [[java/jvm-memory]] — 栈/堆分配的基础

## 引用来源
- [[../raw/Back-end/Java.md#Java 基础]]

## 关联笔记
- [[java/jvm-memory]] — 基本类型 vs 引用类型在内存中的存储位置
- [[java/java-collections]] — 泛型擦除后基本类型的装箱问题

## 待补充/疑问
- 值类型（Value Type）在 Project Valhalla 中的进展
