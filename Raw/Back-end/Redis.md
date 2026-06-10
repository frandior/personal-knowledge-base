[TOC]
## 结构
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
redis-cli -h <IP> -p <port:6379> -a <password>
// or
redis-cli -h <IP> -p <port:6379>
AUTH <password>
```
## 命令

> key规范 <项目名>:<业务名>:<类型>:\<ID>

| 命令           | 说明                                       | 适用类型   | 例子                                                          |
| ------------ | ---------------------------------------- | ------ | ----------------------------------------------------------- |
| `KEYS`       | 遍历Key,可以模糊查询                             | *      | KEYS a*                                                     |
| `DEL`        | 删除可多个,返回删除个数                             | *      | DEL \<key>\<key>\<key>                                      |
| `EXISTS`     | 判断是否存在                                   | *      | EXISTS \<key>                                               |
| `EXPIRE`     | 设置有效时间（秒）                                | *      | EXPIRE \<key> \<second>                                     |
| `TTL`        | 查看有效时间（秒）                                | *      | TTL \<key>                                                  |
| `SET`        | 存   可加nx，同SETNX<br>      可加ex <秒>，同SETEX | String | SET \<key> \<value> nx<br>SET \<key> \<value> ex \<seconds> |
| `GET`        | 取                                        | String | GET \<key>                                                  |
| `MSET`       | 批量设置                                     | String | MSET \<key> \<value>                                        |
| `INCR`       | 整数自增                                     | String | INCR \<key>                                                 |
| `INCRBY`     | 整数增加指定步长，可负数                             | String | INCRBY \<key> \<number>                                     |
| `INCRBYLOAT` | 浮点数增加指定步长                                | String | INCRBYLOAT \<key> \<number>                                 |
| `SETNX`      | 新增键值对，key必须不存在                           | String | SETNX \<key> \<value>                                       |
| `SETEX`      | 新增键值对并设置时效                               | String | SETEX \<key> \<seconds> \<value>                            |
| `HSET`       | 存， 键 字段 值                                | Hash   | HSET \<key> \<field> \<value>                               |
| `HGET`       | 取一个字段或者所有字段值                             | Hash   | HGET \<key> \<field>                                        |
| `HMSET`      | 批量添加一个hash类型key的多个field值                 | Hash   | HMSET \<key> \<field> \<value> \<field> \<value>            |
| `HMGET`      | 批量获取一个hash类型key的多个field值                 | Hash   | HGET \<key> \<field> \<field>                               |
| `HMGETALL`   | 获取一个hash类型key的值                          | Hash   | HMGETALL \<key>                                             |
| `HKEYS`      | 获取一个hash类型key的所有field                    | Hash   | HKEYS \<key>                                                |
| `HVALUES`    | 获取一个hash类型key的所有value                    | Hash   | HVALUES \<key>                                              |
| `HINCRYBY`   | 指定字段增加指定步长，可负数                           | Hash   | HINCRYBY \<key>\<field>\<number>                            |
| `HSETNX`     | 新增hash类型key的field值，field必须不存在            | Hash   | HSETNX \<key> \<field> \<value>                             |
| `LPUSH`      | 列表左侧插入数据                                 | List   | LPUSH \<key> \<element> \<element>                          |
| `RPUSH`      | 列表右侧插入数据                                 | List   | RPUSH \<key> \<element> \<element>                          |
| `LPOP`       | 列表左侧删除并返回数据                              | List   | LPOP \<key>                                                 |
| `RPOP`       | 列表右侧删除并返回数据                              | List   | RPOP \<key>                                                 |
| `LRANGE`     | 列表返回指定下标区间内的数据                           | List   | LRANGE \<key> \<start>\<end>                                |
| `BLPOP`      | 类似LPOP，未获取到时，阻塞并等待指定时间                   | List   | BLPOP \<key> \<seconds>                                     |
| `BRPOP`      | 类似RPOP，未获取到时，阻塞并等待指定时间                   | List   | BRPOP \<key> \<seconds>                                     |
|              |                                          | Set    |                                                             |

## GUI
Windows：[RedisDesktopManager](https://github.com/lework/RedisDesktopManager-Windows/releases)
MacOS：