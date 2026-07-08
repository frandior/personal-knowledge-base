---
title: 计算机网络基础
aliases:
  - 网络协议
  - OSI
  - TCP
  - UDP
  - 三次握手
  - 四次挥手
  - DNS
  - 浏览器缓存
  - 强缓存
  - 协商缓存
  - Network
status: draft
source: [[../raw/Base/Network.md]]
tags:
  - domain/base
  - concept/network
---

## 核心内容

### OSI 七层模型
| 层级 | 名称 | 核心功能 | 典型协议/设备 |
|------|------|---------|-------------|
| L1 | 物理层 | 比特流传输 | 网卡、网线、集线器、调制解调器 |
| L2 | 数据链路层 | MAC 地址寻址，帧传输 | 交换机、网桥 |
| L3 | 网络层 | IP 寻址与路由 | IP 协议、路由器 |
| L4 | 传输层 | 端到端可靠/高效传输 | TCP、UDP |
| L5 | 会话层 | 通信的创建、维持、终止 | SSL/TLS |
| L6 | 表示层 | 数据编解码、加密、压缩 | JPEG、ASCII、加密格式 |
| L7 | 应用层 | 面向用户的应用协议 | HTTP、FTP、DNS、SMTP、WebSocket、SSH |

### TCP 三次握手
1. **客户端 → SYN + Seq**：证明客户端发送能力正常
2. **服务端 → SYN + ACK + Seq + Ack**：证明服务端接收、发送能力正常
3. **客户端 → ACK + Seq + Ack**：证明客户端接收能力正常 → 连接建立

### TCP 四次挥手
1. **客户端 → FIN + ACK**：客户端进入终止等待
2. **服务端 → ACK**：服务端进入关闭等待，客户端进入终止等待
3. **服务端 → FIN + ACK**：进入最后确认状态
4. **客户端 → ACK**：进入时间等待 → 双方关闭连接

> TCP 可靠性高；UDP 效率高、实时性高（无连接、无确认机制）。

### DNS 查询顺序
浏览器 DNS 缓存 → 操作系统 DNS 缓存 → 本地 hosts 文件 → 域名服务器（根 → 顶级 → 权威）。CDN 场景下 DNS 服务器就近返回边缘节点 IP，自带负载均衡。

### 浏览器缓存机制
**强缓存**（不发起请求）：
- `Cache-Control: max-age=<秒数>`（HTTP/1.1）
- `Expires: <GMT时间>`（HTTP/1.0）
- 状态码 `200 (from disk cache / memory cache)`

**协商缓存**（发起请求，服务端判断）：
- `Last-Modified` / `If-Modified-Since`：基于文件修改时间的对比，相同返回 304
- `ETag` / `If-None-Match`：基于内容 hash 或版本号的对比，精度更高（推荐优先使用）

### OPTIONS 预检请求
触发条件：跨域 + 自定义请求头 + `Content-Type` 非以下三种：
`application/x-www-form-urlencoded`、`multipart/form-data`、`text/plain`

### sendBeacon
- **优点**：不受页面卸载影响，异步不阻塞，支持跨域
- **限制**：仅 POST，数据 ≤ 64KB，不可自定义请求头，可能被广告拦截插件阻断

## 引用来源
- [[../raw/Base/Network.md]]
- [[../raw/Base/Network.md#OSI七层参考模型]]
- [[../raw/Base/Network.md#Url解析]]

## 关联笔记
- [[architecture/oauth2]] — HTTP 协议在认证流程中的应用
- [[spring/spring-cloud-gateway]] — 网关位于 L7 应用层，基于 HTTP 路由转发
- [[database/redis-basics]] — 缓存策略的强/协商缓存 vs Redis 缓存区别

## 待补充/疑问
- TCP 拥塞控制（慢启动/拥塞避免/快速重传）待补充
- HTTP/2、HTTP/3（QUIC）待补充
- HTTPS 握手（TLS 1.2/1.3）待补充
