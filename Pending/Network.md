### OSI七层参考模型
- 物理层(设备)
- 数据链路层（网卡MAC地址）
- 网络层(IP)
- 传输层(TCP,UDP)
- 会话层(SSL,TLS)
- 表示层(JPEG,ASCLL,DECOIC,加密)
- 应用层(HTTP,FTP,DNS,SNMP)

#### 物理层
> 设备，如网卡，网线，集线器，中继器，调制解调器

#### 数据链路层
> MAC地址 网卡上的物理地址

```shell
ipconfig
```

#### 网络层

> ip地址 网络地址

#### 传输层
> TCP 可靠性高

三次握手

客户端：发送请求带标志位SYN和序列号Seq发送服务端，证明客户端的发送能力正常
服务端：发送请求带标志位SYN、ACK和序列号Seq、Ack给客户端，证明服务器端的接收能力、发送能力正常
客户端：发送请求带标志位ACK和序列号Seq、Ack给客户，证明客户端的接收能力正常
建立连接

Http数据传输开始，完毕后释放连接

四次挥手

客户端：发送第一次挥手请求带标志位FIN、ACK和序列号Seq、Ack给服务端，客户端进入终止等待状态
服务端：收到后发送第二次挥手请求带标志位ACK和序列号Seq、Ack给客户端，进入关闭等待状态
客户端：收到后进入终止等待状态
服务端：关闭等待状态结束后，发送第三次挥手请求带标志位FIN、ACK和序列号Seq、Ack给客户端，进入最后确认状态
客户端：收到后发送第四次挥手请求带标志位ACK和序列号Seq、Ack给服务端，并进入时间止等待状态
服务端：关闭连接
客户端：关闭连接

> UDP 效率高，实时性高



#### 会话层

通信的创建、维持、终止、断开的功能

#### 表示层

机密解码功能

#### 应用层
 
http请求,DNS,SMTP,websocket,ssh

#### Url解析

> DNS查询顺序
- 浏览器DNS
- 操作系统DNS
- 本地hosts文件
- 域名服务器查询请求，顺序根域名服务器、顶级域名服务器、权威域名服务器（CDN情况下为DNS服务器，就近访问原则，自带负载均衡）

#### OPTIONS请求
> 用于获取服务器支持的通信选项

请求触发条件
- 跨域
- 自定义请求头
- 且content-type不为www-form-urlencoded、multipart/formdata、text/plain

#### 浏览器缓存
> 强缓存
- cache-control:max-age=秒数
- Expires:过期时间（GMT）
- Stutas Code:200 (form disk cache/ memory cache)

> 协商缓存
- 响应头 Last-Modified:服务器内容最后修改时间（GMT）
- 请求头 If-Modified-Since:缓存内容当前更新事件（GMT）

服务端会取If-Modified-Since比较自己的Last-Modified，同则304读缓存，否则200获取内容。

- 响应头 ETag：版本号或者hash值
- 请求头 If-None-Match：上次请求的ETag值

服务端会取If-None-Match比较自己的ETag，同则304读缓存，否则200获取内容。


#### sendBeacon

> 优点
- 不受页面卸载过程影响，确保数据传输成功；
- 异步执行，不阻塞页面关闭或跳转
- 能够发送跨域请求

> 缺点
- 只能使用post
- 携带少了数据（64kb以内）
- 无法自定义请求头
- 传输类型限制：ArrayBuffer，ArrayBuferView，Blob，DOMString，FormData，URLSearchParams
- 受广告频闭插件影响


#### 网络监听

> navigator.online

```javascript
    window.addEventListener('online',function(){
        console.log('online')
    })
```
> navigator.offline

```javascript
    window.addEventListener('offline',function(){
        console.log('offline')
    })
```

> navigator.connection

- downlink 下行速度（Mbps）
- downlinkMax 估计最大下行速度（Mbps）
- effectiveType 估计速度类型 （slow-2g，2g，3g，4g，5g等）
- rtt 发送往返时间（毫秒）
- saveData 数据节省模式
- change 事件 监听网络

```javascript
navigator.connection.addEventListener('change', function({target}) {
  console.log("网络状况切换至" + target.effectiveType);
});
```
