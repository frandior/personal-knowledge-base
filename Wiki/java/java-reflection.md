---
title: Java 反射机制
aliases:
  - 反射
  - 动态代理
  - Class 对象
  - Reflection
status: ready
source: [[../raw/Back-end/Java.md#反射]]
tags:
  - domain/java
  - concept/advanced
---

## 核心内容

**反射入口（3 种获取 Class 对象）：**
1. `Class.forName("全类名")` — 最常用
2. `对象.getClass()`
3. `类名.class`

**核心操作：**
- Constructor：`clazz.getDeclaredConstructor().newInstance()`
- Field：`clazz.getDeclaredField("name").set(obj, value)`
- Method：`clazz.getDeclaredMethod("methodName", paramTypes).invoke(obj, args)`

**动态代理：**
- JDK 动态代理：`Proxy.newProxyInstance(classLoader, interfaces, InvocationHandler)` — 目标类必须实现接口
- CGLIB：通过继承生成子类代理 — 目标类无需接口

**Spring 中的应用：** IoC 容器的 Bean 实例化（反射）、AOP 的代理（JDK 动态代理 / CGLIB）

## 引用来源
- [[../raw/Back-end/Java.md#反射]]

## 关联笔记
- [[spring/spring-ioc]] — 反射在 IoC 容器中的核心作用
- [[spring/spring-aop]] — JDK 动态代理 vs CGLIB 在 AOP 中的选择

## 待补充/疑问
- JDK17+ 的反射限制与 `--add-opens` 参数
