[TOC]
### 结构
| 类型          | 例子                    | 等级  |
| ----------- | --------------------- | --- |
| `String`    | hello world           | 基本  |
| `Hash`      | {name:"Jack",age:21}  | 基本  |
| `List`      | \[A-> B-> C]          | 基本  |
| `Set`       | {A,B,C}               | 基本  |
| `SortedSet` | {A:1,B:2,C:3}         | 基本  |
| `GEO`       | {A:(120.3,30.5)}      | 高级  |
| `BitMap`    | 011011010111101010111 | 高级  |
| `HyperLog`  | 011011010111101010111 | 高级  |


### 登录
```bash
## 带账号密码
redis-cli -h <IP> -p <port:6379> -a <password>
## 分开输入
redis-cli -h <IP> -p <port:6379>
AUTH <password>
## 集群模式
redis-cli -c <IP> -p <port:6379>
```
### 命令

> key规范 <项目名>:<业务名>:<类型>:\<ID>

| 命令                                    | 说明                                       | 适用类型      | 例子                                                                          |
| ------------------------------------- | ---------------------------------------- | --------- | --------------------------------------------------------------------------- |
| `KEYS`                                | 遍历Key,可以模糊查询                             | *         | KEYS a*                                                                     |
| `DEL`                                 | 删除可多个,返回删除个数                             | *         | DEL \<key> [\<key>...]                                                      |
| `EXISTS`                              | 判断是否存在                                   | *         | EXISTS \<key>                                                               |
| `EXPIRE`                              | 设置有效时间（秒）                                | *         | EXPIRE \<key> \<second>                                                     |
| `TTL`                                 | 查看有效时间（秒）                                | *         | TTL \<key>                                                                  |
| `SET`                                 | 存   可加nx，同SETNX<br>      可加ex <秒>，同SETEX | String    | SET \<key> \<value> nx<br>SET \<key> \<value> ex \<seconds>                 |
| `GET`                                 | 取                                        | String    | GET \<key>                                                                  |
| `MSET`                                | 批量设置                                     | String    | MSET \<key> \<value>                                                        |
| `INCR`                                | 整数自增                                     | String    | INCR \<key>                                                                 |
| `INCRBY`                              | 整数增加指定步长，可负数                             | String    | INCRBY \<key> \<increment>                                                  |
| `INCRBYLOAT`                          | 浮点数增加指定步长                                | String    | INCRBYLOAT \<key> \<increment>                                              |
| `SETNX`                               | 新增键值对，key必须不存在（常用互斥锁）                    | String    | SETNX \<key> \<value>                                                       |
| `SETEX`                               | 新增键值对并设置时效                               | String    | SETEX \<key> \<seconds> \<value>                                            |
| `HSET`                                | 存， 键 字段 值                                | Hash      | HSET \<key> \<field> \<value>                                               |
| `HGET`                                | 取一个字段或者所有字段值                             | Hash      | HGET \<key> \<field>                                                        |
| `HMSET`                               | 批量添加一个hash类型key的多个field值                 | Hash      | HMSET \<key> \<field> \<value> [\<field> \<value>...]                       |
| `HMGET`                               | 批量获取一个hash类型key的多个field值                 | Hash      | HGET \<key> \<field> [\<field>...]                                          |
| `HMGETALL`                            | 获取一个hash类型key的值                          | Hash      | HMGETALL \<key>                                                             |
| `HKEYS`                               | 获取一个hash类型key的所有field                    | Hash      | HKEYS \<key>                                                                |
| `HVALUES`                             | 获取一个hash类型key的所有value                    | Hash      | HVALUES \<key>                                                              |
| `HINCRYBY`                            | 指定字段增加指定步长，可负数                           | Hash      | HINCRYBY \<key>\<field>\<increment>                                         |
| `HSETNX`                              | 新增hash类型key的field值，field必须不存在            | Hash      | HSETNX \<key> \<field> \<value>                                             |
| `LPUSH`                               | 列表左侧插入数据                                 | List      | LPUSH \<key> \<element> \<element>...]                                      |
| `RPUSH`                               | 列表右侧插入数据                                 | List      | RPUSH \<key> \<element> [\<element>...]                                     |
| `LPOP`                                | 列表左侧删除并返回数据                              | List      | LPOP \<key>                                                                 |
| `RPOP`                                | 列表右侧删除并返回数据                              | List      | RPOP \<key>                                                                 |
| `LRANGE`                              | 列表返回指定下标区间内的数据                           | List      | LRANGE \<key> \<start>\<end>                                                |
| `BLPOP`                               | 类似LPOP，未获取到时，阻塞并等待指定时间                   | List      | BLPOP \<key> \<seconds>                                                     |
| `BRPOP`                               | 类似RPOP，未获取到时，阻塞并等待指定时间                   | List      | BRPOP \<key> \<seconds>                                                     |
| `SADD`                                | 向Set中添加一个或者多个元素                          | Set       | SADD \<key> \<memeber>\<member\>...]                                        |
| `SREM`                                | 移除Set中的指定元素                              | Set       | SREM \<key> \<memeber> \\<member\>...]                                      |
| `SCARD`                               | 返回Set元素个数                                | Set       | SCARD \<key>                                                                |
| `SISMEMBER`                           | 判断元素是否存在于Set                             | Set       | SISMEMBER \<key> \<memeber>                                                 |
| `SMEMBERS`                            | 获取Set中所有元素                               | Set       | SMEMBERS  \<key>                                                            |
| `SINTER`                              | 获取多个Set的交集                               | Set       | SINTER \<key>  [\<key\>...]                                                 |
| `SDIFF`                               | 获取多个Set的差集                               | Set       | SDIFF \<key>  [\<key\>...]                                                  |
| `SUNION`                              | 获取多个Set的并集                               | Set       | SUNION \<key>  [\<key\>...]                                                 |
| `ZADD`                                | 添加一个或多个元素，已存在则更新score                    | SortedSet | ZADD \<key\> \<score\> \<member\> [\<score\> \<member\>...]                 |
| `ZREM`                                | 删除指定元素                                   | SortedSet | ZREM \<key\> \<member\> [\<member\>...]                                     |
| `ZSCORE`                              | 获取指定元素的score值                            | SortedSet | ZSCORE \<key\> \<member\>                                                   |
| `ZRANK`<br>`ZREVRANK`                 | 获取指定元素的排名（升序/降序）                         | SortedSet | ZRANK \<key\> \<member\>                                                    |
| `ZCARD`                               | 获取元素个数                                   | SortedSet | ZCARD \<key\>                                                               |
| `ZCOUNT`                              | 统计score在给定范围内的元素个数                       | SortedSet | ZCOUNT \<key\> \<min\> \<max\>                                              |
| `ZINCRBY`                             | 指定元素自增，步长为increment值                     | SortedSet | ZINCRBY \<key\> \<increment\> \<member\>                                    |
| `ZRANGE`<br>`ZREVRANGE`               | 按score排序后获取指定排名范围内的元素(升序/降序）             | SortedSet | ZRANGE \<key\> \<start\> \<stop\>                                           |
| `ZRANGEBYSCORE`<br>`ZREVRANGEBYSCORE` | 按score排序后获取指定score范围内的元素(升序/降序）          | SortedSet | ZRANGEBYSCORE \<key\> \<min\> \<max\> \[WITHSCORES\] \[LIMIT OFFSET COUNT\] |
| `ZDIFF`                               | 求差集                                      | SortedSet | ZDIFF \<key\> [\<key\>...]                                                  |
| `ZINTER`                              | 求交集                                      | SortedSet | ZINTER \<key\> [\<key\>...]                                                 |
| `ZUNION`                              | 求并集                                      | SortedSet | ZUNION \<key\> [\<key\>...]                                                 |

### SpringDataRedis

| API                           | 返回值类型           | 说明              |
| ----------------------------- | --------------- | --------------- |
| `redisTemplate.opsForValue()` | ValueOperations | 操作String类型数据    |
| `redisTemplate.opsForHash()`  | HashOperations  | 操作Hash类型数据      |
| `redisTemplate.opsForList()`  | ListOperations  | 操作List类型数据      |
| `redisTemplate.opsForSet()`   | SetOperations   | 操作Set类型数据       |
| `redisTemplate.opsForZSet()`  | ZSetOperations  | 操作SortedSet类型数据 |
| `redisTemplate`               |                 | 通用的命令           |
#### RedisTemplate的两种序列化实践方案：

方案一：

1. 自定义RedisTemplate
2. 修改RedisTemplate的序列化器为GenericJackson2JsonRedisSerializer

方案二：

1. 使用StringRedisTemplate
2. 定义序列化工具ObjectMapper
3. 写入Redis时，使用writeValueAsString把对象序列化为JSON
4. 读取Redis时，适用readValue把读取到的JSON反序列化为对象

### 缓存更新策略

1. 低一致性需求：redis使用自带的内存回收和超时删除淘汰机制；
2. 高一一致性需求：主动更新，并以超时删除兜底；
	* 读操作：缓存命中直接返回，未命中则查库并写入缓存，设定超时时间；
	* 写操作：使用事务先写入数据库，再删缓存，确保原子性；

### 缓存穿透

缓存穿透是指客户端请求的数据在缓存中和数据库中都不存在，这样缓存永远不会生效，这些请求都会打到数据库。

解决方案:
1. 缓存空对象：null表示不存在，”“表示设置缓存的空值并使用短过期时间。
2. 布隆过滤器

### 缓存雪崩

指在同一时段大量的缓存key同时失效或者Redis服务宕机，导致大量请求到达数据库，带来巨大压力。
解决方案:
* 给不同的Key的TTL添加随机值
* 利用Redis集群提高服务的可用性
* 给缓存业务添加降级限流策略（Gateway + Sentinel）
* 给业务添加多级缓存（j-cache）

### 缓存击穿
也叫热点Key问题，就是一个被高并发访问并且缓存重建业务较复杂的key突然失效了，无数的请求访问会在瞬间给数据库带来巨大的冲击。

解决方案:
1. 互斥锁：先请求的线程获取互斥锁，后进的线程等待。
2. 逻辑过期：在value中存一个过期时间。先进的线程先判断是否过期，是则新开线程并获取互斥锁更新缓存信息，自己则返回过期信息，后进的线程获取互斥锁失败也返回过期信息。

### 分布式锁
> 满足分布式系统或者集群模式下多进程可见并互斥的锁

|     | MySQL           | Redis          | Zookeeper        |
| --- | --------------- | -------------- | ---------------- |
| 互斥  | 利用mysql本身的互斥锁机制 | 利用setnx这样的互斥命令 | 利用节点的唯一性和有序性实现互斥 |
| 高可用 | 好               | 好              | 好                |
| 高性能 | 一般              | 好              | 一般               |
| 安全性 | 断开连接，自动释放锁      | 利用锁超时时间，到期释放   | 临时节点，断开连接自动释放    |
#### 基于Redis的分布式锁
* 获取锁：`SET lock thread1 NX EX 10`
* 释放锁：`DEL key`

#### LUA脚本
> 保证判断线程操作和释放锁操作的一致性

unlock.lua
```LUA
if(redis.call('GET',KEYS[1]) == AGV[1]) then 
	return redis.call('del',KEYS[1])
end
return 0
```
使用
```java
private static final DefaultRedisScript<Long> UNLOCK_SCRIPT;  
  
static {  
    UNLOCK_SCRIPT = new DefaultRedisScript<>();  
    UNLOCK_SCRIPT.setLocation(new ClassPathResource("unlock.lua"));  
    UNLOCK_SCRIPT.setResultType(long.class);
}

stringRedisTemplate.execute(UNLOCK_SCRIPT,Collections.singletonList(KEY),VALUE)
```


### Redisson
#### 分布式锁原理：

- **可重入**：利用hash结构记录线程id和重入次数
- **可重试**：利用信号量和PubSub功能实现等待、唤醒，获取锁失败的重试机制
- **超时续约**：利用watchDog，每隔一段时间（`releaseTime / 3`），重置超时时间
#### 锁类型
* 不可重入锁
* 可重入锁：可多次获取锁并累加值，释放锁得值等于0，否则值减一。
* 公平锁：可重入锁的一种，按顺序获取锁。
* 联锁：多个redis服务组成的，所有节点成功才算成功
* 红锁
* 读写锁
* 信号量
* 可过期信号量
* 闭锁

### 消息队列
* List消息队列：持久化，有序，只能单通道，移除消息后未处理会数据丢失
* 发布订阅（PubSub）：一对多，不支持持久化，消息堆积有上限，数据丢失
* Stream消息队列：可回溯，一对多，阻塞，可能漏读
	* XREADGRUOUP： 无漏读风险，有消息确认机制
```java
XADD key [NOMKSTREAM] [LIMIT count] *|ID field value ...
//发送消息 NOMKSTREAM：不自动创建，count：队列长度，*：自动创建

XREAD [COUNT count] [BLOCK milliseconds] STREAMS key key [key...] ID [ID...]
// count：查询最大数量，BLOCK milliseconds：无消息时最长等待时间，NOACK：自动确认，STREAMS key：队列名，ID:0第一个消息，$最后一个消息

XGROUP CREATE key groupName ID[0|$] [MKSTREAM]
//key:队列名称，groupName:组名，ID：0第一个消息，$最后一个消息，MKSTREAM：自动创建队列

XGROUP DESTORY key groupName
// 删除指定消费组

XGROUP CREATECONSUMER key groupName consumerName
// 添加消费者到指定消费组

XGROUP DELCONSUMER key groupName consumerName
// 删除消费组中的消费者

XREADGROUP GROUP group consumer [COUNT count] [BLOCK milliseconds] [NOACK] STREAMS key [key...] ID [ID...] 
// group：消费组名，consumer：消费者名，count：查询最大数量，BLOCK milliseconds：无消息时最长等待时间，NOACK：自动确认，STREAMS key：指定队列名称，ID：">"下个未消费消息 | 0 pengding-list第一个消息

XACK key group ID
// 确认消息

XPENDING key group min max count
// 读取pending-list
```

### GEO

| 命令             | 举例                                                                                                 | 说明                                            |
| -------------- | -------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| GEOADD         | GEOADD \<key\> \<longitude\> \<latitude\> \<member\>                                               | 添加地理信息，包含经度（longitude）、纬度（latitude）、值（member） |
| GEODIST        | GEODIST \<key\> \<member\> \<member\>                                                              | 计算两点间距离                                       |
| GEOHASH        | GEOHASH \<key\> \<member\>                                                                         | 指定member坐标转为hash字符串                           |
| GEOPOS         | GEOPOS \<key\> \<member\>                                                                          | 返回member坐标                                    |
| GEOSEARCH      | GEOSEARCH \<key\> FROMLONLAT \<longitude\> \<latitude\> BYRADIUS \<radiusValue\> \<unit\> WITHDIST | 指定范围（圆形或矩形）内搜索member，并按距离排序                   |
| GEOSEARCHSTORE |                                                                                                    | 同上，但结果存储到指定key                                |

### BITMAP

| 命令          | 举例                                 | 说明                         |
| ----------- | ---------------------------------- | -------------------------- |
| SETBIT      | SETBIT \<key> \<offset> \<value>   | 向指定位置插入0或1                 |
| GETBIT      | GETBIT \<key> \<offset>            | 获取指定位置的bit值                |
| BITCOUNT    | BITCOUNT \<key>                    | 统计BitMap中值为1的bit位数         |
| BITFIRLD    | BITFIRLD \<key> \[GET TYPE offset] | 操作（增改查）BitMap中bit数组中指定位置的值 |
| BITFIRLD_RO |                                    | 获取BitMap中bit数组，返回十进制       |
| BITOP       |                                    | 多个BitMap做位运算               |
| BITPOS      | BITPOS \<key> \<value>             | 查找bit数组中指定范围内第一个0或1出现的位置   |
### HLL
> 类似SET，内存占用小，但有测量误差，不到1%。

| 命令      | 举例                        | 说明  |
| ------- | ------------------------- | --- |
| PFADD   | PFADD \<key> \<value> ... | 插入  |
| PFCOUNT | PFCOUNT \<key>            | 统计  |
| PFMERGE |                           |     |

## 部署

### 存储方式
#### RDB
> 数据写入磁盘
```txt
# 关闭
save ""
# 多少秒至少触发多少次
save <seconds> <times>
```
* 停机立即触发
* 可配置触发规则
* 两次RDB之间有可能导致数据丢失
#### AOF
> 命令追加日志
```txt
# 打开
appendonly yes
# 配置文件名称
appendfilename "appendonly.aof"
# 写完命令放缓冲区，每秒去取出后写道AOF文件
appendsync everysec
```
* bgrewriteaof：多次同一个key的操作，保留最后一个。
```txt
# 与上次相比文件体积增长100%
auto-aof-rewrite-percentage 100
# 触发重写的最小体积 
auto-aof-rewrite-min-size 64mb 
```
### 主从模式
> 5.0之前使用slaveof，之后是replicaof
* 临时
``` redis
# 从节点
slaveof <masterip> <masterport>
```
* 永久 redis.cofig
```txt
slaveof <masterip> <masterport>
```
* 查看当前节点状态
```redis
INFO replication
```
#### 全量同步流程
* slave节点请求增量同步；
* mater节点判断replid是不一致的，拒绝增量同步；
* master节点将完整内存数据生成RDB，发送到slave；
* slave节点清空本地数据，加载RDB；
* maste节点r将RDB期间的命令记录在repl_baklog中，并持续将log中的命令发送给slave；
* slave节点接收到命令，保持与master同步；
#### 增量同步
> repl_baklog有大小限制，超出会覆盖最早的数据
* slave节点请求增量同步；
* mater节点判断replid是一致的，准备增量同步；
* master节点从repl_baklog获取记录的offset后的数据并发送给slave节点；
* slave节点接收到命令，保持与master同步；
#### 哨兵（Sentinel）
> 监控master节点，master宕机后或将一个slave提升为master，故障恢复后也是以新的master为主节点，并通知其他slave节点。

* 多个sentinel实例ping redis实例，超出阈值的响应超时则判定服务下线；
* 根据响应时间阈值筛选合格slave节点，再查slave-priority和offset，最后比ID；

```txt
# sentinel.conf
port <port>
sentinel announce-ip <ip>
sentinel monitor <自定义主节点名称> <masterip> <masterport> <判定下线的阈值>
sentinel down-after-milliseconds  <自定义主节点名称> <响应毫秒数阈值>
sentinel failover-timeout <自定义主节点名称> <主节点转移的超时毫秒数>
dir "<工作路径>"
```
```linux
# 启动
redis-sentinel <路径>/sentinel.conf
```
```yaml
spring:
	redis:
		sentinel:
			master: <自定义名称>
			nodes: 
				- <ip>:<port>
				- <ip>:<port>
				- <ip>:<port>
```
ReadFrom:
* MASTER：从master读；
* MASTER_PREFERRED：优先master，其次replica；
* REPLICA：从replica读；
* REPLICA_PREFERRED：优先replica，其次master；
```java
# Application.java
@SpringBootApplication
public class Application {
	public static void main(String[] args) {
		SpringApplication.run(RedisDemoApplication.class, args);
	}
	@Bean
	public LettuceclientconfigurationBuildercustomizer clientConfigurationBuildercustomizer (){
		return  clientConfigurationBuilder -> clientConfigurationBuilder. readFrom(ReadFrom.REPLICA_PREFERRED);
	}
}
```
### 分片集群

```txt
# redis.config

port <port>
#开启集群功能
cluster-enabled yes
#集群的配置文件名称，不需要我们创建，由redis自己维护
cluster-config-file <path>/nodes.conf
#节点心跳失败的超时时间
cluster-node-timeout 5000
#持久化文件存放目录
dir <path>
#绑定地址
bind 0.0.0.0
#让redis后台运行
daemonize yes
#注册的实例ip
replica-announce-ip <ip>
#保护模式
protected-mode no
#数据库数量
databases 1
#日志
logfile <path>/run.log
```
```linux
# 启动集群  主从配置数:1表示1比1 
redis-cli --cluster create --cluster-replicas <主从配置数> <ip>:<port> <ip>:<port> ...
```
```linux
# 添加主节点
redis-cli --cluster add-node <ip>:<port> <存在的ip>:<存在的port>
# 添加从节点
redis-cli --cluster add-node <ip>:<port> <存在的ip>:<存在的port> --cluster-slave --cluster-master-id <主节点id>
```
```yaml
spring:
	redis:
		cluster:
			nodes: 
				- <ip>:<port>
				- <ip>:<port>
				- <ip>:<port>
```
#### 散列插槽
> redis会平均分配16383格插槽（hash slot）,会根据key的有效部分计算插槽值，从而分配存放节点。

*  无{}，整个key是有效部分
```redis
set num 123
```
* 有{}且包含至少一个字符，{}中的字符为有效部分
```redis
set {num}value 123
```
```linux
# 分配插槽
redis-cli --cluster reshard
```
#### 手动故障转移

```redis
CLUSTER FAILOVER
```

### 冷启动
#### 配置
```java
// Config/RedisHandler.java

@Component
public class RedisHandler implements InitializingBean {
	@Autowired
	private StringRedisTemplate stringRedisTemplate;
	
	@Autowired
	private ItemService itemService;
	
	@Autowired
	private StockService stockService;
	
	private static final ObjectMapper MAPPER = new ObjectMapper();
	
	@Override
	public void afterPropertiesSet() throws Exception {
		
		List<Item> itemList = itemService.List();
		for(Item item : itemList){
			String json = MAPPER.writeValueAsString(item);
			stringRedisTemplate.opsForValue().set("item:id:" + item.getId(),json)
		}
	
		List<Stock> stockList = stockService.List();
		for(Stock stock : stockList){
			String json = MAPPER.writeValueAsString(stock);
			stringRedisTemplate.opsForValue().set("stock:id:" + stock.getId(),json)
		}
	}
	
	public void saveItem(Item item){
		try {
			String json = MAPPER.writevalueAsString(item);
			stringRedisTemplate.opsForValue().set("item:id:" + item.getId(), json);
		} catch (JsonProcessingException e) {
			throw new RuntimeException(e);
		}
	}
		
	public void deleteItemById(Long id) {
		stringRedisTemplate.delete( key: "item:id:" + id);
	}
}
```

### 键值设计

#### 基本格式

```
[业务名称]:[数据名称]:[id]
```
#### BigKey
* STRING key value ≥ 10KB
* ZSET key value zcard ≥ 1000
* HASH key value getBytes ≥ 100M
#### 查询方案
* 查询最大项
```linux
redis-cli -a <password> --bugkeys
```
* 扫描
```redis
scan cursor [key匹配规则] [每次扫描的数量] [key类型]
```
* RDB分析：[Redis-Rdb-Tools](https://github.com/sripathikrishnan/redis-rdb-tools.gi)

* 网络监控（云服务）

#### 异步删除(≥4.0)
```redis
unlink <key>
```
#### 拆分
* 设置zipList阈值为1000
```redis
config set hash-max-ziplist-entries 1000
```
* 针对id进行%，目标是每条key只存1000个

| KEY     | FIELD  | VALUE    |
| ------- | ------ | -------- |
| key:0   | id:000 | value000 |
|         | id:001 | value001 |
|         | ...    | ...      |
|         | id:999 | value999 |
| ...     | ...    | ...      |
| key:999 | id:999 | value999 |

### Pipeline
> 批量处理，不具备原子性，单次传输最高1000条，否则容易OOM

集群情况下
```java
Map<String，String> map = new HashMap<>();
map.put(<key>,<value>);
...
stringRedisTemplate.opsForValue().multiSet(map);
stringRedisTemplate.opsForValue().multiGet(<Arrays>);
```

#### 持久化配置

Redis的持久化虽然可以保证数据安全，但也会带来很多额外的开销，因此持久化请遵循下列建议：

① 用来做缓存的Redis实例尽量不要开启持久化功能  
② 建议关闭RDB持久化功能，使用AOF持久化  
③ 利用脚本定期在slave节点做RDB，实现数据备份  
④ 设置合理的rewrite阈值，避免频繁的bgrewrite  
⑤ 配置 `no-appendfsync-on-rewrite = yes`，禁止在rewrite期间做aof，避免因AOF引起的阻塞

#### 部署配置

① Redis实例的物理机要预留足够内存，应对fork和rewrite  
② 单个Redis实例内存上限不要太大，例如4G或8G。可以加快fork的速度、减少主从同步、数据迁移压力  
③ 不要与CPU密集型应用部署在一起  
④ 不要与高硬盘负载应用一起部署。例如：数据库、消息队列

#### 慢查询配置

* slowlog-log-slower-than：判定慢查询的阈值，默认10000，改成1000；
* slowlog-max-len：慢查询日志，默认128，改成1000；
```redis
config set slowlog-log-slower-than 1000
config set lowlog-max-len 1000
```
* slowlog len：查询慢查询日志长度
* slowlog get\[n]：读取n条日志
* slowlog reset：清空慢查询列表

#### 命令及安全配置

① Redis一定要设置密码  
② 禁止线上使用下面命令：`keys`、`flushall`、`flushdb`、`config set`等命令。可以利用`rename-command`禁用。  
③ `bind`：限制网卡，禁止外网网卡访问  
④ 开启防火墙  
⑤ 不要使用Root账户启动Redis  
⑥ 尽量不要用默认的端口
⑦ 保证集群完整性 cluster-require-full-coverage 改为 no，yes会在有插槽不可用的情况下导致整个集群宕掉

### 适用情况

| 部署方式 | QPS范围   |
| ---- | ------- |
| 单体   | 5w~10W  |
| 单体主从 | 20w~30w |
| 集群   | 30w～60w |

## GUI
Windows：[RedisDesktopManager](https://github.com/lework/RedisDesktopManager-Windows/releases)
MacOS：[RESP](https://github.com/FuckDoctors/rdm-builder/releases)