---
title: Java IO 流体系
aliases:
  - IO 流
  - 字节流
  - 字符流
  - NIO
  - BIO
status: ready
source: [[../raw/Back-end/Java.md#IO]]
tags:
  - domain/java
  - concept/io
---

## 核心内容

**字节流（8-bit）：** InputStream / OutputStream
- FileInputStream / FileOutputStream
- BufferedInputStream / BufferedOutputStream（带缓冲，8KB）

**字符流（16-bit）：** Reader / Writer
- InputStreamReader / OutputStreamWriter（字节→字符桥接）
- BufferedReader / BufferedWriter（readLine 特性）

**NIO（JDK1.4+）：**
- Channel：双向通道（FileChannel / SocketChannel）
- Buffer：数据的容器（ByteBuffer 等）
- Selector：多路复用（一个线程管理多个 Channel）

**BIO vs NIO vs AIO：**

| 类型 | IO 模型 | 适用场景 |
|------|---------|---------|
| BIO | 同步阻塞 | 连接数少、固定架构 |
| NIO | 同步非阻塞 | 连接数多、短连接 |
| AIO | 异步非阻塞 | 连接数多、长连接（理论好但实际应用有限） |

## 引用来源
- [[../raw/Back-end/Java.md#IO]]

## 关联笔记
- [[java/thread-pool]] — NIO 的 Reactor 模式与线程池协作
- [[java/java-reflection]] — 序列化/反序列化的反射机制

## 待补充/疑问
- AIO 在 JDK8+ 的实际应用现状
