[TOC]

### Linux 下安装 MySQL

*   **有外网通过yum安装MySQL**

*   **无外网下载tar包上传解压**

*   **启动/检查状态**

```shell
systemctl start mysqld
systemctl status mysqld 
```

*   **设置开机自启**

```shell
systemctl enable mysqld 
systemctl daemon-reload
```

*   **获取初始密码（存到日志文件中）**

```shell
grep "password" /var/log/mysqld.log
```

*   **连接数据库**

```shell
mysql -u root -p;
```

*   **第一次登录需修改密码**

```shell
alter user 'root'@'localhost' identified by 自定义密码;
flush privileges; #刷新权限
```

*   **密码规则**

*   validate\_password\_dictionary\_file：用于验证密码强度的字典文件路径；

*   validate\_password\_length：密码最小长度，默认为8；

*   validate\_password\_mixed\_case\_count：密码至少要包含的大写字母和小写字母的个数；

*   validate\_password\_number\_count 密码至少要包含的数字个数；

*   validate\_password\_policy：密码强度等级检查；（默认是1，即MEDIUM）

*   validate\_password\_special\_char\_count：密码至少要包含的特殊字符个数；

| 选项          | 要求                                                                                 |
| ----------- | ---------------------------------------------------------------------------------- |
| 0 or LOW    | length                                                                             |
| 1 or MEDIUM | Length; number\_count; mixed\_case\_count; special\_char\_count;                   |
| 2 OR STRONG | Length; number\_count; mixed\_case\_count; special\_char\_count; dictionary\_file; |

```shell
show variables like 'validate_password%'; #查看规则
set global 密码规则 = 值; #修改规则
```

*   **设置远程登录权限**

```shell
#方式一：新增root账号
grant all privileges  on *.* to 'root'@'%' identified by 自定义密码;

#方式二：修改root的host
use mysql;
update user set host = '%' where user ='root';

#最后都要刷新权限
flush privileges;
```

*   **退出数据库**

```shell
exit;
```

### DDL 数据定义语言

#### 库操作

*   **查看数据库列表**

```sql
show databases;
```

*   **创建数据库**

```sql
create database if not exists 表名;
```

*   **删除数据库**

```sql
drop database if exists 表名;
```

*   **进入数据库**

```sql
use 数据库名称;
```

*   **查看当前数据库**

```sql
select database();
```

#### 表操作

*   **创建表**

```sql
create database 表名 (字段名 类型 comment "注释"，字段名 类型 "注释"...) comment "注释";
```

*   **查看表列表**

```sql
show tables;
```

*   **查看表信息**

```sql
desc 表名称;
```

*   **修改表名**

```sql
alter table 表名 rename to 新表名;
```

*   **删除表**

```sql
drop table 表名 if exists 表名;
```

*   **清除数据**

*   truncate是删除并重新创建

```sql
truncate table 表名;
```

#### 字段操作

*   **新增字段**

```sql
alter table 表名称 add (字段名 类型 comment "注释",字段名 类型 comment "注释");
```

*   **修改字段**

```sql
alter table 表名称 change 旧字段名 新字段名 类型（长度） comment "注释";
alter table 表名称 modify 字段名 类型（长度）;
```

*   修改顺序 first：第一列 after：排在某个字段后

```sql
alter table 表名称 modify 字段名 类型（长度）first; 
alter table 表名称 modify 字段名 类型（长度）after 字段名;
```

*   **删除字段**

```sql
alter table 表名称 drop 字段名;
```

### DML 数据操作语言

*   **添加数据**

*   不指定字段就按数据库字段顺序插入，指定字段则插入指定位置

```sql
insert into 表名 (字段名,字段名...) values (值,值...),(值,值...),(值,值...)...;
```

*   **修改数据**

```sql
update 表名 set 字段名 = 值,字段名 = 值 where 条件;
```

*   **删除数据**

```sql
delete from 表名 where 条件;
```

### DQL 数据查询语言

*   编写顺序：select -> from -> where -> group by -> having -> order by -> limit
*   执行顺序：from -> where -> group by -> having -> select -> order by -> limit

#### 查询

*   \*代表所有字段
*   as 别名，可省略
*   distinct 去重

```sql
select 字段,字段... from 表名;
select * from 表名;
select 字段 as 新名称,字段 as 新名称 from 表名;
select distinct * from 表名;
```

#### 条件

*   '%X'表示以X结尾，'X%'表示以X开头，'%X%'表示含有X。

| 比较运算符           | 功能                         |
| --------------- | -------------------------- |
| <> 或 !=         | 不等于                        |
| between A and B | \[A,B]                     |
| in(...)         | 在范围之内                      |
| is null         | 是空                         |
| like 占位符        | 模糊匹配（'-'表示一个字符，'%'表示任意个字符） |

#### 聚合

*   不统计null

| 函数    | 功能   |
| ----- | ---- |
| count | 统计数量 |
| max   | 最大值  |
| min   | 最小值  |
| avg   | 平均值  |
| sum   | 求和   |

```sql
select 聚合函数(*|字段) from 表名
```

#### 分组

*   先where，再having，having只对聚合函数结果进行筛选

```sql
select 聚合字段,聚合函数 as 别名 from 表名 where 条件 group by 聚合字段 having 别名过滤条件
```

#### 排序

*   asc 升序(默认值)
*   desc 降序

```sql
select (*|字段) from 表名 order by 字段 排序方式,字段 排序方式...;
```

#### 分页查询

*   **MySQL**

*   limit 10 表示下标为0，可以省略

```sql
select (*|字段) from 表名 limit 起始下标,条数;
```

*   **oracle**

### DCL 数据控制语言

#### 用户查询

```sql
use mysql;
select * from user;
```

#### 创建用户

*   只能本机操作主机名就写localhost，%表示通配符，如172.22.0.% 该网段下的IP才能访问

```sql
create user '用户名'@'主机名' identified by '密码';
```

#### 修改用户

*   mysql\_native\_password 固定写法

```sql
alter user '用户名'@'主机名' identified with mysql_native_password by '密码';
```

#### 删除用户

```sql
drop user '用户名'@'主机名';
```

#### 权限控制

*   **查询**

```sql
show grants for '用户名'@'主机名';
```

*   **授权**

*   with grant option 已获权限授权权

```sql
grant 权限,权限 on 数据库.(表名|*) to '用户名'@'主机名' with grant option;
```

*   **撤销**

```sql
revoke 权限,权限 on (数据库|*).(表名|*) from '用户名'@'主机名';
```

*   **刷新权限**

```sql
flush privileges;
```

| 权限                 | 说明       |
| ------------------ | -------- |
| all,all privileges | 所有权限     |
| select             | 查询数据     |
| insert             | 插入数据     |
| update             | 更新数据     |
| delete             | 删除数据     |
| alter              | 修改表      |
| drop               | 删除库/表/视图 |
| create             | 创建库/表    |

### 函数

#### 字符串函数

| 函数                          | 功能                               |
| --------------------------- | -------------------------------- |
| concat(str,str,str)         | 拼接字符串                            |
| lower(str)                  | 转小写                              |
| upper(str)                  | 转大写                              |
| lpad(str,n,pad)             | 左填充                              |
| rpad(str,n,pad)             | 右填充                              |
| trim(str)                   | 收尾去空格                            |
| substring(str,start,length) | 返回str截取start(1开始)下标起length长度的字符串 |

#### 数值串函数

| 函数         | 功能          |
| ---------- | ----------- |
| ceil(n)    | 向上取整        |
| floor(n)   | 向下取整        |
| mod(x,y)   | x/y取余       |
| rand()     | 0\~1 随机数    |
| round(x,y) | 四舍五入,保留y位小数 |

#### 日期函数

| 函数                             | 功能            |
| ------------------------------ | ------------- |
| curdate()                      | 当前日期          |
| curtime()                      | 当前时间          |
| now()                          | 当前日期和时间       |
| year(date)                     | 获取date年份      |
| month(date)                    | 获取date月份      |
| day(date)                      | 获取date日期      |
| date\_add(date,interval 数量 单位) | 日期加上时间间隔后的时间值 |
| datediff(date1,date2)          | 返回两个时间的天数差    |

#### 流程函数

*   null != ''

| 函数                                                          | 功能                             |
| ----------------------------------------------------------- | ------------------------------ |
| if(value,t,f)                                               | 如果value为true，则返回他，否则为f         |
| ifnull(value1，value2)                                       | 如果value1不为空则返回value1,否则为value2 |
| case 字段 when 匹配值 then 输出结果 when 匹配值 then 输出结果 else 输出结果 end | 匹配字段，类似switch case default     |
| case when 条件 then 输出结果 when 条件 then 输出结果 else 输出结果 end      | 匹配条件，类似switch case default     |

### 数据类型

*   **数值类型 （1byte = 8bit，1bit 理解为一个二进制之位，也就是是2的指数）**

| 数值类型        | 大小      | 有符号(SIGNED)范围                         | 无符号(UNSIGNED)范围        | 描述         |
| ----------- | ------- | ------------------------------------- | ---------------------- | ---------- |
| TUNYINT     | 1 byte  | \[-2<sup>7</sup>, 2<sup>7</sup> - 1]  | \[0, 2<sup>8</sup>-1]  | 小整数值       |
| SMALLINT    | 2 bytes | \[-2<sup>15</sup>, 2<sup>15</sup>-1]  | \[0, 2<sup>16</sup>-1] | 大整数值       |
| MEDIUMINT   | 3 bytes | \[-2<sup>24</sup>, 2<sup>23</sup>-1]  | \[0, 2<sup>24</sup>-1] | 大整数值       |
| INT或INTEGER | 4 bytes | \[-2<sup>31</sup>, 2<sup>31</sup>-1]  | \[0, 2<sup>32</sup>-1] | 大整数值       |
| BIGINT      | 8 bytes | \[-2<sup>63</sup>, 2<sup>63</sup>-1]  | \[0, 2<sup>64</sup>-1] | 极大整数值      |
| FLOAT       | 4 bytes | \[-2<sup>7</sup>, 2<sup>7</sup>-1]    | \[0, 2<sup>8</sup>]    | 单精度浮点数值    |
| DOUBLE      | 8 bytes | \[-2<sup>10</sup>, 2<sup>10</sup> -1] | \[0, 2<sup>11</sup>]   | 双精度浮点数值    |
| DECIMAI     |         | 依赖于M(精度)和D(标度)的值                      | 依赖于M(精度)和D(标度)的值       | 小数值(精确定点数) |

*   **float和double取值范围和精度问题：**

| 类型     | 符号位  | 指数位    | 尾数位    | 精度               | 用法              |
| ------ | ---- | ------ | ------ | ---------------- | --------------- |
| float  | 1bit | 8bits  | 23bits | 小数位 < 2^23 ≈ 7位  | float(总位数,小数位)  |
| double | 1bit | 11bits | 52bits | 小数位 < 2^52 ≈ 16位 | double(总位数,小数位) |

*   **字符串类型**

| 类型         | 大小                       | 描述    |
| ---------- | ------------------------ | ----- |
| CHAR       | \[0, 2<sup>8</sup> -1]   | 定长字符串 |
| VARCHAR    | \[0, 2<sup>16</sup> - 1] | 变长字符串 |
| TINYBLOB   | \[0, 2<sup>8</sup> -1]   | 二进制数据 |
| TINYTEXT   | \[0, 2<sup>8</sup> -1]   | 文本字符串 |
| BLOB       | \[0, 2<sup>16</sup> - 1] | 二进制数据 |
| TEXT       | \[0, 2<sup>16</sup> - 1] | 文本字符串 |
| MEDIUMBLOB | \[0, 2<sup>24</sup> - 1] | 二进制数据 |
| MEDIUMTEXT | \[0, 2<sup>24</sup> - 1] | 文本字符串 |
| LONGBLOB   | \[0, 2<sup>32</sup> - 1] | 二进制数据 |
| LONGTEXT   | \[0, 2<sup>32</sup> - 1] | 文本字符串 |

*   **CHAR 和 VARCHAR 区别**

| 类型      | 计算       | 性能 | 实例                   |
| ------- | -------- | -- | -------------------- |
| CHAR    | 固定内存空间   | 好  | gender char(1)       |
| VARCHAR | 自动计算内存空间 | 较差 | username varchar(20) |

*   **日期类型**

| 类型        | 大小     | 范围                                         | 格式                    | 描述       |
| --------- | ------ | ------------------------------------------ | --------------------- | -------- |
| DATE      | 3bytes | \[1000-01-01,9999-12-31]                   | YYYY-MM-DD            | 日期值      |
| TIME      | 3bytes | \[-838:59:59,838:59:59]                    | HH\:MM\:SS            | 时间或者持续时间 |
| YEAR      | 1bytes | \[1901,2155]                               | YYYY                  | 年份值      |
| DATETIME  | 8bytes | \[1000-01-01 00:00:00,9999-12-31 23:59:59] | YYYY-MM-DD HH\:MM\:SS | 混合日期和时间值 |
| TIMESTAMP | 4bytes | \[1970-01-01 00:00:01,2038-01-19 03:14:07] | YYYY-MM-DD HH\:MM\:SS | 时间戳      |

### 约束

*   **MySQL自增：auto\_increment**

| 约束   | 描述                           | 关键字                           |
| ---- | ---------------------------- | ----------------------------- |
| 非空约束 | 不能为null                      | not null                      |
| 唯一约束 | 唯一，不重复                       | unique                        |
| 主键约束 | 行唯一标识，非空且唯一                  | primary key (auto\_increment) |
| 默认约束 | 保存时，未指定值则填入默认值               | default                       |
| 检查约束 | 保证字段满足一个条件，8.0版本以上           | check                         |
| 外键约束 | 用来让两张表的数据之间建立连接，保证数据的一致性和完整性 | foreign key                   |

#### 外键约束

*   **操作**

```sql
create table 表名 (字段 数据类型,constraint 外键名称 foreign key(外键字段名) references 主表(主键));

alter table 表名 add constraint 外键名称 foreign key(外键字段名称) references 主表(主键);

alter table 表名 drop foreign key 外键名称;  
```

*   **约束**

| 约束          | 描述                                         |
| ----------- | ------------------------------------------ |
| no action   | 父表删除/更新，检查是否有外键，有则禁止操作                     |
| restrict    | 同上                                         |
| cascade     | 父表删除/更新，检查是否有外键，有则同步给子表所有相关记录              |
| set null    | 父表删除/更新，检查是否有外键，有则子表所有相关记录设为null           |
| set default | 父表删除/更新，检查是否有外键，有则子表所有相关记录设为默认值（innodb不支持） |

```sql
alter table 表名 add constraint 外键名称 foreign key(外键字段名称) references 主表(主键) on update cascade on delete cascade;
alter table 表名 add constraint 外键名称 foreign key(外键字段名称) references 主表(主键) on update set null on delete set null;
```

### 多表查询

#### 内连接（结果交集）

*   **隐式**

```sql
SELECT A.字段, B.字段... from 表A A,表B B where 条件;
```

*   **显式 inner可省略**

```sql
SELECT A.字段,B.字段... from 表A A (inner) JOIN 表B B on 条件;
```

#### 外连接（主副关系）

*   **左外连接**

```sql
SELECT A.字段,B.字段 from 表A A left (out) join 表B B on 条件 left (out) join 表C C on 条件;
```

*   **右外连接**

```sql
SELECT A.字段,B.字段 from 表A A right (out) join 表B B on 条件;
```

#### 自连接（表中字段存在连接关系）

*   **两张表都是自己，但需要以别名区别，内外链接都可以；**

```sql
SELECT A1.字段,A2.字段 from 表A A1 ,表A A2 on 条件;
```

#### 联合查询(两个结果合并显示)

*   **union 查询去重合并，union all 查询合并（不去重）,两表显示字段必须相同；**

```sql
SELECT 字段... from 表 union SELECT 字段... from 表;
```

#### 嵌套/子查询

*   **标量子查询，返回单个值**

```sql
select 字段... from 表 where 字段 = (select 字段 from 表 where 条件);
```

*   **列子查询，返回多个**

| 操作符    | 描述    |
| ------ | ----- |
| IN     | 范围内   |
| NOT IN | 范围外   |
| ANY    | 有一个满足 |
| SOME   | 有一个满足 |
| ALL    | 都满足条件 |

```sql
select 字段... from 表 where 字段 in (select 字段 from 表 where 条件);
select 字段... from 表 where 字段 > all (select 字段 from 表 where 条件);
select 字段... from 表 where 字段 > some (select 字段 from 表 where 条件);
```

*   **行子查询**

*   常用操作符：= , <> , IN , NOT IN

```sql
select 字段... from 表 where (字段...) = (select 字段... from 表 where 条件)
```

*   **表子查询,临时表**

```sql
select e.*,d.* from (select 字段... from 表 where 条件) e left join 表 d on e.did = d.id;
```

### 事务

#### 操作命令

*   **查看/设置事务提交方式 0：手动 1：自动**

```sql
SELECT @@autocommit;
set  @@autocommit = 0;
```

*   **查看/设置事务超时时间（秒）**

```sql
SHOW VARIABLES LIKE 'innodb_lock_wait_timeout';
SET GLOBAL innodb_lock_wait_timeout = 10;
```

*   **开启事务**

```sql
start transaction;
begin;
```

*   **提交事务**

```sql
commit;
```

*   **回滚事务**

```sql
rollback;
```

#### ACID特性

*   原子性：最小操作最单位（undo log）；
*   一致性：完成时，数据状态保持一致（约束，undo log，redo log）；
*   隔离性：隔离机制（锁，MVCC）；
*   持久性：永久改变（redo log）；

#### 并发事务问题

*   脏读：A事务读到B事务没有提交的数据
*   不可重复读：A事务查询一次后，B事务修改了数据，A事务第二次查询，结果两次查询结果不一致。
*   幻读：A事务查询后没有对应新数据，B事务提交了对应数据，A事务然后提交发现已存对应数据立即保错，A事务再次查询结果没有对新数据。

#### 事务隔离级别

| 隔离级别                       | 脏读 | 不可重复读 | 幻读 | 安全级别 | 性能 |
| -------------------------- | -- | ----- | -- | ---- | -- |
| Read Uncommitted           | √  | √     | √  | 低    | 高  |
| Read Committed(Oracle 默认值) | ×  | √     | √  | 较低   | 较高 |
| Repeatable Read(MySQL 默认值) | ×  | ×     | √  | 高    | 低  |
| Serializable               | ×  | ×     | ×  | 极高   | 极低 |

*   **查看事务隔离级别**

```sql
SELECT @@TRANSACTION_ISOLATION;
```

*   **设置事务隔离级别**

```sql
SET (SESSION|GLOBAL) TRANSACTION ISOLATION LEVEL (Read Uncommitted | Read Committed | Repeatable Read | Serializable);
```

### 体系结构

*   连接层：客户端的连接，授权，认证，校验权限；
*   服务层：sql的接口，解析，优化；
*   引擎层：处理索引结构；
*   存储层：存储数据索引，日志文件到磁盘；

### 存储引擎

#### MyISAM

*   **特点：无事务，无外键，无行锁，有表锁，访问速度快；**
*   **适用场景：读插为主，更新删除少的业务，如日志，足迹，评论等，参考mongodb；**

#### Memory

*   **特点：内存存放，空间小，重启丢失数据，hash索引（默认）；**
*   **适用场景：临时表和缓存,参考redis；**

#### InnoDB 默认

*   **特点：事务，行级锁，外键**
*   **适用场景：绝大多数情况；**

```sql
create table user (id int,name varchar(10)) engine = InnoDB | MyISAM | Memory ...;
```

*   **表空间文件查看**

```sql
show variables like 'inndb_file_per_table';
```

*   **逻辑存储结构**

*   表空间：TableSpace

*   段： segement

*   区：Extent

*   页：Page（16k）

*   行：Row

### 索引

| 优势             | 劣势                                 |
| -------------- | ---------------------------------- |
| 提高检索效率，降低IO成本  | 索引列占空间                             |
| 降低排序成本，降低CPU消耗 | 降低更新表的速度，如INSERT,UPDATE,DELETE效率降低 |

| 索引结构      | 描述                         | InnoDB | MyISAM | Memory |
| --------- | -------------------------- | ------ | ------ | ------ |
| B+Tree    | 最常见的索引类型                   | √      | √      | √      |
| Hash      | 哈希表实现，只支持精确匹配索引列查询，不支持范围查询 | ×      | ×      | √      |
| R-Tree    | 空间索引（MyISAM），主要用于地理空间类型    | ×      | √      | ×      |
| Full-text | 全文索引                       | >=5.6  | √      | ×      |

#### 索引结构

*   **二叉树和红黑树缺点：大数据情况下，层级深，检索慢；**

*   **B-Tree(多路平衡查找树)**

*   最大颗粒度（max-degree）为n（n阶）的B-Tree，拥有n-1个key（划分区域的阈值）和n个指针；

*   每个指针指向一个页（page），每个页既存数据也存指针和key；

*   key为偶数时key/2向上分裂，key为奇数时中间数向上分裂；

*   **B+Tree**

*   最大颗粒度（max-degree）为n（n阶）的B-Tree，拥有n-1个key和n个指针；

*   上层节点页中只存指针和key，存的更多，整体层级更少，数据存储在叶子节点，形成单向链表；

*   key为偶数时(key/2)+1向上分裂，key为奇数时中间数向上分裂；

*   MySQL 优化了B+Tree，增加链表指针，形成双向链表，提高访问性能；

*   **hash**

*   键值换算成hash值，存在hash表中；

*   多个键值映射到统一槽位，产生hash冲突，通过链表解决；

*   只能用于等值匹配（=，in），不支持范围查询（between，>,<等）；

*   无法利用索引进行排序操作；

*   查询效率高，高于B+Tree，除了hash碰撞，通常只要一次检索；

*   MySQL中InnoDB具有自适应hash功能；

#### 索引分类

*   **约束类型**

| 分类   | 含义        | 特点   | 关键词      |
| ---- | --------- | ---- | -------- |
| 主键索引 | 针对主键创建的索引 | 只能一个 | PRIMARY  |
| 唯一索引 | 避免重复      | 多个   | UNIQUE   |
| 常规索引 | 快速定位数据    | 多个   |          |
| 全文索引 | 查找关键词     | 多个   | FULLTEXT |

*   **存储形式**

| 分类                     | 含义                            | 特点        |
| ---------------------- | ----------------------------- | --------- |
| 聚集索引（Clustered Index）  | 将数据存储与索引放到一块，索引结构的叶子结点保存了行数据  | 必须有，且只有一个 |
| 二级索引 （Secondary Index） | 将数据与所用分开存储，索引结构的叶子节点关联的是对应的主键 | 多个        |

*   存在主键，主键索引就是聚集索引；

*   不存在主键，第一个唯一索引就是聚集索引；

*   都没有，InnoDB自动生成rowid作为隐藏聚集索引；

*   **组合结构**

| 分类   | 含义            | 特点                            |
| ---- | ------------- | ----------------------------- |
| 单列索引 | 指定一个字段作为索引    | 除了主键，其他如查询的字段未覆盖索引会导致回表查询     |
| 前缀索引 | 指定一个字段的前n位为索引 | 同上，比长字段减少IO效率                 |
| 联合索引 | 指定多个字段组成索引    | 空间占的多，但携带字段多，查询效率高，区分度高的字段排前列 |

*   **回表查询**

```sql
select * from user where name = '王五';
```

*   进入二级索引的B+Tree找到key为'王五'的叶子节点上对应的主键Id；
*   进入聚集索引的B+Tree找到key为上一步找到的主键Id的叶子节点上对应的行信息;

#### 索引语法

*   创建索引

```sql
create (unique|fulltext) index 索引名称 on 表名 (字段...);
```

*   查看索引

```sql
show index from 表名;
```

*   删除索引

```sql
drop index 索引名称 on 表名;
```

#### 前缀索引

*   **需要测试字段前几位的区分度，数字越高性能越好，减少二次对比;**

```sql
select count(distinct 字段)/ count(*) as '区分度' from 表;
```

*   **字段长度太长，浪费磁盘IO，可取字段前几位来作为索引;**

```sql
#n代表截取前几位字符
create index  索引名 on 表(字段(n));
```

### sql性能分析

#### 数据库sql执行频率

*   **global 为全局，session 为当前会话，'\_'有七个；**

```sql
show (global|session) status like 'Com_______';
```

#### [慢查询](#慢查询日志)

#### sql耗时查询

*   **配置**

```shell
# 查看开启状态 0：关闭，1：开启
select @@have_profiling;
# 开启
Set (session/global) profiling = 1;
```

*   **查询**

```sql
#查看所有sql耗时基本情况
show profiles;
#查看指定query_id的sql阶段情况
show profile for query query_id;
#查看指定query_id的sql占用CPU情况
show profile cpu for query query_id
```

#### sql执行计划

```sql
explain/desc select ...
```

| 字段            | 含义          | 特点                                                                                                         |
| ------------- | ----------- | ---------------------------------------------------------------------------------------------------------- |
| id            | select查询序号  | 数值大先执行，相同则从上到下执行                                                                                           |
| select\_type  | 查询类型        | simple(简单表),primary(主查询),union(联合查询),subquery(子查询)                                                         |
| type          | 连接类型        | 性能排序：null(不查表)>system(系统表)>const(primary/union)>eq\_ref(表连接匹配条件)>ref(非唯一)>range（范围检索>index(只遍历索引树)>all(全表) |
| possible\_key | 可能用到的索引     |                                                                                                            |
|               | key         | 实际用到的索引                                                                                                    |
| key\_len      | 索引长的        | 和索引长度相关                                                                                                    |
| ref           | 使用了哪类索引     | const 主键/唯一索引                                                                                              |
| rows          | 行数          | 预估值                                                                                                        |
| filtered      | 结果占读取行数的百分比 | 越大越好                                                                                                       |
| extra         | 详细信息        | 主要如下情况                                                                                                     |

*   Null：回表查询；
*   Using where：使用where过滤条件；
*   Using Index：使用了索引；
*   Using Index condition: 使用了索引，但需要回表查找；
*   Using filesort: 所有不是通过索引直接返回排序结果的排序；
*   Using temporary: 使用临时表，效率低；

#### 索引失效

*   使用联合索引时,严格按照联合索引的顺序排列。

```sql
#a,b,c以此顺序组合的联合索引
select * from 表 where b = '123' && c = 'gaga' && a = '131' ; X
select * from 表 where  a = '131' && b = '123' && c = 'gaga'; √
```

*   索引上进行函数运算操作;

```sql
select * from 表 where subtring(10,2,字段); X
```

*   索引上不加引号;

```sql
select * from 表 where 字段 = 123; X
```

*   like模糊查询,头部匹配;

```sql
select * from 表 where 字段 like "%11"; X
```

*   or 必须都有索引;

```sql
#id为主键，age无索引
select * from 表 where id = '123' or age = '2'; X
```

*   全表查询比索引查询性能高时,或者理解为过滤出的结果占所有数据的大多数，优先执行全表查询

```sql
select * from 表 where age > '2';
```

#### sql提示

*   **默认自动选择最优索引，但可以进行指定；**

```sql
# use:建议 ignore：忽略 force：强制
select * from 表 (use | ignore | force) index(索引) where 索引条件;
```

#### 覆盖索引

*   **索引中包含的信息不包括要显示的字段时，需要回表查询，效率降低。**

```sql
explain select id,username,password,status from user where username = 'itcast';

create index idx_username_password on user(username,password); X
Extra:Using Index Condition;

create index idx_username_password_status on user(username,password,status); √
Extra:Using Index;Using Where；
```

#### 索引设计原则

*   数据量大，或者查询频繁；
*   优化对象： where，order by，group by操作的字段；
*   区分度和索引效率成正比；
*   长字符串在区分度高的情况下优先前缀索引；
*   覆盖索引+联合索引，避免回标，效率高；
*   索引会影响增删改效率，且占用空间，避免不必要的索引；
*   索引字段需要使用NOT NULL约束，提高执行效率；

### SQL优化

#### 主键优化

*   **页分类和页合并**

*   乱序导致页分列：插入数据时，原页满，则新开页，把原页一半数据移到新页，重排链表关系；

*   删除导致页合并：删除时，原页中被删数据作标识，标记数达到一半时查找相邻页（是否标记达一半），合并相邻页数据，相邻页变为空数据状态。

*   MERGE\_THRESHOLD：合并阈值（表/索引），通过comment='MERGE\_THRESHOLD=50',百分比0-100；

*   **主键设计原则**

*   越短越好，否则会消耗磁盘IO；

*   尽量选择顺序插入，不要乱序，auto\_increment自增最佳；

*   主键避免无序和长值，如UUID，身份证号等；

*   避免对主键的修改；

#### 插入优化

*   **优选批量插入，而非单个插入，数量控制（500-1000条）;**

```sql
insert into 表 value (1,值);
insert into 表 values (2,值);
... ×

insert into 表 values(1,值),(2,值)...; √
```

*   **多条数据插入时，优先手动提交事务；**

```sql
start transaction;
insert into 表 values(1,值),(2,值)...;
insert into 表 values(1,值),(2,值)...;
insert into 表 values(1,值),(2,值)...;
commit;
```

*   **主键优先顺序插入，而非乱序插入**

```sql
insert into 表 values(1,值),(2,值),(3,值)...; √

insert into 表 values(3,值),(1,值),(2,值)...; ×
```

*   **大批量插入数据**

```sql
# 进入mysql
mysql --local-infile -u root -p;
# 开启本地加载文件导入数据开关
set global local_infile = 1;
# 选择数据库
use 库名;
#执行load指令:加载文件进入表按顺寻以,区分字段\n区分行进行导入数据才做
load data local infile '文件路径' into table 表名 fields terminated by ',' lines terminated by '\n';
```

#### 排序优化（索引存储排序同排序规则）

*   **排序字段顺序同联合索引**

```sql
create index idx_表_字段1_字段2 on 表(字段1，字段2); 
explain select 字段1，字段2 from 表 order by 字段1,字段2; √
explain select 字段1，字段2 from 表 order by 字段2,字段1; ×
```

*   **联合索引默认升序排序，支持同升同降**

```sql
create index idx_表_字段1_字段2 on 表(字段1，字段2); 
explain select 字段1，字段2 from 表 order by 字段1 desc,字段2 desc; √
explain select 字段1，字段2 from 表 order by 字段1 asc,字段2 desc; ×
```

*   **联合索引指定排序顺序**

```sql
create index idx_表_字段1_字段2 on 表(字段1 asc，字段2 desc); 
explain select 字段1，字段2 from 表 order by 字段1 asc,字段2 desc; √
explain select 字段1，字段2 from 表 order by 字段1,字段2; ×
```

*   **排序数据量大的情况下，超出缓冲区的部分会在磁盘上进行处理，速度慢，建议增加缓冲区（sort\_buffer\_size）单位B**

```sql
show variables like 'sort_buffer_size';
set global sort_buffer_size = 大小;
```

#### 分组优化

*   **严格按照索引排列,where的精确匹配也是索引排列**

```sql
create index idx_字段1_字段2_字段3 on 表(字段1,字段2,字段3);
 desc select 字段2,count(字段2) from 表 where 字段1 = 匹配值 group by 字段2; √
 desc select 字段3,count(字段3) from 表 where 字段1 = 匹配值 group by 字段3; ×
```

#### 分页查询(大数据量)

*   **覆盖索引+子查询**

```sql
select * from 表 where id in (select id from 表 order by id limit 10000000,10); ×
select * from 表 a,(select id from 表 order by id limit 100000000,10) b where a.id = b.id; √
```

#### 聚合优化

*   count(字段)：性能低，遍历取值给服务层，有没有not null约束需判null，再累加;
*   count(主键)：性能较低，遍历取值给服务层再累加；
*   count(数字/字符串)：性能较高，遍历不取值，服务层都放一个1进行累加;
*   count(\*)：性能高，遍历不取值，服务层按行进行累加;

#### 更新优化

*   **开启手动事务后 update操作没有索引的情况下是表锁，有效索引的话是行锁（索引锁）**

```sql
create index idx_表_字段1 on 表(字段1);
create index idx_表_字段2 on 表(字段2);
update 表 set 字段2 = 值1 where 字段1 = 值2; × #表锁
update 表 set 字段1 = 值1 where 字段1 = 值2; √ #行锁
```

### 视图

#### 作用

*   封装数据结构，简化查询流程；
*   通过权限控制账号显示表/视图，设置选项检查保证数据安全；

#### 操作语法

```sql
# 创建
create view 视图名称 as select ...;

# 查询
show create view 视图名称；

# 修改
create or replace 视图名称 as select ...;
alter view 视图名称 as s select ...;

# 删除
drop view 视图名称...;
```

#### 选项检查

*   操作视图数据前提条件：视图中的行与基础表的行之间必须是一对一的关系；

*   **级联检查**

*   在操作cascaded关联级及子孙级视图时，需要校验cascaded关联级及祖父级的条件

```sql
create view 视图名称 as select ... where 条件 with cascaded check option;
```

*   **本级检查**

*   在操作local关联级及子孙级视图时，需要校验local关联级的条件

*   操作local关联级的祖父级时，不受影响

```sql
create view 表_v_层级 as select ... where 条件 with local check option;
```

### 配置

#### 系统变量

*   不写默认session,关闭窗口重置，global在数据库重启后重置

*   永久修改 /etc/my.cnf

*   **查看**

```sql
# 所有 会话/全局 系统变量
show (session | global) variables;
# 所有 会话/全局 模糊匹配得到的系统变量
show (session | global) variables like 匹配值;
# 指定系统会话变量
select @@系统变量名;
```

*   **设置**

```sql
# 会话/全局 的系统变量
set (session | global) 系统变量名 = 值;
# 指定会话变量
set @@系统变量名;
```

#### 用户自定义变量 session;

*   **赋值**

*   只能赋值字符串或者数字，无法存储查询结果

```sql
set @var_名称 = 值;
# 同上
set @var_名称 := 值;
select @var_名称 := 值;  
select 字段 into @var_名称 from 表名;
```

*   查询当前会话下所有用户自定义变量

```sql
# 确认performance_schema启用
SHOW VARIABLES LIKE 'performance_schema';

# 查询当前会话的线程ID从而获取自定义变量
SELECT VARIABLE_NAME, VARIABLE_VALUE
FROM performance_schema.user_variables_by_thread
WHERE THREAD_ID = (SELECT THREAD_ID FROM performance_schema.threads WHERE PROCESSLIST_ID = CONNECTION_ID());
```

*   **使用**

```sql
select @var_名称;
```

### 存储过程

*   sql语句的封装和复用

#### 语法

*   **创建**

*   在命令模式下，MySQL结束符;与存储的sql语句;冲突，需要用delimiter修改MySQL结束符

```sql
# 工具中
create procedure 存储名称(参数)
begin
    sql...;
end;
# 命令行下
delimiter 符号（不能占用系统关键词）
delimiter ^^
create procedure 存储名称(参数);
begin
    sql...;
end ^^
```

*   **调用**

```sql
call 存储名称(参数);
```

*   **查看**

```sql
# 指定数据库查询所有存储过程及状态
select * from information_schema.routines where routine_schema = 存储名称;
# 查看指定存储过程信息
show create procedure 存储名称;
```

*   **删除**

```sql
drop procedure (if exists) 存储名称;
```

#### 局部变量

*   **只能在存储过程中使用**

```sql
create procedure 存储名称(参数)
begin
    declare 变量名 类型 default 值；
    select ... into 变量名 from 表;
    select 变量名;
end;
```

#### if判断

```sql
create procedure 存储名称(参数)
begin
    declare 变量名 类型 default 值；
    if 条件 then
        set 变量名 := '';
    elseif  条件 then
        set 变量名 := '';
    else
        set 变量名 := '';
    select 变量名;
end;
```

#### 参数

*   **in 传入参数,out 输出参数，inout 传入和输出参数**

```sql
# in&out
create procedure 存储名称(in 入参 类型,out 出参 类型)
begin
   set 出参 = 入参处理...
end;
call 存储名称(入参,出参);
# inout
create procedure 存储名称(inout 出入参 类型)
begin
   set 出入参 = 出入参处理...
end;
call 存储名称(出入参);
```

#### case

```sql
create procedure 存储名称(in 入参 类型,out 出参 类型)
begin
    case
        when 条件;
            set 出参 = 值;
        when 条件;
            set 出参 = 值;
        else
            set 出参 = 值;
    end case;
end;
```

#### while

*   **满足条件继续循环否则退出**

```sql
create procedure 存储名称(in 入参 类型,out 出参 类型)
begin
    while 条件 do
        sql逻辑...
    end while；
end;
```

#### repeat

*   **循环直到满足条件退出**

```sql
create procedure 存储名称(in 入参 类型,out 出参 类型)
begin
    repeat
        sql逻辑...
        until 条件
    end repeat;
end;
```

#### loop

*   **持续循环，需要先声明操作词，直到执行退出循环（leave），可跳过当前循环（iterate）**

```sql
create procedure 存储名称(in 入参 类型,out 出参 类型)
begin
    操作词:loop
        if 条件 then
            leave 操作词;
        elseif 条件 then
            iterate 操作词;
        end if;
        sql逻辑...
    end loop 操作词;
end;
```

#### 游标

*   **cursor，存储查询结果类型**

*   先声明普通变量，在声明游标；

```sql
create procedure 存储名称(in 入参 类型,out 出参 类型)
begin
    declare 变量名 类型;
    declare 游标名称 cursor for select语句;
    open 游标名称;
        while/repeat/loop
            fetch 游标名称 into 变量名... # fetch会取出一条数据，游标中就会少一条
        end  while/repeat/loop;
    close 游标名称;
end;
```

#### 条件处理程序

*   **handler,当程序遇到问题，并满足声明条件则执行回调**

*   执行操作：continue,exit；

*   条件：sqlstate 值，sqlwarning(01开头错误码)，not found(02开头错误码),sqlexception（其他情况）；

*   错误码查询：<https://dev.MySQL.com/doc/MySQL-errors/8.0/en/server-error-reference.html>

```sql
create function 存储名称(in 入参 类型,out 出参 类型)
begin
    declare 执行操作 handler for 条件 回调
    # 以下效果相同
    declare exit handler for sqlstate '02000';
    declare exit handler for not found;
end;
```

#### 存储函数

*   **有返回值的存储过程，参数只能是 in**

*   characteristic\:deterministic(同参同结果)，no sql(没有sql语句)，reads sql data(只读)

```sql
create function 存储名称(in 入参 类型)
returns 数据类型 characteristic
begin
    sql语句...
    return 返回值;
end;
```

#### 触发器

*   **挂载在表上，行级触发**

*   new：表示准备或已执行的数据

*   old：修改前数据或已删除的数据

*   **创建**

```sql
create trigger 触发器名称 (before | after) (insert | update | delete) on 表 for each row
begin
    sql...
end;
```

*   **查看**

```sql
show trigger;
```

*   **删除**

```sql
#默认当前数据库，可以指定
drop trigger (表.)触发器名称;
```

### 锁

#### 全局锁

*   **本服务器上MySQL的所有库全部锁定，禁止DML和DDL操作，允许DQL操作**

```sql
#加锁
FLUSH TABLES WITH READ LOCK;
#备份操作
mysqldump ...
#解锁
unlock tables;
```

#### 表锁

*   **查看上锁表**

```sql
SHOW OPEN TABLES WHERE In_use > 0;
```

##### 锁类型

*   **读锁，禁止所有会话DML和DDL操作，允许所有会话DQL操作**

```sql
# 本会话
lock tables 表 read;
select * from 表; √
insert into 表 value (值...); ×
unlock tables;
```

*   **写锁，允许本会话DQL、DML和DDL操作，禁止其他会话DQL、DML和DDL操作**

```sql
# 本会话
lock tables 表 write;
select * from 表; √
insert into 表 value (值...); √
unlock tables;
```

##### 元数据锁（MDL）

*   访问自动加锁，避免DML和DDL冲突；
*   事务中访问表，限制针对表结构的操作；

| SQL                                        | 锁类型 | 说明                    |
| ------------------------------------------ | --- | --------------------- |
| lock tables 表 read                         | 读锁  | 所有会话都能读               |
| lock tables 表 write                        | 写锁  | 只有本会话能读写              |
| select、select ... lock in share mode       | 读锁  | 兼容其他会话DDL操作，但与DML操作冲突 |
| insert、update、delete、select ... for update | 读锁  | 兼容其他会话DDL操作，但与DML操作冲突 |
| alter table ...                            | 写锁  | 与其他会话DML和DDL操作冲突      |

*   查看元数据锁

```sql
select object_type,object_schema,object_name,lock_type,lock_duration from performance_schema.metadata_locks;
```

##### 意向锁

*   **表锁和行锁冲突关系**

*   意向锁由DDL操作对表产生，先锁表后DDL操作不会产生意向锁，但会让DDL等待；

*   意向共享锁（IS）：兼容读锁，冲突写锁；

*   意向排他锁（IX）：与读锁和写锁都冲突；

*   **查看意向锁**

```sql
select object_schema,object_name,index_name,lock_type,lock_mode,lock_data from performance_schema.data_locks;
```

#### 行级锁

*   索引上加锁；
*   查看表行锁情况

```sql
select object_schema,object_name,index_name,lock_type,lock_mode,lock_data from performance_schema.data_locks;
```

##### 行锁（Record Lock）

*   允许在RC、RR隔离级别下，锁定单行数据，防止其他事务update和delete操作；

*   select使用唯一索引时，自动给上行锁；

*   select不使用索引时，升级为表锁；

*   **类型分为：读（共享）锁（S）和 写（排他）锁（X）**

| 类型 | S  | X  |
| -- | -- | -- |
| S  | 兼容 | 冲突 |
| X  | 冲突 | 冲突 |

| SQL                          | 类型   | 说明   |
| ---------------------------- | ---- | ---- |
| insert                       | X    | 自动加锁 |
| update                       | X    | 自动加锁 |
| delete                       | X    | 自动加锁 |
| select（索引）                   | 无    | 无    |
| select（无索引）                  | 升级表锁 | 自动加锁 |
| select... lock in share mode | 共享锁  | 手动   |
| select... for update         | 排他锁  | 手动   |

##### 间歇锁（Gap Lock）

*   允许在RR隔离级别下，锁定索引左间隙，防止其他事务insert，产生幻读；
*
*   加锁操作，等值查询不存在的唯一索引，优化为间隙锁；
*   加锁操作，等值查询非唯一索引，n个匹配值的临键锁，最右值加右侧间隙锁，此区域不允许新值插入；
*   加锁操作，范围查询唯一索引，匹配值加行锁，代表方向的虚拟记录加临键锁，顺着方向离匹配值最近的值加临键锁；

##### 临键锁（Next-Key Lock）

*   允许在RR隔离级别下，InnDB使用临键锁进行搜索和索引扫描，即左间隙锁+数据行锁；

### InnoDB引擎

#### 逻辑存储结构

| 单元            | 呈现方式                                                                    | 包含关系                               |
| ------------- | ----------------------------------------------------------------------- | ---------------------------------- |
| 表（tablespace） | ibd文件                                                                   | 多个段，三个类型                           |
| 段（segment）    | 数据段（Leaf node segment）、索引段（Non-leaf node segment）、回滚段（Rollback segment） | 多个区                                |
| 区（Extent）     | 存储块（1M）                                                                 | 最多64页，每次扩容4-5个区                    |
| 页（Page）       | 最小的存储单元（16KB）                                                           | 最多16行                              |
| 行（Row）        | 占1k空间                                                                   | Trx\_id、Roll\_pointer、col1、col2... |

*   B+树高度n与最大存储量的关系：1170(n-1)\*16 byte;
*   1页包含16行，每行占1k，指针6byte，主键8byte;

```math
key * 8 + (key + 1) * 6 = 16 * 1024\\
key ≈ 1170
```

#### 内存结构

*   **缓冲池（Buffer Pool）**

*   读取全部或者部分数据进入内存区；

*   执行DQL和DML操作，并标记页为空闲页（free page），干净页（clean page）和脏页（dirty page）；

*   把脏页以设置的频率刷新到磁盘；

*   **更改缓冲区（Change buffer）**

*   仅针对非唯一二级索引页；

*   避免删除和更新导致的索引树的页分类和页合并，造成大量磁盘IO；

*   读取全部或者部分数据进入更改缓冲区;

*   以设置的频率合并到磁盘；

*   同上（缓冲池处理）；

*   **日志缓冲区（Log Buffer）**

*   事务操作越大，缓冲区也需要扩容；

*   全局变量缓冲区大小（默认16M）：innodb\_log\_buffer\_size；

*   全局变量日志刷新到磁盘时机：innodb\_flush\_log\_at\_trx\_commit；

| 状态码 | 说明                 |
| --- | ------------------ |
| 0   | 每秒写入并刷新到磁盘         |
| 1   | 提交事务时写入，并刷新到磁盘     |
| 2   | 提交事务后写入，并每秒一次刷新到磁盘 |

*   **自适应哈希索引（Adaptive Hash Index）**

*   优化缓冲池数据查询，自动完成；

*   全局变量开关：adaptive\_hash\_index

#### 磁盘结构

*   **系统表空间（System Tablespace）**

*   主要时更改缓冲区的存储区域；

*   独立表空间关闭时，所有表索引和数据存在系统表空间；

*   全局变量系统表空间名：innodb\_data\_file\_path ；

*   **独立表空间（File-Per-Table Tablespaces）**

*   每个表都有独立表空间；

*   全局变量开关：innodb\_file\_per\_table（默认开启）；

*   **通用表空间（General Tablespaces）**

```sql
create tablespace ts_表空间名 add datafile 文件名.ibd engine = innodb;
use 库名;
create table 表名(z字段...) engine = innodb tablespace ts_表空间名;
```

*   多个表公用表空间可以在处理DQL和DML时节约内存占用

*   **临时表空间（Temporary Tablespaces）**

*   使用会话会创建在临时表空间中创建会话临时表和全局临时表；

*   **双写缓存区（Doublewrite Buffer Files）**

*   两个文件：ib\_xxxx\_x.dblwr

*   数据页从Buffer Pool 刷新到磁盘钱，先写入双写缓冲区，便于系统异常时恢复；

*   **撤销表（Undo Log）**

*   Undo Tablespace 存储 1024个 log segemnt；

*   undo log实现事务原子性；

*   存储一条原始版本记录；

*   [提供回滚和MVCC（多版本并发控制）](#undo-log版本链)；

*   事务提交不会立即删除，MVCC也会使用；

*   两个默认撤销表空间文件（16M），undo\_001和undo\_002；

*   **重做日志（Redo Log）**

*   实现事务持久性

*   事务中进行操作时将日志写入重做日志缓冲区（redo log buffer），这叫WAL（日志先行）；

*   提交时根据innodb\_flush\_log\_at\_trx\_commit控制刷盘时机，日志刷入重做日志文件（redo logo）；

*   重做日志文件（redo logo）有两个文件：ib\_logfile0,ib\_logfile1循环写入，确保刷盘后清除；

*   检查点：LSN是日志的逻辑序列号

*   系统崩溃时会从redo logo文件中读取最近检查点对应的LSN日志，进行重新刷盘;

#### 后台线程

*   **主线程（Master Thread）**

*   调度其他线程；

*   刷盘，保持一致性；

*   脏页刷新、合并插入缓存、undo页回收

*   **IO线程（IO Thread）**

| 线程类型          | 默认个数 | 职责      |
| ------------- | ---- | ------- |
| Read          | 4    | 读       |
| Write         | 4    | 写       |
| Log           | 1    | 日志缓冲区刷盘 |
| Insert buffer | 1    | 写缓冲区刷盘  |

```sql
# 查看innodb 情况
show engine innodb status;
```

*   **清除线程（Purge Thread）**

*   清除已提交事务的undo logo；

*   **页清理者线程（Page Cleaner Thread）**

*   协助主线程将脏页刷盘，减轻主页压力，减少阻塞；

#### MVCC原理

*   **当前读**

*   对读取记录进行加锁；

*   **<a id="snapshot-read">快照读</a>**

*   select（无锁），读取可见版本；

*   RC下每次快照读都会生成[读视图](#ReadView)；

*   RR下事务中第一次读取就是快照读，第二次读取同一条是[读视图](#ReadView)；

*   Serializable下为当前读；

#### 隐藏字段

*   db\_trx\_id：最近一次修改的事务ID；

*   db\_roll\_ptr：回滚指针，指向这条记录的上一个版本；

*   db\_row\_id：隐藏主键，没有主键的情况下，自动生成；

*   **查看方式**

```shell
ibd2sdi 表空间名.ibd
```

#### undo log版本链

*   **通过 db\_trx\_id 和db\_roll\_ptr记录上一个事务和数据版本，记录在undo log表中，类似栈。**

#### ReadView

*   快照读SQL执行时,MVCC根据undo log版本链逐条匹配规则，直到规则成立，返回该版本数据；

| 字段               | 含义                   |
| ---------------- | -------------------- |
| m\_ids           | 当前活跃的事务id合集          |
| min\_trx\_id     | 最小活跃事务id             |
| max\_trx\_id     | 预分配事务ID（自增，已使用的最大+1） |
| creator\_trx\_id | readview 创建者的事务id    |

| 条件                                                                | 访问性 | 原因                                        |
| ----------------------------------------------------------------- | --- | ----------------------------------------- |
| trx\_id == cretor\_trx\_id                                        | √   | 数据的最新版本是由当前事务提交的                          |
| trx\_id < min\_trx\_id                                            | √   | 活跃的事务版本大于提交版本，当前表中的数据是以前提交的               |
| trx\_id > max\_trx\_id                                            | ×   | 过滤异常情况，异常事务或者手动修改trx\_id，导致大于max\_trx\_id |
| (min\_trx\_id <= trx\_id <= max\_trx\_id) && !(trx\_id in m\_ids) | √   | 表中数据是之前活跃的事务提交的                           |

### 系统库

| 数据库                 | 含义                                     |
| ------------------- | -------------------------------------- |
| MySQL               | MySQL系统架构下，数据库结构元数据表                   |
| information\_schema | 数据库引擎架构下，数据库结构元数据表                     |
| performance\_schema | 性能监控架构下，数据库结构元数据表                      |
| sys                 | 利用performance\_schema性能数据库进行性能调优和诊断的视图 |

### MySQL命令工具

*   **MySQL 连接工具**

```shell
mysql [-u用户名 -p密码 -h域名或ip -P端口号(默认：3306) [库名 -e"sql语句"]; 
```

*   **mysqladmin 管理工具**

```shell
mysqladmin -h; #查看命令api
mysqladmin  [-u用户名 -p密码 -h域名或ip -P端口号(默认：3306)] command command ...;
```

*   **<a id="mysqlbinlog">mysqlbinlog 二进制日志工具</a>**

*   \> 输出文件.txt 和 -r文件路径.txt 目标一致，实现方式不同；

| 选项                  | 说明                      |
| ------------------- | ----------------------- |
| -s                  | 简要内容                    |
| -d库名                | 指定数据库                   |
| -r文件路径              | 输出为txt                  |
| -v row数据改成sql语句     |                         |
|                     | -vv row数据改成sql语句并输出注释信息 |
| --start-datetime="" | 开始时间                    |
| --stop-datetime=""  | 结束时间                    |
| --start-position=   | 开始字节下标                  |
| --stop-position=    | 结束字节下标（不包含）             |

```shell
mysqlbinlog -u用户名 -p密码 [options] binlog.编码;
```

*   **mysqlshow 对象查找工具**

| 选项      | 说明   |
| ------- | ---- |
| --count | 统计信息 |
| -i      | 状态信息 |

```shell
mysqlshow -u用户名 -p密码 [库 表 字段] [options]; 
```

*   **mysqldump 备份迁移工具**

| 选项                      | 说明                                                  |
| ----------------------- | --------------------------------------------------- |
| --all-databases         | 备份所有库                                               |
| --databases/-B 库名 库名... | 备份指定库                                               |
| 库名 表名                   | 备份指定表                                               |
| --single-transaction    | InnoDB不加锁备份                                         |
| --add-drop-database     | 数据库先删后创建                                            |
| --add-drop-table        | 表先删后创建                                              |
| -n                      | 不包含库创建语句                                            |
| -t                      | 不包含表创建语句                                            |
| -d                      | 不包含数据                                               |
| -T 文件目录                 | 生成两文件：结构.sql和数据.txt，仅生效于全局变量 secure\_file\_priv 目录下 |

```sql
#备份
mysqldump -u用户名 -p密码 [options] > 备份文件路径.sql
```

*   **mysqlimpot/source 导入工具**

```shell
# 导入mysqldump导出的txt文件,仅生效于全局变量 secure_file_priv 目录下
mysqlimpot [options] 表 文件.txt 文件.txt ...
```

```sql
# 导入sql文件
source 文件路径.sql
```

### 运维

#### 错误日志

*   默认是/var/log/mysqld.log

```sql
show variables '%log_error';
```

```shell
tail -f 
```

#### 二进制日志（binlog）

*   **记录所有DDL和DML，不包括DQL，用于数据恢复和主从复制**

```sql
show variables '%log_bin';
```

*   **日志格式**

| 格式        | 含义                       |
| --------- | ------------------------ |
| statement | sql语句                    |
| row       | 行数据（默任）                  |
| mixed     | 以上两种，默认statement，特殊情况row |

*   [查看日志工具](#mysqlbinlog)

*   **日志清理**

| 指令                               | 含义                 |
| -------------------------------- | ------------------ |
| reset master                     | 删除全部日志，编号从000001开始 |
| purge master logs to "binlog.编号" | 删除编号之前所有日志         |
| purge master logs before "日期时间"  | 删除 日期时间之前产生的日志     |

#### 查询日志

*   **所有的操作记录，操作平凡日志会很大；**

```sql
show variables '%general';
```

```ini
#/etc/my/cnf
general_log = 1;
general_log_file = 日志文件名字.log（默认localhost.log）
```

#### 慢查询日志

*   **开关情况**

```sql
show variables like 'slow_query_log';
```

*   **配置文件 /etc/my.cnf，慢日志文件 /var/lib/MySQL/localhost-slow\.log;**

```ini
#开启：1 关闭：2
slow_query_log = 1
#判定慢查询sql语句执行时间阈值，单位秒，默认10
long_query_time = 秒数
#慢管理语句
log_slow_admin_statements = 1;
#未使用索引的语句
log_queries_not_using_indexes = 1;
```

```shell
systemctl restart mysqld
```

### 主从复制

*   将主库数据变更同步到从库，保证主从一致；
*   数据备份，失败迁移，读写分离，降低单库读写压力；

```mermaid
graph TB
    subgraph master
    A[(database)] 
    --> B[DML,DDL]
    --> C[binlog]
    end
    subgraph slave
    F[(database)]
    D[SQLthread] -->|write| F
    C -->|replay| E[IOthread]
    E -->|read| C
    E --> G[replay log]
    G -->|replay| D
    D -->|read| G
    end
    classDef database fill:#4CAF50,stroke:#333,color:white;
    class A,F database;
    classDef thread fill:#2196F3,stroke:#333,color:white;
    class E,D thread;
    classDef log fill:#9C27B0,stroke:#333,color:white
    class C,G log;
```

#### 主库搭建

1.确保服务器3306端口已开放；
2.修改配置 /etc/my.cnf；

```ini
    # 集群中id唯一
    server-id = 1

    # 1：只读，2：读写
    read only = 0

    # 忽略数据库
    binlog-ignore-db = 库名

    # 指定同步的库
    binlog-do-db = 库名
```

3.重启服务；

```shell
systemctl restart mysqld
```

4.创建带有主从复制权限的账号；

```sql
create user '用户名'@'%' identified by '密码';
grant replication slave on *.* to '用户名'@'%';
```

5.查看二进制日志坐标，获取file和position；

```sql
show master status;
```

#### 从库搭建

1.修改配置 /etc/my.cnf；

```ini
    # 集群中id唯一
    server-id = 2
    
    # 1：只读，2：读写
    read only = 1

    # 超管只读
    super-read-only = 1
```

2.重启服务；

```shell
systemctl restart mysqld
```

3.输入主库信息；

```sql
# 8.0.23及以上
change replication source to source_host="ip地址",source_user="账号",source_password="密码",source_log_file="主库中获取的file名称",source_log_pos="主库中获取的位置号";
# 8.0.23以下
change master to master_host="ip地址",master_user="账号",master_password="密码",master_log_file="主库中获取的file名称",master_log_pos="主库中获取的位置号";
```

4.开始同步；

```sql
#8.0.22及以上
start replica;
#8.0.22以下
start slave;
```

5.查看主从同步状态

*   主要看 Replica\_Io\_Running\:Yes 和 Replica\_SQL\_Running\:Yes

```sql
#8.0.22及以上
show replica status;
#8.0.22以下
show slave status;
```

### 分库分表

#### 拆分策略

*   **垂直拆分**

*   垂直分库：以表为依据，根据业务不同表拆分到不同服务器，并集才是全量数据；

*   垂直分表：以字段为依据，根据字段属性将不同字段拆分到不同表中，通过一列主键、外键关联，并集才是全量数据；

*   **水平拆分**

*   水平分库：以字段为依据，按照一定的策略，将库数据拆分到多个库中，并集才是全量数据；

*   水平分表：以字段为依据，按照一定的策略，将表数据拆分到多表库中，并集才是全量数据；

#### 实现技术

*   **shardingJDBC：基于AOP原理，在应用程序对本地sql的拦截，解析、改写、路由处理。需自行编码配置实现，只支持java，性能高。**

*   **MyCat：数据库分库分表中间件，不用调整代码即可实现分库分表，支持多种语言，性能一般。**

#### MyCat

*   **中间件服务器安装JDK和MyCat，分片服务器安装MySQL**

```mermaid
graph TD

subgraph Mycat
    subgraph 逻辑库
        S[/Schema\]
    end
    subgraph 逻辑表
        TA[[TableA]]
        TB[[TableB]]
    end
    subgraph 分片节点
        DN1((DataNode1))
        DN2((DataNode2))
        DN3((DataNode3))
        DN4((DataNode4))
        DN5((DataNode5))
        DN6((DataNode6))
    end
    S --> TA
    S --> TB
    
    TA -->|分片规则| DN1
    TA -->|分片规则| DN2
    TA -->|分片规则| DN3
    
    TB -->|分片规则| DN4
    TB -->|分片规则| DN5
    TB -->|分片规则| DN6
end
subgraph 节点主机
    DN1 --> C[(分片服务器)]
    DN2 --> D[(分片服务器)]
    DN3 --> E[(分片服务器)]
    DN4 --> F[(分片服务器)]
    DN5 --> G[(分片服务器)]
    DN6 --> H[(分片服务器)]
end
```

##### 安装步骤

1.下载java1.8的压缩包和MyCat1.6.6的压缩包
2.上传服务器并解压；

```shell
tar -zxvf java压缩包名
```

3.配置环境变量,并重新执行

```shell
vim /etc/profile
```

```markdown
JAVA_HOME=java安装路径
PATH=$JAVA_HOME/bin:$PATH
```

```shell
source /etc/profile
```

4.验证是否安装完成

```shell
java -version
```

5.上传服务器并解压;

```shell
tar -zxvf MyCat压缩包名
```

6.打开解压出的lib，检查MySQL-connector-java的版本，过低就替换8.0.22版本以上的,并给文件授权；

```shell
chmod 777 新上传的mysql-connector-java;
```

##### 配置

1.打开Mycat/config;

```shell
cd mycat文件路径;
```

2.分片规则查询rule.xml；

*   范围分片: 固定数据库容量，满容量切换；

```xml
<tableRule name="auto-sharding-long'> 
    <rule>
        <columns>数字类型字段</columns>
        <algorithm>rang-long</algorithm>
    </rule>
</tableRule>

<function name="rang-long" class="io.mycat.route.function.AutoParitionByLong">
    <property name="mapfile">autopartition-long.txt</property>
</function>

#规则文件
0-500M=0
500M-1000M=1
1000M-1500M=2
```

*   取模分片：id%数据库节点数量,分别写入对应节点；

```xml
<tableRule name="mod-long'> 
    <rule>
        <columns>数字类型字段</columns>
        <algorithm>mod-long</algorithm>
    </rule>
</tableRule>

<function name="mod-long" class="io.mycat.route.function.ParitionByMod">
    <property name="count">分片节点数</property>
</function>
```

*   一致性hash：适用于uuid等非自增主键,计算hash自动分类；

```xml
<tableRule name="sharding-by-murmur'> 
    <rule>
        <columns>字符串字段</columns>
        <algorithm>murmur</algorithm>
    </rule>
</tableRule>

<function name="murmur" class="io.mycat.route.function.ParitionByMurmurHush">
    <property name="seed">0</property>
    <property name="count">分片节点数</property>
    <property name="virtualBucketTimes">160</property>
</function>
```

*   枚举：适合按状态值来分片；

```xml
<tableRule name="sharding-by-intfile-enumstatus'> 
    <rule>
        <columns>枚举值字段</columns>
        <algorithm>hash-int</algorithm>
    </rule>
</tableRule>

<function name="hash-int" class="io.mycat.route.function.ParitionByFileMap">
    <property name="defaultNode">默认节点</property>
    <property name="mapfile">partition-hash-int.txt</property>
</function>

#规则文件
[状态值]=[分片节点下标]
1=0
2=1
3=2
```

*   应用指定算法：自定义字段截取规则；

```xml
<tableRule name="sharding-by-substring'> 
    <rule>
        <columns>字符串字段</columns>
        <algorithm>sharding-by-substring</algorithm>
    </rule>
</tableRule>

<function name="sharding-by-substring" class="io.mycat.route.function.PartitionDirectBySubstring">
    <property name="startIndex">开始索引</property>
    <property name="size">截取长度</property>
    <property name="partitonCount">分片节点数量</property>
    <property name="defaultPartiton">默认分片节点下标</property>
</function>
```

*   固定分片hash算法：取二进制id低10位与1111111111进行位&运算；

```xml
<tableRule name="sharding-by-long-hash'> 
    <rule>
        <columns>数字类型字段</columns>
        <algorithm>sharding-by-long-hash</algorithm>
    </rule>
</tableRule>
# 前a个分片服务器长度为k,下b个分片服务器长度为m...
# 分片长度默认最大是1024
# a+b+... = 分片节点数
# a * k + b * m <= 1024
<function name="sharding-by-long-hash" class="io.mycat.route.function.PartitionByLong">
    <property name="partitonCount">a,b...</property>
    <property name="partitonLength">k,m...</property>
</function>
```

*   字符串hash解析：截取指定位置的子字符串，计算hash值，再与1023进行二进制位&运算；

```xml
<tableRule name="sharding-by-stringhash'> 
    <rule>
        <columns>字符串字段</columns>
        <algorithm>sharding-by-stringhash</algorithm>
    </rule>
</tableRule>
# 前a个分片服务器长度为k,下b个分片服务器长度为m...
# 分片长度默认最大是1024
# a+b+... = 分片节点数
# a * k + b * m <= 1024
# 截取字符串下标start到end
<function name="sharding-by-stringhash" class="io.mycat.route.function.PartitionByString">
    <property name="partitonCount">a,b...</property>
    <property name="partitonLength">k,m...</property>
    <property name="hashSlice">start:end</property>
</function>
```

*   按天分片：按指定日期天数进行分片，自动循环；

```xml
<tableRule name="sharding-by-date'> 
    <rule>
        <columns>日期字段</columns>
        <algorithm>sharding-by-date</algorithm>
    </rule>
</tableRule>
# (sEndDate - sBeginDate) / sPartitionDay = 分片节点数量
# 到达sEndDate自动开始新一轮分片周期
<function name="sharding-by-date" class="io.mycat.route.function.PartitionByDate">
    <property name="dateFormat">yyyy-MM-dd</property>
    <property name="sBeginDate">开始日期</property>
    <property name="sEndDate">结束日期</property>
    <property name="sPartitionDay">间隔天数</property>
</function>
```

*   按月分片：按自然月进行分片，自动循环；

```xml
<tableRule name="sharding-by-month'> 
    <rule>
        <columns>日期字段</columns>
        <algorithm>partbymonth</algorithm>
    </rule>
</tableRule>
# sEndDate月份 - sBeginDate月份 = 分片节点数量
# 到达sEndDate自动开始新一轮分片周期
<function name="partbymonth" class="io.mycat.route.function.PartitionByMonth">
    <property name="dateFormat">yyyy-MM-dd</property>
    <property name="sBeginDate">开始日期</property>
    <property name="sEndDate">结束日期</property>
</function>
```

3.编辑schema.xml;

*   逻辑库名：区分大小写；
*   rule 拆分规则：详情见rule.xml；
*   primaryKey：表的主键；
*   sqlMaxLimit: 如果查询未指定limit分页，列表返回结果上限值；
*   maxCon/minCon 最大/小连接数；
*   balance 负载策略:0（不开启）， 1（读随机分发从库和备用主库），2（读写随机分发主从库），3（读随机分发到从库）；
*   writeType：0（节点挂了就切换下一个），1（随机分发）；
*   switchType:-1（不自动切换），1（自动切换下一个主库），2（延迟最小从节点替代主节点），3（多主集群，自动选择健康节点）
*   dbDriver：驱动，支持native和jdbc；
*   type\:global(全局表)；

```xml
<?xml version="1.0"?>
<!DOCTYPE mycat:schema SYSTEM "schema.dtd">
<mycat:schema xmlns:mycat="http://io.mycat/"> 
    <schema name="水平分表逻辑库名" checkSQLschema="true" sqlMaxLimit="100">
        <table name="表名" dataNode="分片节点名1,分片节点名2,分片节点名3" rule="分片规则" />
    </schema> 
    <schema name="垂直分库逻辑库名" checkSQLschema="true" sqlMaxLimit="100">
        <table name="表名" dataNode="分片节点名1,分片节点名2,分片节点名3" primaryKey="主键" type="global" />
        <table name="表名" dataNode="分片节点名1" primaryKey="主键" />
        <table name="表名" dataNode="分片节点名1" primaryKey="主键" />
        <table name="表名" dataNode="分片节点名2" primaryKey="主键" />
        <table name="表名" dataNode="分片节点名2" primaryKey="主键" />
        <table name="表名" dataNode="分片节点名3" primaryKey="主键" />
    </schema>
    <dataNode name="分片节点名1" dataHost="节点主机名1" database="节点主机库名" />
    <dataNode name="分片节点名2" dataHost="节点主机名2" database="节点主机库名" /> 
    <dataNode name="分片节点名3" dataHost="节点主机名3" database="节点主机库名" /> 
    <dataHost name="节点主机名1" maxCon="1000" minCon="10" balance="0" writeType="0" dbType="mysql" dbDriver="jdbc" switchType="1" slaveThreshold="100"> 
        <heartbeat>select user()</heartbeat>
        <writeHost host="写节点的逻辑名称" url="jdbc:mysql://ip:端口?serverTimezone=Asia/Beijing&amp;characterEncoding=utf8" user="数据库账号" password="数据库密码" />;
    </dataHost> 
    <dataHost name="节点主机名2" maxCon="1000" minCon="10" balance="0" writeType="0" dbType="mysql" dbDriver="jdbc" switchType="1" slaveThreshold="100">
        <heartbeat>select user()</heartbeat>
        <writeHost host="写节点的逻辑名称" url="jdbc:mysql://ip:端口?serverTimezone=Asia/Beijing&amp;characterEncoding=utf8" user="数据库账号" password="数据库密码" />
    </dataHost> 
    <dataHost name="节点主机名3" maxCon="1000" minCon="10" balance="0" writeType="0" dbType="mysql" dbDriver="jdbc" switchType="1" slaveThreshold="100">
        <heartbeat>select user()</heartbeat> 
        <writeHost host="写节点的逻辑名称" url="jdbc:mysql://ip:端口?serverTimezone=Asia/Beijing&amp;characterEncoding=utf8" user="数据库账号" password="数据库密码" />
    </dataHost>
</mycat\:schema>
```

4.服务配置 server.xml

*   serverPort 设置端口号
*   check：是否开启DML权限检查
*   dml:==增改查删==权限，就近原则

```markdown
    <system>
        <property name="serverPort">8066</property>
        <property name="managePort">9066</property>
    </system>
    <user name="账户" defaultAccount="true">
        <property name="password">密码</property>
        <property name="schemas">逻辑库名,逻辑库名</property>
       <property name="readOnly">false</property>
        <privileges check="true">
            <schema name="逻辑库名' dml="0110">
                <table></table>
                <table></table>
            </schema>
       </privileges>
    </user>
```

##### 启动服务

1.运行，监听8066端口；

```shell
# 启动
bin/mycat start;
# 停止
bin/mycat stop;
```

2.查看状态: MyCAT Server startup successfully；

```shell
tail -f /mycat/logs/mycat.log
```

3.进入mycat,同MySQL

```shell
mysql -h 域名 -P 8066 -u root -p;
```

##### 使用

1.跨分片联合查询

*   全局表

```markdown
# schema.xml
<table name="表名" dataNode="分片节点名1,分片节点名2,分片节点名3" primaryKey="主键" type="global" />
```

##### 监控管理

*   **命令工具**

| 命令                | 功能            |
| ----------------- | ------------- |
| show @@help       | mycat管理工具帮助文档 |
| show @@version    | mycat版本       |
| reload @@config   | 重载配置文件        |
| show @@datasource | 数据源信息         |
| show @@datanode   | 查看分片节点信息      |
| show @@threadpool | 查看线程池信息       |
| show @@sql        | 查看执行sql       |
| show @@sql.sum    | 查看执行的sql统计    |

*   **图形化界面安装**

*   zookeeper-3.4.6

```shell
# 下载上传zookeeper-3.4.6.tar.gz;
tar -zxvf zookeeper-3.4.6.tar.gz -C /usr/local;
cd /usr/local/zookeeper-3.4.6;
mkdir data;
cd config;
mv zoo_sample.cfg zoo.cfg;
vim zoo.cfg;
dataDir=/usr/local/zookeeper-3.4.6/data
cd /usr/local/zookeeper-3.4.6
bin/zkServer.sh start;
bin/zkServer.sh status;
```

*   Mycat-web

```shell
# 下载上传Mycat-web.tar.gz;
tar -zxvf Mycat-web.tar.gz -C /usr/local;
# 查看zookeeper端口
vim /usr/local/mycat-web/WEB-INF/classes/mycat.properties;
zookeeper=ip:2181

cd /usr/local/mycat-web;
sh start.sh;

#访问IP:8082
```

### 读写分离

```mermaid
flowchart LR
    service[服务端]--->mycat[Mycat]
    mycat--->|writeHost|db1
    mycat-->|readHost|db2
    subgraph DB
        direction TB
        db1[(主数据库)]-->|主从复制|db2[(从数据库)]
    end
```

#### 一主一从读写分离配置

```xml
#schema.xml
<schema name="逻辑库名" checkSQLschema="true" sqlMaxLimit="100" dataNode="节点名称">
</schema>
<dataNode name="节点名称" dataHost="主机名称" database="库名" />
<dataHost name="主机名称" maxCon="1000" minCon="10" balance="1" writeType="0" dbType="mysql" dbDriver="jdbc">
    <heartbeat>select user()</heartbeat>
    <writeHost host="master" url="jdbc:mysql://ip:端口" user="root" password="1234">
        <readHost host="slave" url="jdbc:mysql://ip:端口" user="root" password="1234" />
    </writeHost>
</dataHost>

#server.xml
<user name="账户" defaultAccount="true">
    <property name="password">密码</property>
    <property name="schemas">逻辑库名,逻辑库名</property>
</user>
```

#### 双主双从读写分离配置

```mermaid
flowchart TB
    service[服务端]--->mycat[Mycat]
    mycat--->|writeHost|master1
    mycat-->|readHost|slave1
    mycat--->|readHost|master2
    mycat-->|readHost|slave2
    subgraph 备
        master2[(master2)]-->|主从复制|slave2[(slave2)]
    end
     subgraph 主
        master1[(master1)]-->|主从复制|slave1[(slave1)]
    end
```

*   **搭建**

*   修改两个主库配置

```shell
vim /etc/my.cnf
# 文件内容
server-id=主库id
binlog-do-db=库名
binlog-do-db=库名
binlog-do-db=库名
log-slave-updates

systemctl restart mysqld;
```

```sql
create user '账号'@'%' identified with mysql_native_password by '密码';
grant replication slave on *.* to '账号'@'%';

show master status;
# 检查file、position、binlog_do_db是否一致；

change replication source to source_host="另一主库ip地址",source_user="另一主库账号",source_password="密码",source_log_file="另一主库中获取的file名称",source_log_pos="另一主库中获取的位置号";

start slave;
show slave status\G;
# 查看 slave_io_running和slave_sql_running都是yes;
```

*   修改两个从库配置

```shell
vim /etc/my.cnf
# 文件内容
server-id=从库id

systemctl restart mysqld;
```

```sql
change replication source to source_host="对应主库ip地址",source_user="对应主库账号",source_password="密码",source_log_file="对应主库中获取的file名称",source_log_pos="对应主库中获取的位置号";

start slave;
show slave status\G;
```

*   mycat读写分离配置

```xml
#schema.xml
<schema name="逻辑库名" checkSQLschema="true" sqlMaxLimit="100" dataNode="节点名称">
</schema>
<dataNode name="节点名称" dataHost="主机名称" database="库名" />
<dataHost name="主机名称" maxCon="1000" minCon="10" balance="1" writeType="0" switchType="1" dbType="mysql" dbDriver="jdbc">
    <heartbeat>select user()</heartbeat>
    <writeHost host="主库名1" url="jdbc:mysql://ip:端口" user="root" password="1234">
        <readHost host="从库名1" url="jdbc:mysql://ip:端口" user="root" password="1234" />
    </writeHost>
    <writeHost host="主库名2" url="jdbc:mysql://ip:端口" user="root" password="1234">
        <readHost host="从库名2" url="jdbc:mysql://ip:端口" user="root" password="1234" />
    </writeHost>
</dataHost>

#server.xml
<user name="账户" defaultAccount="true">
    <property name="password">密码</property>
    <property name="schemas">逻辑库名,逻辑库名</property>
</user>
```

```shell
bin/mycat stop;
bin/mycat start;
```

