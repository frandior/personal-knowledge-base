[TOC]
### 1.socket.js

> websocket 类

```javascript
class WebSocketTool {
    /**
     * WebSocket客户端构造函数
     * @param {Object} config 配置项
     * @param {string} config.url 连接地址
     * @param {number} [config.reconnectInterval=3000] 重连间隔(ms)
     * @param {number} [config.maxReconnectAttempts=5] 最大重连次数
     * @param {boolean} [config.autoReconnect=true] 是否自动重连
     * @param {number} [config.heartbeatInterval=30000] 心跳间隔(ms)
     * @param {protocols} config.protocols 认证信息
     */
    constructor(config) {
      // 合并配置参数
      this.config = {
        reconnectInterval: 3000,
        maxReconnectAttempts: 5,
        autoReconnect: true,
        heartbeatInterval: 30000,
        ...config
      };
  
      // 内部状态
      this.ws = null;
      this.reconnectAttempts = 0;
      this.isManualClose = false;
      this.listeners = new Map();
      this.messageQueue = [];
      this.pingTimeout = null;
  
      // 绑定this
      this.handleOpen = this.handleOpen.bind(this);
      this.handleMessage = this.handleMessage.bind(this);
      this.handleError = this.handleError.bind(this);
      this.handleClose = this.handleClose.bind(this);
    }
  
    /**
     * 初始化WebSocket连接
     */
    connect() {
      if (this.ws && this.ws.readyState === WebSocket.OPEN) return;
  
      this.isManualClose = false;
      this.ws = new WebSocket(this.config.url,[this.config.protocols]);
  
      // 注册事件监听
      this.ws.addEventListener('open', this.handleOpen);
      this.ws.addEventListener('message', this.handleMessage);
      this.ws.addEventListener('error', this.handleError);
      this.ws.addEventListener('close', this.handleClose);
    }
  
    /**
     * 关闭连接
     */
    close() {
      this.isManualClose = true;
      this.reconnectAttempts = 0;
      this.clearHeartbeat();
      if (this.ws) {
        this.ws.close();
      }
    }
  
    /**
     * 处理连接打开事件
     */
    handleOpen() {
      this.reconnectAttempts = 0;
      this.dispatchEvent('open');
      this.flushMessageQueue();
      this.startHeartbeat();
    }
  
    /**
     * 处理消息事件
     */
    handleMessage(event) {
      try {
        const data = JSON.parse(event.data);
        this.dispatchEvent('message', data);
        
        // 处理自定义事件类型
        if (data.eventType) {
          this.dispatchEvent(data.eventType, data);
        }
      } catch (error) {
        this.dispatchEvent('parseerror', { error, raw: event.data });
      }
      
      this.resetHeartbeat();
    }
  
    /**
     * 处理错误事件
     */
    handleError(error) {
      this.dispatchEvent('error', error);
    }
  
    /**
     * 处理连接关闭事件
     */
    handleClose(event) {
      this.dispatchEvent('close', event);
      this.clearHeartbeat();
  
      if (this.shouldReconnect(event)) {
        this.reconnect();
      }
    }
  
    /**
     * 判断是否需要重连
     */
    shouldReconnect(event) {
      return !this.isManualClose && 
             this.config.autoReconnect && 
             event.code !== 1000 && // 正常关闭不重连
             this.reconnectAttempts < this.config.maxReconnectAttempts;
    }
  
    /**
     * 重连逻辑
     */
    reconnect() {
      setTimeout(() => {
        this.reconnectAttempts++;
        this.connect();
      }, this.config.reconnectInterval);
    }
  
    /**
     * 发送消息
     * @param {Object} data 发送数据
     * @param {boolean} [queueIfClosed=true] 连接未开放时是否缓存
     */
    send(data, queueIfClosed = true) {
      const message = JSON.stringify(data);
  
      if (this.isReady()) {
        this.ws.send(message);
      } else if (queueIfClosed) {
        this.messageQueue.push(message);
      } else {
        throw new Error('WebSocket is not connected');
      }
    }
  
    /**
     * 清空消息队列
     */
    flushMessageQueue() {
      while (this.messageQueue.length > 0 && this.isReady()) {
        const message = this.messageQueue.shift();
        this.ws.send(message);
      }
    }
  
    /**
     * 启动心跳检测
     */
    startHeartbeat() {
      this.pingTimeout = setInterval(() => {
        if (this.isReady()) {
          this.send({ type: 'ping' }, false);
        }
      }, this.config.heartbeatInterval);
    }
  
    /**
     * 重置心跳检测
     */
    resetHeartbeat() {
      this.clearHeartbeat();
      this.startHeartbeat();
    }
  
    /**
     * 清除心跳检测
     */
    clearHeartbeat() {
      if (this.pingTimeout) {
        clearInterval(this.pingTimeout);
        this.pingTimeout = null;
      }
    }
  
    /**
     * 判断连接状态
     */
    isReady() {
      return this.ws && this.ws.readyState === WebSocket.OPEN;
    }
  
    /**
     * 添加事件监听
     * @param {string} eventName 事件名称
     * @param {Function} callback 回调函数
     */
    on(eventName, callback) {
        if (!this.listeners.has(eventName)) {
          this.listeners.set(eventName, new Set());
        }
        this.listeners.get(eventName).add(callback);
      }
    
      /**
       * 移除事件监听
       * @param {string} eventName 事件名称
       * @param {Function} callback 回调函数
       */
      off(eventName, callback) {
        if (this.listeners.has(eventName)) {
          const callbacks = this.listeners.get(eventName);
          callbacks.delete(callback);
          if (callbacks.size === 0) {
            this.listeners.delete(eventName);
          }
        }
      }
    
      /**
       * 触发事件
       * @param {string} eventName 事件名称
       * @param {*} data 传递数据
       */
      dispatchEvent(eventName, data) {
        if (this.listeners.has(eventName)) {
          this.listeners.get(eventName).forEach(cb => {
            try {
              cb(data);
            } catch (err) {
              console.error(`WebSocket ${eventName} handler error:`, err);
            }
          });
        }
      }
  }
```
```javascript
// 使用示例
const ws = new WebSocketTool({
  url: 'wss://api.example.com/ws',
  reconnectInterval: 5000,
  maxReconnectAttempts: 3,
  heartbeatInterval: 25000
});

// 监听事件
ws.on('open', () => {
  console.log('WebSocket connected');
});

ws.on('message', (data) => {
  console.log('Received:', data);
});

ws.on('close', (event) => {
  console.log('Connection closed', event);
});

// 发送消息
ws.send({ type: 'getStatus' });
```
> sse类

```javascript
import EventSourcePolyfill from 'eventsource-polyfill';
class SSETool {
    /**
     * SSE客户端构造函数
     * @param {Object} config 配置项
     * @param {string} config.url 请求地址
     * @param {Object} [config.headers] 自定义请求头
     * @param {number} [config.retryInterval=3000] 重连间隔(ms)
     * @param {number} [config.maxRetries=Infinity] 最大重试次数
     * @param {Object} [config.otherFields] 其他EventSource配置项
     */
    constructor(config) {
      // 合并配置参数
      this.config = {
        retryInterval: 3000,
        maxRetries: Infinity,
        ...config,
        otherFields: {
          withCredentials: false,
          ...config.otherFields
        }
      };
  
      // 内部状态
      this.eventSource = null;
      this.reconnectAttempts = 0;
      this.isManualClose = false;
      this.listeners = new Map();
  
      // 绑定this
      this.handleMessage = this.handleMessage.bind(this);
      this.handleError = this.handleError.bind(this);
      this.handleOpen = this.handleOpen.bind(this);
    }
  
    /**
     * 初始化事件源
     */
    connect() {
      if (this.eventSource) return;
  
      this.isManualClose = false;
      this.eventSource = new EventSourcePolyfill(
        this.config.url,
        {
          headers: this.config.headers,
          ...this.config.otherFields
        }
      );
  
      // 注册基础事件
      this.eventSource.addEventListener('open', this.handleOpen);
      this.eventSource.addEventListener('error', this.handleError);
      this.eventSource.addEventListener('message', this.handleMessage);
    }
  
    /**
     * 关闭连接
     */
    close() {
      this.isManualClose = true;
      this.reconnectAttempts = 0;
      if (this.eventSource) {
        this.eventSource.close();
        this.eventSource = null;
      }
    }
  
    /**
     * 处理打开连接事件
     */
    handleOpen() {
      this.reconnectAttempts = 0;
      this.dispatchEvent('open');
    }
  
    /**
     * 处理消息事件
     * @param {MessageEvent} event 
     */
    handleMessage(event) {
      try {
        const data = JSON.parse(event.data);
        this.dispatchEvent('message', data);
        // 处理自定义事件类型
        if (data.eventType) {
          this.dispatchEvent(data.eventType, data);
        }
      } catch (error) {
        this.dispatchEvent('parseerror', { error, raw: event.data });
      }
    }
  
    /**
     * 处理错误事件
     * @param {Event} error 
     */
    handleError(error) {
      this.dispatchEvent('error', error);
      
      if (this.isManualClose) return;
  
      if (this.eventSource.readyState === EventSourcePolyfill.CLOSED) {
        this.reconnect();
      }
    }
  
    /**
     * 重连逻辑
     */
    reconnect() {
      if (this.reconnectAttempts >= this.config.maxRetries) {
        this.dispatchEvent('maxretries', this.reconnectAttempts);
        return;
      }
  
      setTimeout(() => {
        this.reconnectAttempts++;
        this.connect();
      }, this.config.retryInterval);
    }
  
    /**
     * 添加事件监听
     * @param {string} eventName 事件名称
     * @param {Function} callback 回调函数
     */
    on(eventName, callback) {
      if (!this.listeners.has(eventName)) {
        this.listeners.set(eventName, new Set());
      }
      this.listeners.get(eventName).add(callback);
    }
  
    /**
     * 移除事件监听
     * @param {string} eventName 事件名称
     * @param {Function} callback 回调函数
     */
    off(eventName, callback) {
      if (this.listeners.has(eventName)) {
        const callbacks = this.listeners.get(eventName);
        callbacks.delete(callback);
        if (callbacks.size === 0) {
          this.listeners.delete(eventName);
        }
      }
    }
  
    /**
     * 触发事件
     * @param {string} eventName 事件名称
     * @param {*} data 传递数据
     */
    dispatchEvent(eventName, data) {
      if (this.listeners.has(eventName)) {
        this.listeners.get(eventName).forEach(cb => {
          try {
            cb(data);
          } catch (err) {
            console.error(`SSE ${eventName} handler error:`, err);
          }
        });
      }
    }
  }
```
```javascript
const sse = new SSETool({
  url: '/sse-endpoint',
  headers: {
    'Authorization': 'Bearer your-token'
  },
  retryInterval: 5000,
  maxRetries: 5
});

// 监听消息
sse.on('message', (data) => {
  console.log('Received message:', data);
});

// 监听自定义事件
sse.on('statusUpdate', (data) => {
  console.log('Status updated:', data);
});

// 监听错误
sse.on('error', (err) => {
  console.error('SSE Error:', err);
});

// 开始连接
sse.connect();
```

### 2. 防抖函数

```
/**
 * @description: 防抖函数：函数被触发 n 秒后再执行回调，如果在这 n 秒内又被触发，则重新计时
 * @param {Function} fn 要执行的函数
 * @param {Number} wait  wait毫秒后执行回调
 * @param {*} ...arr 传递给fn的参数
 */
function debounce(fn, wait, ...arr) {
  let timer = null;
  return () => {
    if (timer) {
      // 如果有一个函数在等待执行 清除定时器 下面重新计时
      clearTimeout(timer);
      timer = null; // 清空timer 下次重启定时器
    }
    // 设定时器/重置定时器
    timer = setTimeout(() => {
      fn(...arr); // wait时间后 执行回调 期间再触发debounce 需要重新等待
    }, wait);
  };
}
// 要防抖的函数
let actionFn = function(a, b) {
  console.log('回调', a, b);
};
setInterval(debounce(actionFn, 500, 'actionFn参数1', '参数2'), 1000); // 第一次在1500ms后触发，之后每1000ms触发一次
setInterval(debounce(actionFn, 2000), 1000); // 还没执行就一直重复触发,不会执行
```
### 3. 节流函数

```
/**
 * @description: 节流函数：规定一个单位时间，在这个单位时间内，只能有一次触发事件的回调函数执行
 * @param {Function} fn 要执行的函数
 * @param {Number} gapTime  单位时间
 * @param {*} ...arr 传递给fn的参数
 */
function throttle(fn, gapTime, ...arr) {
  let last = 0; // 上次执行时间 第一次马上执行
  return () => {
    let nowTime = Date.now(); // 当前时间
    // 当前时间-上次执行的时间是否超过间隔时间 就执行回调
    if (nowTime - last > gapTime) {
      fn(...arr); // ...arr为fn的参数
      last = nowTime; // 重置上次执行时间为当前时间 方便下次执行
    }
  };
}
let actionFn = (a, b) => {
  console.log('回调', a, b); // 要执行的函数
};
setInterval(throttle(actionFn, 1000, 'actionFn参数1', '参数2'), 10);
// 每隔10毫秒都会触发一次throttle，每隔一秒触发一次actionFn回调(1秒内再次触发被丢弃)

```
```
```
### 4. input框被键盘遮挡

    document.querySelector('#inputId').scrollIntoView();

### 5. 函数柯里化

```javascript
function curry(fn){
    if(fn.length <= 1) return fn;
    const generator = (...args) => {
        if(fn.length === args.length) {
            return fn(...args)
        }else{
            return (...arg2) => {
                return generator(...args,...args2)
            }
        }
    }
    return generator
}

let add = (a,b,c,d) => a + b + c + d
cost curriedAdd = curry(add)
curriedAdd(1)(2)(3)(4)
```

### 6. 高阶函数处理列表对象computed问题

> 

```typescript
import { computed, type ComputedRef } from "vue";

/**
 * 创建带有缓存功能的 computed 工厂函数
 * @param fn 需要缓存的计算函数
 * @param options 配置选项
 * @returns 带有缓存功能的 useComputed 函数
 */
export function createUseComputed<T extends (...args: any[]) => any>(
  fn: T,
  options: {
    maxSize?: number; // 最大缓存数量
    hash?: (args: Parameters<T>) => string; // 自定义哈希函数
  } = {}
) {
  type Args = Parameters<T>;
  type Result = ComputedRef<ReturnType<T>>;

  const {
    maxSize = 100,
    hash = (args: Args) => JSON.stringify(args)
  } = options;

  const cache = new Map<string, Result>();

  return function useComputed(...args: Args): Result {
    // 生成缓存键
    const key = hash(args);

    // 如果缓存中存在则直接返回
    if (cache.has(key)) {
      return cache.get(key)!;
    }

    // 如果缓存超过最大大小，清空缓存
    if (cache.size >= maxSize) {
      cache.clear();
    }

    // 创建新的 computed 属性
    const result = computed(() => fn(...args));

    // 将结果存入缓存
    cache.set(key, result);

    return result;
  };
}
```
> 使用方法

```typescript
// 使用对象参数并自定义哈希函数
const useUserFullname = createUseComputed(
  (user: { firstName: string; lastName: string }) => 
    `${user.firstName} ${user.lastName}`,
  {
    maxSize: 50,
    hash: (user) => `${user.firstName}|${user.lastName}`
  }
);

const name = useUserFullname({ firstName: "John", lastName: "Doe" });
```

### 7. Math.floor和parseInt

```javascript
//范围[0,1)
Math.random()
//Math.floor向下取整
Math.floor(-2.5) //-3
//parseInt向零取整
parseInt(-2.5) //-2
```

### 8.圈复杂度  V(G)

> Cyclomatic Complexity 越大越难测试和维护

| 圈复杂度  | 代码状况   | 可测性  |
| :---- | :----- | :--- |
| 1-10  | 清晰，结构化 | 高    |
| 10-20 | 复杂     | 中    |
| 20-30 | 非常复杂   | 低    |
| >30   | 不可读    | 不可测/ |

```javascript
// .eslintrc.json
{
	"rules":{
		"complexity":["error",10] //设置难度系数
	}
}
```
### 9.umd规范
通过检测当前环境来决定使用哪种模块加载方式。它首先检查是否支持AMD（Asynchronous Module Definition），如果支持则使用AMD方式加载；如果不支持AMD，则检查是否支持CommonJS，如果支持则使用CommonJS方式加载；如果都不支持，则将模块暴露为全局变量。
```javascript
(function (root, factory) {
    if (typeof define === 'function' && define.amd) {
        // AMD
        define([], factory);
    } else if (typeof module === 'object' && module.exports) {
        // CommonJS
        module.exports = factory();
    } else {
        // 全局变量
        root.myLibrary = factory();
    }
}(this, function () {
    // 模块代码
    function myFunction() {
        console.log('Hello, UMD!');
    }
    return myFunction;
}));
```
