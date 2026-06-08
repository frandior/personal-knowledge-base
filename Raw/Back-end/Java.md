[TOC]

# 介绍

*   JDK（开发环境）\:JVM+核心类库+开发工具
*   JRE（运行环境）\:JVM+核心类库+运行工具
*   JVM（虚拟机）:编译文件运行的地方，不同系统有对应的JVM，达到跨平台的功能

# 基础

> 字面量

字符串类型 ""；
字符类型 '' 且 只能一个单词，如'我'；

> 制表符（'\t'）

System.out.printIn 对前方字符串补空格，至长度为8n，故用于对齐文字

## 内存分配

| 空间    | 作用              |
| ----- | --------------- |
| 栈     | 方法运行时使用的空间      |
| 堆     | 存储对象或者数组（new创建） |
| 元空间   | 存储class文件       |
| 本地方法栈 | JVM             |
| 寄存器   | CPU使用           |

```mermaid
flowchart LR
    subgraph 栈
        subgraph A[mainA方法]
            a[int n = 1]
            intarr1[ int arr1 = 11,22]
            intarr2[ int arr2 = 11,22]
        end
        subgraph B[mainB方法]
            intarr3[ int arr3 = 78,72]
            intarr4( int arr4 = arr3 )
        end
    end
    subgraph 堆
        arr1[int数组1:11,22]
        arr2[int数组2:11,22]
        arr3[int数组3:78,72]
    end
    intarr1--->|0x0011|arr1
    intarr2--->|0x0012|arr2
    intarr3--->|0x0013|arr3
    intarr4--->|0x0013|arr3
    classDef fun fill:#4CAF50,stroke:#333,color:white;
    class A,B fun;
```

## 基本数据类型

> 取值范围大小关系：double>float>long>int>short>byte

| 类型  | 关键字 |  包装类  | 位数 | 取值范围                              | 说明               |
| --- | ------- | ---- | --- | --------------------------------- | ---------------- |
| 布尔  | bealoon | Bealoon | 1  | true、false                        | 不能转换             |
| 整数  | byte    | Byte | 1  | -2<sup>8</sup>\~ 2<sup>8</sup> -1 |                  |
| -   | short   | Short | 2  | 2<sup>16</sup>                    |                  |
| -   | int     | Integer | 4  | 2<sup>32</sup>                    |                  |
| -   | long    | Long | 8  | 2<sup>64</sup>                    | long n = 999999L |
| 浮点数 | float   | Float | 4  | 2<sup>32</sup>                    | float n = 2.33F  |
| -   | double | Double | 8  | 2<sup>64</sup>                    |                  |
| 字符  | char   | Character | 2  | 2<sup>16</sup>                    |                  |

## 运算

### 隐式转换

*   取值范围小的类型转换取值范围大的数据

```java
int a = 10;
double b = a;
```

*   byte、short、char 运算时，提升为int再运算

```java
byte a = 10;
byte b = 12;
c = a + b //c为int
```

### 强制转换

> 范围大的数据类型转化范围小数据类型，一般不允许

```java
int a = 300;
byte b = (byte) a;
// b < 127
```

> 扩展运算符隐含了强制类型转换

```java
byte a = 1;
a += 1 
//等同于 byte a = (byte)(a+1);
```

### 逻辑运算

> ^ 异或

```java
true ^ true // false
true ^ false // true
```

### 二进制运算

> 加减计算使用补码

*   原码：左一位为符号位，0为正，1为负；
*   反码：正数反码同正数本身，负数反码转换为符号位不变，其余取反，跨0计算问题；
*   补码：正数补码同正数本身，负数反码最后一位+1；

| 十进制数字 | 原码        | 反码        | 补码        |
| ----- | --------- | --------- | --------- |
| +0    | 0000 0000 | 0000 0000 | 0000 0000 |
| -0    | 1000 0000 | 1111 1111 | 0000 0000 |
| -1    | 1000 0001 | 1111 1110 | 1111 1111 |
| -2    | 1000 0010 | 1111 1101 | 1111 1110 |
| -128  | 无         | 无         | 1000 0000 |

### 位运算符

| 运算符 | 含义 | 规则             |
| --- | -- | -------------- |
| &   | 与  | 0：false；1：true |
|     | 或  | 0：false；1：true |
| <<  | 左移 | 向左移动，低位补0      |

> > \| 右移 | 向右抵用，高位补0

```java
int a = 200;
a << 2

0000 0000 0000 0000 0000 0000 1100 1000
0000 0000 0000 0000 0000 0011 0010 0000
```

## 判断

### switch case

> 简写

```java
int number = 1；
switch (number){
    case 1 -> {
        // TODO 
    }
    case 2:
    case 3:
        // TODO 
        break;
    case 4,5 -> // TODO
    default -> // TODO 
}
```

### 循环

*   while先判断后循环
*   do...while先循环后判断

## 引用类型

### 数组

> 动态初始化需指定长度，静态初始化需指定元素

```java
int[] 数组名 = new int[]{元素1，元素2...};
//简写
int[] 数组名 = {元素1，元素2...};
//定长数组
int[] 数组名 = new int[3];
//二位数组
int[][] 数组名 = {{元素1,元素2...},{元素3,元素4...}...};
```

> 默认初始化值

| 类型      | 初始值   |
| ------- | ----- |
| int     | 0     |
| double  | 0.0   |
| string  | 空     |
| bealoon | false |
| 引用数据类型  | null  |

> 交换数据

```java
for(int i=0,j=arr.length-1;i<j;i++,j--){
    int temp = arr[i];
    arr[i] = arr[j];
    arr[j] = temp;
}
```

> 随机索引

```java
Random r = new Random();
int index = r.nextInt(数组长度)；
```

## 方法

```java
public static 返回值类型 方法名 (参数){
    //todo...
    return 返回体;
}
```

### 内存

> 后进先出

```java
public class methodTest{
    public static void main(String[] args){
        int number = 100；
        int[] arrA = {1,2,3,4};
        int[] arrB = {1,2,3,4};
        funA();
        funB(arrA);
        funC(arrA,arrB);
        System.out.println(number);//100
        System.out.println(arrA[1]);//200
    }
    public static void funA(int number){
        number = 200；
       
    }
    public static void funB(int[] arr){
        arr[1] = 200;
    }
    public static void funC(int[] arrA,int[] arrB){
        int[][] arrC = new int[2][];
        arrC[O] = arrA;
        arrC[1] = arrB;
    }
}
```


```mermaid
flowchart TB
    subgraph 栈
        subgraph funC
            arrC["int[][] arrC = new int[2][]"];
            funC2["arrC[O] = arrA"];
            funC3["arrC[1] = arrB"];
        end
        subgraph funB
            funB1["arrA[1]= 200;"] 
        end
        subgraph funA
            funA1[number = 200]
        end
        subgraph main
            main1[int number = 100；]
            arrA["int[] arrA = {1,2,3,4};"]
            main2["funA();"]
            main3["funB();"]
            arrB["int[] arrB = {1,2};"]
            main4["funC();"]
        end
    end
    subgraph 堆
        subgraph 0x001
            arrA1[1]
            arrA2[200]
            arrA3[3]
            arrA4[4]
        end
        subgraph 0x002
            arrB1[1]
            arrB2[2]
        end
        subgraph 0x003
            arrC1[0x001]
            arrC2[0x002]
        end
    end
    arrA--->0x001
    arrB--->0x002
    arrC--->0x003
    arrC1--->0x001
    arrC2--->0x002
    funB1--->arrA2
    classDef fun fill:#4CAF50,stroke:#333,color:white;
    class main,funA,funB,funC fun;
```

## 字符串
> 串池（StringTable）,也叫字符串常量池，在堆内存中

```java
String str1 = 'abc';
String str2 = new String('abc');
Scanner sc = new Scanner(System.in);
String str3 = sc.next()//'abc'
str1 == str2 //false
str1 == str3 //false
```
调用api获取的字符串都是new出来的。


### 字符串比较

 方式 | 基本数据类型 | 引用数据类型
--- | --- | ---
== | 数据值 | 地址值
equals | 数据值 | 数据值
equalsIgnoreCase | 忽略英文大小写数据值 | 忽略英文大小写数据值

> 获取下标位的字符 charAt()

```java
String str = 'abchs';
for(int i = 0;i < str.length;i++){
    char c = str.charAt(i);
};
```
> 字符串转字符数组 toCharArray()

```java
String str = 'abchs';
char arr = str.toCharArray();
String res = new String(arr);
```
> char比较会转为ASCII码进行比较,字符数字转数字,'0'->48

```java
char c = '1';
int n = c - 48;//1
```
### 字符串排序容器（StringBuilder）
> 将字符char转成string

方法名 | 说明
--- | ---
append | 添加并返回本身
reserve | 倒排
length | 返回长度
toString | 转为String

### 字符串间隔容器（StringJoiner）
方法 | 说明
--- | ---
StringJoiner(间隔符号) | 指定间隔符进行拼接
StringJoiner(间隔符号，开始符号，结束符号) | 指定间隔符，开始符号，结束符号进行拼接
add | 添加数据并返回本身
length | 返回长度
toString | 转为字符串

### 拼接规则
> 有变量参与就会在堆中新建空间，没有就在串池复用地址

```java
String str = "a";
String str1 = str+"b";
String str2 = "a"+"b";
String str3 = "ab";

str1 == str3 //false
str2 == str3 //true
```

## 集合

特性 | 集合 | 数组
长度 | 自动扩容 | 固定长度
存储数据类型 | 引用 | 基本和引用

### ArrayList
> 基本数据类型要转换为包装类

```java
ArrayList<String> list = new ArrayList<>();
```

方法名 | 说明
--- | ---
boolean add(E e) | 添加并返回结果
boolean remove(E e) | 删除元素并返回结果
E remove(int index) | 删除指定下标元素，返回原元素
E set(int index,E e) | 修改指定下标元素，返回原元素
E get(int index) | 获取指定下标的元素
int size() | 集合的长度

# API

## system
### exit
> 0：正常停止；1：异常停止

```java
 System.exit(Int status)
```
### currentTimeMillis
> 返回当前系统毫秒时间

```java
 System.currentTimeMillis()
```

### arraycopy
> 数组拷贝，两者类型一直或者子父关系，不超长度

```java
 System.currentTimeMillis(sourceArray,startIndex,targetArray,startIndex,count)
```
## Runtime
> 运行环境对象

```java
 Runtime r = Runtime.getRuntime()
```
### exit
> system.exit的底层源码

```java
 Runtime.getRuntime().exit(0);
```
### availableProcessors
> CPU线程数

```java
 Runtime.getRuntime().availableProcessors();
```

### maxMemory
> 总内存（byte）

```java
 Runtime.getRuntime().maxMemory() / 1024 / 1024;
```
### exec
> 运行cmd方法

```java
 Runtime.getRuntime().exec("命令");
```

## Object
### toString
> 字符串表现形式

```java
Object obj = new Object()
System.out.println(obj,string())
//包名.类名@地址值
```

### equals
> 比较对象地址

实际使用建议重写 `@override`

### clone
> 拷贝：默认浅拷贝

```java
//cloneable 表示可被克隆，标记性接口表现为没有抽象方法
pubilic class 类名 implements cloneable{
    
    publick 类型{}
    @Override
    protected Object clone() throws CloneNotSupportedException{
        return suoper clone();//地址
    }
}
```

### Objects
> Object的工具类

* equals：先非空，再比较对象的equals方法（没重写就是Obeject的方法）
* isNull：是否为null
* nonNull：是否为非null

### BigInteger
> 获取大整数

```java
//获取随机大整数
BigInteger bd1 = new BigInteger(int [值的最大范围且为2的指数],new Random());
//获取指定大整数
BigInteger bd2 = new BigInteger(string [值必须是整数字符串])
//获取指定进制的大整数
BigInteger bd3 = new BigInteger(string [值必须符合进制],[进制值])
//静态方法获取大整数
BigInteger bd4 = BigInteger.valueOf([long类型的取值范围内-16 ~ 16])
```
> 运算方法

* 加法：add;
* 减法：subtract;
* 乘法：multiply;
* 除法：divide;
* 除法[商,余数]：divideAndRemainder;
* 等同：equals;
* 次幂：pow;
* 较大/较小：max/min;
* 转int(范围内)：intValue;
* 转long(范围内)：longValue;

### BigDecima
> 大小数

```java
BigDecimal bd1 = new BigDecimal(0.01) // x 不精确
BigDecimal bd2 = new BigDecimal("0.01") // √
```
> 小于double的取值范围，建议使用静态方法,否则使用构造函数

```java
BigDecimal bd1 = BigDecimal.valueOf(10);
BigDecimal bd1 = new BigDecimal("2.22222222222222222222222222");
```
> 传递0~10的整数，会返回创建好的对象，不会new

```java
BigDecimal bd1 = BigDecimal.valueOf(10.0); //x
BigDecimal bd1 = BigDecimal.valueOf(10);// √
```
> 运算方法

同 BigInter
* 除法：divide(BigDecimal val,精确位数，舍入模式);
```java
BigDecimal bd3 = bd1.divide(BigDecimal bd2,2,RoundingMode.HALF_UP);
```
### 正则表达式
```java
string regex = "\\w+@[\\w&&[^_]]+(\\.[a-zA-Z]{2,3}){1,2}";
邮箱号.matchs(regex)；
```

#### 爬虫
```java
 Pattern p = Pattern.compile(regex); //获取正则表达式对象
 Matcher m = p.matcher(s); //m为匹配实例
 boolean b = m.find() //是否找到，m会记录索引
 String r = m.group() //根据记录的索引进行截取
```

### 时间
#### 格式化
> SimpleDateFormat

```java
SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-DD HH:mm:ss");
Date d = new Date()
String str = sdf.format(d) //格式化
Date date = sdf.parse("2024-11-02 15:30:12")//解析成时间对象
date.getTime() //毫秒数
```
#### 日历对象
> getInstance 获取实例

```java
Calendar c = Calendar.getInstance();
```
> get 返回 [纪元,年,月,一年中的第几周,一个月中的第几周,日期...]

```java
Calendar c = Calendar.getInstance();
init year = c.get(Calendar.YEAR);
init month = c.get(Calendar.MONTH)+1;
init date = c.get(Calendar.DAY_OF_MONTH);
init week = c.get(Calendar.DAY_OF_WEEK)
```

> set 设置

```java
Calendar c = Calendar.getInstance();
c.set(Calendar.YEAR,2023);
```

> add 增加

```java
Calendar c = Calendar.getInstance();
c.add(Calendar.YEAR,1);
```

#### 时区
> ZoneId

#### 标准时间
> Instant

| 方法名 | 说明 |
| --- | --- |
| now() | 获取当前时间 |
| ofEpochMilli(毫秒) | 根据传入的毫秒获取标准时间 |
| ofEpochSecond(秒,纳秒) | 根据时间原点+纳秒数转为标准时间 |
| atZone(ZoneId/of("Asia/Shanghai")) | 获取时区时间 |
| isBefore(Instant) | 判断 |
| isAfter(Instant) | 判断 |
| minusSeconds(秒) | 返回减去秒后的Instant |
| plusSeconds(秒) | 返回加上秒后的Instant |

#### 带时区的时间
> ZoneDateTime

#### 时间格式化/解析器
> DateTimeFormatter

#### 精确时间
> 年月日 localDate
> 时分秒 localTime
> 年月日时分秒 localDateTime

#### 时间间隔对象
> Peried 

```java
//第二个参数减去第一个，返回间隔对象
Peried p = Peried.between(before,after);
p.toTotalMonths() 返回间隔月数
```
> Duration 

```java
Duration d = Duration.between(before,after);
d.toDays() //返回间隔天数
d.toHours() //返回间隔小时数
d.toMinues() // 返回间隔分钟数
```
> ChronoUnit

```java
ChronoUnit.YEARS.between(before,after)//返回间隔年数
ChronoUnit.MONTHS.between(before,after)//返回间隔月数
ChronoUnit.DAY.between(before,after)//返回间隔天数
```

## 包装类
自动拆包和装包

## 算法
### 二分查询
> 有序数组,返回 - 插入点 -1

```java
int index = -Arrays.binarySearch(arr,number) - 1;
```

### 排序
> 冒泡

相邻的元素两两比较，小的放前面，大的放后面

> 选择排序

从0索引开始，拿着每一个索引上的元素跟后面的元素依次比较小的放前面，大的放后面，以此类推

> 插入排序

将数组分为有序和无序两组，遍历无序数据，将元素插入有序序列中即可。

> 快速排序

将排序范围中的第一个数字作为基准数，再定义两个变量start，end；
start从前往后找比基准数大的，end从后往前找比基准数小的；
找到之后交换start和end指向的元素，并循环这一过程，直到start和end处于同一个位置，该位置是基准数在数组中应存入的位置，再让基准数归位；
归位后的效果:基准数左边的，比基准数小，基准数右边的，比基准数大；

## Array
方法名 | 说明
--- | ---
tostring(数组)public static String | 把数组拼接成一个字符串
public static int binarySearch(数组，查找的元素) | 二分查找法查找元素
public static int[] copyOf(原数组,新数组长度) | 拷贝数组
public static int[] | 拷贝数组(指定范围) copyOfRange(原数组,起始索引,结束索引)
public static void fill(数组, 元素) | 填充数组
public static void sort(数组) | 按照默认方式进行数组排序
public static void sort(数组，排序规则) | 按照指定的规则排序

## lambda表达式

跟箭头函数差不多
```java
()->{
    
}
```

## 集合
> Colloction

* 泛型不能使用基本数据类型
* Vector已弃用

```mermaid
flowchart TB
    Colloction--->List--->ArrayList
    Colloction--->Set--->HashSet--->LinkedHashSet
    List--->LinkedList
    List--->Vector
    Set--->TreeSet
```

方法名 | 说明
---|---
public boolean add(E e) | 把给定的对象添加到当前集合中
public void clear() | 清空集合中所有的元素
public boolean remove(E e) | 把给定的对象在当前集合中删除
public boolean contains(object obj) | 判断当前集合中是否包含给定的对象
public boolean isEmpty() | 判断当前集合是否为空
public int size() | 返回集合中元素的个数/集合的长度

### 迭代器

```java
Iterator<string> it = list.iterator;
while(it.hasNext()){
    String str = it.next();
    if(...TODO){
       it.add(1) 
    }
}
```

* 超出位数报错 NosuchElementException
* 遍历完毕，指针不会复位
* 循环中next只能调用一次
* 遍历时，不能用集合的方式进行增删，但可以用迭代器的方法


### 增强for
> 适用于单列集合和数组,循环内无法修改集合内元素

```java
Collection<string> coll = new ArrayList<>[];
for(String s : coll){
    System.out.println(s)
}
```

### forEach+lambda表达式

```java
coll.forEach(s->System.out.println(s))
```

### List

> add(int index,E element)

* 在指定位置添加，原有元素向后移动一位

> remove(int index)

* 删除并返回删除的元素

> remove(Object o)

* 优先调用实参和形参一致的方法
* 删除数字时，手动装箱Interger

> set(int index,E element)

* 返回索引处的的元素

> listIterator

* previous()向前移动一位，hasPrevious()能否向前一位

遍历方法 | 适用情况
--- | ---
迭代器遍历 | 在遍历的过程中需要删除元素
列表迭代器 | 在遍历的过程中需要添加元素
增强遍历 | 仅仅想遍历
lambda表达式 | 仅仅想遍历
普通for | 操作索引

## 数据结构
### 栈 U
> 后进先出,先进后出

### 队列 ||
> 先进先出，后进后出

### 数组 □
> 内存中连续存储，导致查询快，删除慢，添加极慢

### 链表 回
> 不连续，查询慢，增删快，每个节点记录：地址，数据，下一个节点地址

> 双向链表，多：前一个节点地址

### 二叉树
> 遍历方式

* 前序遍历：中-左-右
* 中序遍历：左-中-右（结果为从小到大）
* 后续遍历：左-右-中
* 层序遍历：从上到下层级

> 二叉查找树

按左小右大顺序排列
> 平衡二叉树

左右子节点高度差不超过1

情况 | 说明 | 旋转方式
--- | --- | ---
左左 | 左子节点上添加左子节点 | 不平衡支点右旋
左右 | 左子节点上添加右子节点 | 不平衡支点下级节点局部左旋，变成左左情况，再右旋
右右 | 右子节点上添加右子节点 | 不平衡支点左转
右左 | 右子节点上添加左子节点 | 不平衡支点下级节点局部右旋，变成右右情况，再左旋

> 红黑树

规则
* 每个节点非黑即红
* 根必为黑，待添加节点默认红色
* 没有子节点或者父节点的节点是为叶子节点（Nil），叶子节点必为黑色
* 两个红色不能相连
* 每个节点从自身出发到后代叶子节点的普通路径上包含的黑色节点相同

添加节点

```mermaid
flowchart LR
    start((添加节点)) --->judge1{是否为根}--是-->end1>直接变为黑色]
    judge1--否-->judge2{父节点颜色}--黑色-->end2>无操作]
    judge2--红色-->judge3{叔节点颜色}--红色-->executor1[/父节点和叔节点变黑/]--->executor2[/祖父节点变红/]--->executor3[/祖父节点变红/]--->judge4{祖父是否为根}--是-->end3>祖父节点变黑]
    judge4--否-->executor4[/祖父节点设为当前节点/]--->start
    judge3--黑色-->judge5{左右位置}--左-->executor5[/父节点变黑/]--->executor6[/祖父节点变红/]--->end4>以祖父节点为支点进行右旋]
    judge5--右-->executor7[/把父节点设为当前节点并左旋/]-->start
```
## Set
### hashSet

对象默认hash值为地址值，重写后根据属性值计算，极小概率造成哈希碰撞（不同对象且不同属性计算出的hash值一样："abc"和"acD"）

组成：JDK8以前是数组和链表，8及以上是数据、链表和红黑树

* 链表长度超过8，数组长度大于等于64，才会转为红黑树。
* 自定义对象要重写equals和hashcode方法

### linkedList
> 双向链表（有序）

特有：(add|get|remove)(First|Last)

### TreeSet
> 红黑树

比较规则：

* 默认排序：javabean类实现Comparable接口指定比较规则
```java
public class 类名<E> implements Compareable<E>{}
```
* 比较器(优先级高)：创建TreeSet对象时传递比较器Comparator
```java
TreeSet<Student> set = new TreeSet<>(new Comparator<Student>() {
    @Override
    public int compare(Student o1, Student o2) {return 0;}
});
```
## 泛型
> 泛型类

```java
修饰符 class 类名<类型>{}
```

> 泛型方法

```java
修饰符<类型>返回值类型 方法名(类型 变量名){}
```

> 泛型接口

```java
修饰符 interface 接口名<类型>{}
```

> 通配符(?)

* ? extends E 表示接收E或者E的子类
* ? super E 表示接收E或者E的父类

## 双列集合
### Map
> 获取key的单列集合

```java
Set<String> keys = map.keySet()
```

>获取键值对的单列集合

```java
Set<Map.Entry<String,String>> entries = map.entrySet()
```

```mermaid
flowchart TB
    Map--->HashMap--->LinkedHashMap
    Map--->HashTable--->Properties
    Map--->TreeMap
```

### HashMap

* 数组、键值对和红黑树组成
* hash值由键计算出来
* 链表长度超过8，数组长度大于等于64，才会转为红黑树
* 键为自定义对象需要重写 hasCode和equals

### LinkdHashMap

* 有序，比HashMap多了前后地址

### TreeMap

* 红黑树

### 集合工具类
> Collections

方法 | 说明
--- | ---
public static <T> boolean addAll(Collection<T> c,T...elements) | 批量添加元素
public static void shuffle(List<?> list) | 打乱集合元素顺序
public static <T> sort(List<T> list)| 默认排序
public static <T>  sort(List<T> list，Comparator<T> c) | 指定规则排序
public static <T> int binarySearch(List<T> list,T key) | 二分法查找
public static <T> void copy(List<T> dest,List<T> src) | 拷贝集合中的元素
public static <T> int fill(List<T> list, T obj) | 使用指定元素填充集合
public static <T> void max/min(Collection<T> c) | 根据自然排序获取最大/最小值
public static <T> void swap(List<?> list,int i,int j) | 交换集合中指定的两个位置的元素


#### 可变参数（数组）

* 一个方法的形参只能有一个可变参数
* 形参中有其他参数，可变参数要放在最后

```java
public static int getSum(int...args){
    int sum = 0
    for(i:args){
        sum += i;
    }
    return sum
}
```

#### 不可变参数
> List

```java
List<String> l = List.of("A","B","C");
```

> Set

```java
Set<String> s = Set.of("A","B","C");
```

> Map

* 不超过10个键值对
```java
Map<String,String> m = Map.of("key1","value1","key2","value2");
```

* 超过10个键值对
```java
Map<String,String> m = Map.ofEntries(hm.entrySet().toArray(new Map.Entry[0]));
```

* 简写
```java
Map<String,String> m = Map.copyOf(hm);
```

### stream流

获取方式 | 方法名 | 说明
---------|--------|------
单列集合 | default Stream<E> stream() | Collection 中的默认方法
双列集合 | 无 | 无法直接使用stream流
数组 | public static <T> Stream<T>stream(T[]array) | Arrays 工具类中的静态方法
一堆零散数据 | public static<T>Stream<T>of(T...values) | Stream接口中的静态方法

#### 中间方法

名称 | 说明
-----|-----
Stream<T>filter(Predicate<? super T>predicate) | 过滤
Stream<T>limit(long maxSize) | 获取前几个元素
Stream<T>skip(long n) | 跳过前几个元素
Stream<T>distinct() | 元素去重，依赖（hasCode和equals）
static<T>Stream<T>concat(Stream a,Stream b) | 合并a和b两个流为一个流
Stream<R>map(Function<T,R>mapper) | 转换流中的数据类型

#### 终结方法
名称 | 说明
-----|-----
void forEach(Consumer action) | 遍历
long count() | 统计
toArray() | 收集流中的数据，放到数组中
collect(Collector collector) | 收集流中的数据，放在集合中

* Collectors.toMap键不能重复

### 方法引用

* 引用处于需要是函数式接口
* 被引用的发布方法需要已经存在
* 被引用方法的形参和返回值需要跟抽象方法的形参和返回值保持一致
* 被引用方法的功能需要满足当前的要求

类 | 格式 | 注意
---|------|-----
其他类 | 其他类::方法名 |
本类 | this::方法名 | 静态方法不能使用，改成使用对象实例引用
父类 | super::方法名 | 静态方法不能使用，改成使用对象实例引用

#### 引用静态方法
类名::方法 

#### 引用成员方法
对象::成员方法

引用处不能是静态方法，否则使用对象实例引用

#### 引用构造方法
类名::new

#### 引用类名引用成员方法
类名::成员方法名

#### 引用数组的构造方法
类型[]::new

## File
### 构造方法
```java
public File(String pathname)
public File(String parent,String child)
public File(File parent,String child)
```
### 成员方法

方法名称 | 说明
---|---
public boolean isDirectorty() | 是否是文件夹
public boolean isFile() | 是否是文件
public boolean exists() | 是否存在
public long length() | 文件大小（byte）
public string getAbsolutePath() | 文件绝对路径
public string getPath() | 获取定义时使用的路径
public string getName() | 获取名字
public long lastModified() | 最后修改时间
public boolean createNewFile() | 创建空文件
public boolean mkdir() | 创建单级文件夹
public boolean mkdirs() | 创建多级文件夹
public boolean delete() | 删除文件/文件夹
public File[] listFiles() | 获取当前路径下所有内容

## IO流
```mermaid
flowchart LR
    IO流 --> 字节流 --> InputStream --> FileInputStream --> BufferedInputStream
    字节流 --> OutputStream --> FileOutputStream --> BufferedOutputStream
    IO流 --> 字符流 --> Reader --> FileReader --> BufferedReader
    字符流 --> Writer --> FileWriter --> BufferedWriter
```

### 输出流（FileOutputStream）
> 续写、换行、释放资源、字符串转字节数组

```java
FileOutputStream fos = new FileOutputStream(String pathname or File file,boolean append) //是否续写，否则删除并重新创建
String str = '示例'
byte[] bytes = str.getBytes() //转为ASCII码数组
fos.write(byte[] bytes,off,len) //偏移量，输入个数 
String wrap = "\r\n"
byte[] w = wrap.getBytes()
fos.write(wrap)

fos.close() //关闭流，释放资源
```

### 输入流（FileInputStream）
> 循环读取、释放资源

* read()空参返回字符对应的数字, read(byte[])传数组返回读取的字节数

```java
FileInputStream fis = new FileInputStream(String pathname or File file)

int b;
while((b = fis.read()) != -1){ //找不到字符返回-1
    System.out.println((char) b)
}

fis.close()

```
### 字节流
> 拷贝文件，边读边写,先开后关

```java
FileInputStream fis = new FileInputStream(String pathname or File file)
FileOutputStream fos = new FileOutputStream(String pathname or File file)
byte b = new byte(5 * 1024 * 1024);
int len;
while((len = fis.read(b) != -1){
    fos.write(bytes,0,len)
}

fos.close()
fis.close()
```

### 异步捕获(JDK9)
> 自动关闭，AutoClosable

```java
FileInputStream fis = new FileInputStream(String pathname or File file)
FileOutputStream fos = new FileOutputStream(String pathname or File file)
try(fis;fos){
    byte b = new byte(5 * 1024 * 1024);
    int len;
    while((len = fis.read(b) != -1){
        fos.write(bytes,0,len)
    }
}catch(IOException e){
    e.printStackTrace()
}
```

### 字符集

* 计算集中数据以二进制形式存储；
* 计算机中最小存储单位是一个字节（8位）；
* ASCII中一个英文占一个字节；
* windows的中文默认是GBK，中文占两字节；
* GBK中文字的二进制识别：英文第一位为0，中文高位第一位为1；
* Unicode字符集下UTF-8编码规则采用1-4个字节保存，英文占2个字符，中文占3个字节；


### 编码和解码
* getBytes(charsetName),默认UTF-8,参数为编码格式名称

```java
str.getBytes()//编码
new String(str,charsetName)//解码
```

### 字符流
* 用于读取和写入文本文件

> 读取（FileReader）,JDK11以后指定字符编码Charset.forName("GBK")

> 写入（WriteReader）,JDK11以后指定字符编码Charset.forName("UTF-8")

* flush将缓冲区的数据刷新到本地文件 

```mermaid
flowchart LR
    subgraph 内存
       readBuffer(输入缓冲区) -->|编码转换| writeBuffer(输出缓冲区)
    end
    fileA[a.txt]-->readBuffer
    writeBuffer-->fileB[B.txt]
```

### 加解密
> 异或(^),两边相同为false，不同为true 

```
 1100100
^0001010
--------
 1101110
```

```java
FileInputStream fis = new FileInputStream(String pathname or File file)
FileOutputStream fos = new FileOutputStream(String pathname or File file)
int b;
while((b = fis.read() != -1){
    fos.write(b ^ 2)
}
fos.close()
fis.close()
```
### 缓冲流
> 封装8192缓冲区的IO流
#### 字节缓冲流

```java
BufferedInputStream bis = new BufferedInputStream(new FileInputStream(String pathname or File file))
BufferedOutputStream bos = new BufferedOutputStream(new FileOutputStream(String pathname or File file))
int len;
byte[] bytes = new byte[1024];
while((len = bis.read(bytes)) != -1){
    bos.write(bytes,0,len);
}
bos.close();
bis.close();
```
#### 字符缓冲流
> 输入,readLine读行，找不到返回null

```
BufferReader br = new BufferReader(new FileReader(String pathname or File file))
String line;
while (((line = br.readLine()) != null)){
    System.out.println(line)
}
br.close()
```
> 输出，newLine换行（兼容各个系统）

```
BufferWriter bw = new BufferWriter(new FileWriter(String pathname or File file))
bw.write(String s)
bw.newLine()
br.close()
```

#### 字符转换流
> 输入转换流InputStreamReader
> 输出转换流OutputStreamReader

```java
InputStreamReader isr = new InputStreamReader(new FileInputStream(String pathname or File file),charsetName)
OutputStreamReader isr = new OutputStreamReader(new FileOutputStream(String pathname or File file),charsetName)
```

#### 序列化和反序列化流
> ObjectOutputStream,writeObeject(Object) 对象需要实现Serializable 标记型接口

```java
//类需要实现Serializable接口
public class Student implements Serializable{
    private static final long serialVersionUID = xxxxxxxxxxxxxL;
    private String name;
    private int age;
    private transient String address;
}

Student stu = new student("张三",20)
ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(String pathname or File file));
ArrayList<Student> list = new ArrayList<>();
list.add(stu)
oos.writeObject(list);
oos.close();
```

> ObejectInputStream,readObject读取并返回对象信息

```java
ObejectInput ois = new ObjectInputStream(new FileInputStream(String pathname or File file));
ArrayList<Student> list = (ArrayList<Student> list) ois.readObject();
ois.close();
```

> 锁定版本

自动生成，查看intellij配置
* transient 表示瞬态关键字，关键字标记的成员变量不会参与序列化。
* serialVersionUID是根据当前成员变量信息计算而来。
```java
public class Student implements Serializable{
    private static final long serialVersionUID = xxxxxxxxxxxxxL;
    private String name;
    private int age;
    private transient String address;
}
```
#### 打印流

> 字节打印流

```java
PrintStream ps = new PrintStream(new FileOutputStream(String pathname or File file),autoFlush,Charset)
ps.print() //自动刷新，不换行
ps.println() //自动刷新+自动换行
ps.printf(string,...args) //输出模板字符串中将占位符替换成指定内容
ps.close()
```

> 字符打印流

```java
PrintWriter pw = new PrintWriter(new FileWriter(String pathname or File file),autoFlush);

pw.println(string);
pw.println(string);
ps.printf(string,...args)

pw.close()
```

#### 压缩和解压流
* ZipEntry 压缩包中的文件或者文件夹,
* ZipEntry每处理完成一个需要closeEntry
* 压缩式时会自动根据路径在压缩包中创建文件夹/文件

> 解压

```java
File src = new File(String pathname or File file);
File target = new File(String pathname or File file);

ZipInputStream zip = new ZipInputStream(new FileInputStream(src));
ZipEntry entry;
while((entry = zip.getNextEntry()) != null){
    if(entry.isDirectory()){
        File file = new File(target,entry.toString());
        file.mkdirs();
    }else{
        int b;
        FileOutputStream fos = new FileOutputStream(new File(target,entry.toString()));
        while((b = zip.read()) != -1){
            fos.write(b);
        }
        fos.close();
        zip.closeEntry();
    }
}
zip.close();
```

> 压缩

```java
File src = new File(String pathname or File file);
File target = new File(src.getParent(),src.getName()+'.zip');

ZipOutputStream zos = new ZipOutputStream(new FileOutputStream(target));

//递归
toZip(src,zos,src.getName())

zos.close();




public static void toZip(File src,ZipOutoutStream zos,String name) throws IOException{
    File[] files = src.listFiles();
    for(File file : files){
        if(file.isFile()){
            ZipEntry entry = new ZipEntry(name+"\\"+file.getName()));
            zos.putNextEntry(entry);
            
            FileInputStream fis = new FileInputStream(src)
            int b;
            while((b = fis.read()) != -1){
                zos.write(b);
            }
            fis.close();
            zos.closeEntry();
        }else{
           toZip(file,zos,name+"\\"+file.getName()) 
        }
    }
}
```

#### 工具包
* commons-io
* hutool

#### 网络爬虫
* URL url = new URL(String net) 创建链接对象
* URLConnection conn = url.openConnection(); 访问网址
* InputStreamReader isr = new InputStreamReader(conn.getInputStream()) 字符输入流读取数据

#### 配置类
> properties

* map结合，键值对
* 没有泛型

```java
//保存配置
Properties prop = new Properties();
prop.put(key,value);
FileOutputStream fos = new FileOutputStream(String pathname or File file);
prop.store(fos,String comments);
fos.close();

//读取配置
Properties prop = new Properties();
FileInputStream fis = new FileInputStream(String pathname or File file);
prop.load(fis);
fis.close();
```

## 多线程
* 单应用为一个进程，包含多个线程；
* 线程是最小计算单位；
* 并发是指同时有多个指令在单个CPU上交替执行
* 并行是指同时有多个指令在单个CPU上同时执行

### 启动方式
> 继承THread类的方式进行实现（单继承，不返回值）

1. 自定义一个类继承Thread
2. 重写run方法
3. 创建实例，并启动start

```java
public class 子类 extends Thread{
    @override 
    public void run(){
        getName() //线程1
    }
}

子类 t1 = new 子类()
ti.setName("线程1")
t1.start()
```

> 实现Runnable接口的方式进行实现（可扩展，不返回值）

1. 自定义一个类实现Runnable接口
2. 重写run方法
3. 创建自己的类对象
4. 创建一个Thread类对象，并开启线程

```java
public class TaskThread implements Runnable{
    @override 
    public void run(){
      Thread t = Thread.currentThread(); //返回当前线程对象
      t.getName() // 线程1
    }
}

TaskThread tt = new TaskThread()
Thread t1 = new Thread(tt)
ti.setName("线程1")
t1.start()
```

> Callable接口和Future接口方式实现（可扩展，可返回值）

1. 创建类实现Callable接口
2. 重写call（return）
3. 创建类实例（执行任务）
4. 创建FutureTask对象（运行结果）
5. 创建Thread的对象（准备线程）
6. 执行线程
7. 获取返回结果


```java
public class MyCallable implements Callable<Integer>{
    @override 
    public void call() throws Exception{
      return 100;
    }
}


MyCallable mc = new MyCallable();
FutureTask<Integer> ft = new FutureTask<>(mc);
Thread t1 = new Thread(ft);
ti.start();
Integer res = ft.get() //100
```

### 成员方法
方法名称 | 说明
--- | ---
String getName() | 返回线程名称
viod setName(String name) | 设置线程名称
static Thread currentThread() | 获取当前线程对象
static void sleep(long time) | 指定线程休眠时间（毫秒）
setPriority(init newPriority) | 设置线程优先级
final int getPriority() | 获取线程优先级
final void setDaemon(boolean on) | 设置为守护线程
public static void yield() | 出让线程/礼让线程
public static void join() | 插入线程/插队线程

### 同步方法
> synchronized 解决线程不安全

* 静态方法传 类名.class
* 非静态传 this

### lock锁
> ReentrantLock锁实例

```java
static Object lock = new ReentrantLock();

public void run(){
    locl.lock();
    while(true){
        try{
            if(){
                break;
            }
        }catch(InterruptedException e){
            e.printStackTrace();
        }finally{
            lock.unlock();
        }
    }
}
```

#### 死锁
锁嵌套情况下，线程进入执行的情况不同，导致关闭了嵌套的两个锁，相互等待对方解锁。

#### 生产者和消费者
* wait 等待
* notify 通知

```java
public class Desk {
    public static int foodFlag = 0;
    public static int count = 10;
    public final static Object lock = new ReentrantLock();
}

public class Foodie extends Thread{
    @Override
    public void run() {
        while (true) {
            synchronized (Desk.lock){
                if(Desk.count == 0){
                    break;
                }else if(Desk.foodFlag == 0){
                    try {
                        Desk.lock.wait();
                    } catch (InterruptedException e) {
                        throw new RuntimeException(e);
                    }
                }else{
                    Desk.count--;
                    Desk.foodFlag = 0;
                    Desk.lock.notify();
                }
            }
        }
    }
}
```
#### 阻塞队列
> ArrayBlockingQueue<T>(size) 有长度
> LinkedBlockingQueue<T>() int最大值

```java
public static void main(String[] args){
    ArrayBlockingQueue<String> queue = new ArrayBlockingQueue<>(1);
    try {
        queue.put();//生产进入队列
        String food = queue.take();//消费取出队列
    } catch (InterruptedException e) {
        throw new RuntimeException(e);
    }
}
```

### 线程状态

* 新建状态（new）:创建线程
* 就续状态（RUNNABLE）:start()
* 阻塞状态（BLOCKED）:无法获得锁定对象
* 等待状态（WAITING）:wait方法
* 计时等待（TIMED_WAITING）:sleep()
* 结束状态（TERMINATED）:全部代码运行完毕

### 线程池
> 获取最大可用线程数

```java
int count = Runtime.getRuntime().availableProcessors() 
```
> 初始化

```java
ThreadPoolExecutor threadPool = new ThreadPoolExecutor(
	5,  //corePoolSize 核心线程数
	10, //maximumPoolSize 最大线程数
	0L, //keepAliveTime 非核心线程的空闲存活时间
	TimeUnit.SEONDS, //unit 时间单位
	new ArrayBlockingQueue<Runnable>(10), //workQueue 工作队列
	EXecutors.defaultThreadFactory(), //threadFactory 线程工厂
	new ThreadPoolExecutor.AbortPolicy() // handler 拒绝策略
)
```
> 使用示例
```java
// void
threadPool.execute(() -> {
	// todo
});
// return T
Future<T> submit(Callable<T> task);

Callable<Integer> task = () -> {
    Thread.sleep(1000);
    return 1 + 2;
};
Future<Integer> future = executor.submit(task);

// 等待任务完成或者超时
Integer result = future.get(3, TimeUnit.SECONDS); 
```
> 运行机制

```mermaid
graph TD
    A["新任务提交<br>submit() / execute()"] --> B{"核心线程数 &lt; corePoolSize？"}
    B -->|"是"| C["创建核心线程<br>执行任务"]
    B -->|"否"| D{"核心线程是否<br>有处于空闲的？"}
    D -->|"是"| E["分配任务给<br>空闲核心线程"]
    D -->|"否"| F{"阻塞队列<br>是否已满？"}
    F -->|"否"| G["任务进入阻塞队列<br>等待空闲线程取出"]
    F -->|"是"| H{"当前线程数<br>&lt; maximumPoolSize？"}
    H -->|"是"| I["创建临时线程<br>（非核心线程）执行任务"]
    H -->|"否"| J["执行拒绝策略<br>RejectedExecutionHandler"]

    C --> K["任务执行完毕"]
    E --> K
    I --> K
    G -.-> L["空闲线程从队列取出任务"] --> K

    style A fill:#e1f5fe,stroke:#0288d1
    style J fill:#ffebee,stroke:#c62828
    style G fill:#fff3e0,stroke:#e65100
```
> 拒绝策略

* AbortPolicy（default）抛异常
* CallerRunsPolicy（recommend）调用者线程执行
* DiscardPolicy 直接丢弃
* DiscardOldestPolicy 丢弃最老任务

> 执行结束
* 线程池回收超过keepAliveTime的空闲线程
* 直到剩余线程数为 corePoolSize
* 任务出错，回收线程并重新创建一个
可知：核心线程不是固定的

> 关闭
```java
executor.shutdown();        // 停止接收新任务，等旧任务执行完
// 或
executor.shutdownNow();    // 立刻中断所有任务
```
## 网络
### IP对象
> InetAddress 自动创建ipv4或者ipv6的子类

```java
InetAddress address = InetAddress.getByName("主机名" | "IP");
String name = address.getHostName();
String ip = address.getHostAddress()
```
### 协议
#### UDP（通话，视频）
* 面向无连接
* 最多64k
* 速度快，数据不安全，易丢失

##### 单播
> 发送

```java
//空参会随机一个可用端口号
//有参则指定端口号
DatagramSocket ds = new DatagramSocket();
String s = "测试数据~";
byte[] b = str.getBytes();
InetAddress ad = InetAddress.getByNamw("IP");
DatagramSocketPacket dp = new DatagramSocketPacket(b,b.length,ad,端口号)
ds.send(dp);
ds.close();
```

> 接收(receive会阻塞)

```java
DatagramSocket ds = new DatagramSocket("接收端口");
byte[] b = new byte(1024);
DatagramSocketPacket dp = new DatagramSocketPacket(b,b.length);
ds.receive(dp);
byte[] data = dp.getData();
ds.close();
```
##### 组播
可用组播地址：224.0.0.0 ~ 224.0.0.255
> 发送

```java
//空参会随机一个可用端口号
//有参则指定端口号
MulticastSocket ms = new MulticastSocket();
String s = "测试数据~";
byte[] b = str.getBytes();
InetAddress ad = InetAddress.getByNamw("组播地址");
DatagramSocketPacket dp = new DatagramSocketPacket(b,b.length,ad,端口号)
ms.send(dp);
ms.close();
```

> 接收

```java
MulticastSocket ms = new MulticastSocket("接收端口");

InetAddress ad = InetAddress.getByNamw("组播地址");
ms.joinGroup(ad)

byte[] b = new byte(1024);
DatagramSocketPacket dp = new DatagramSocketPacket(b,b.length);
ms.receive(dp);
byte[] data = dp.getData();
ms.close();
```

##### 广播
同单播，但接收ip设为255.255.255.255

#### TCP（上传下载，数据发送）
* 面向连接
* 无大小限制
* 速度慢，安全

> 客户端

```java
Socket st = new Socket("服务端IP","端口");
OutputStream os = st.getOutputStream();
String s = "测试数据";
os.write(s.getBytes());
st.shutdownOutput();
os.close();//可省略
st.close();
```

> 服务端

```java
ServerSocket ss = new ServerSocket("端口号")；
Socket st = ss.accept();
BufferedRead br = new BufferedRead(new InputStreamReader(st.getInputStream()))
int b;
while ((b = br.read()) != -1){
    System.out.println((char) b);
}
OutputStream os = st.getOutputStream();
os.write("返回客户端".getBytes());
st.close();//可省略
ss.close();
``` 
### 反射
* 获取类中的所有信息
* 结合配置文件动态创建对象

#### 获取class对象

方式 | 代码 | 用途
-- | -- | -- 
全类名 | Class c = Class.forName("包名+类名") | 常用
类中获取 | Class c = 类.class | 参数
对象中获取 | Class c = new Student().getClass() | 有实例才用

#### 获取构造方法

方法 | 代码 | 用途
-- | -- | --
getConstructor(s) | Constuctorp con = c.getConstructor() | 获取公共构造方法
getDeclaredConstructor(s) | Constuctorp con = c.getConstructor(String.class) | 获取所有的构造方法或者指定的构造方法
getModifiers | int modifiers = con.getModifiers() | 返回2<sup>n</sup>代码修饰符 
getParameters | Parameter[] p = con.getParameters() | 返回构造方法参数
newInstance | Student s = (Student) con.newInstance(...args) | 创建对象
setAccessable | con.setAccessable(true) | 临时取消权限修饰


#### 获取成员变量
方法 | 代码 | 用途
-- | -- | --
getField(s) | Field f = c.getField(名称) | 获取公共成员变量
getDeclaredField(s) | Field f = c.getDeclaredField(名成) | 获取所有成员变量
getModifiers | int modifiers = f.getModifiers() | 返回2<sup>n</sup>代码修饰符 
getName | String name = f.getName() | 获取变量名称
getType | String type = f.getType() | 获取变量类型
get | String value = (String) f.get(对象) | 获取对象的值
setAccessable | f.setAccessable(true) | 临时取消权限修饰
set | f.set(对象,值) | 修改值

#### 获取成员方法
方法 | 代码 | 用途
-- | -- | --
getMothed(s) | Method m = c.getMothed(方法名字，...形参类型) | 获取所有公共方法（包含父类）
getDeclareedMothed(s) | Method m = c.getDeclareedMotheds(方法名字，...形参类型) | 获取自己的所有方法
getModifiers | int modifiers = m.getModifiers() | 返回2<sup>n</sup>代码修饰符 
getName | String name = m.getName() | 获取方法名称
getParameters | Parameter[] p = m.getParameters() | 返回方法参数
getExceptionTypes | Class[] exceptionTypes = m.getExceptionTypes() | 获取抛出的错误类型
setAccessable | m.setAccessable(true) | 临时取消权限修饰
invoke | m.invoke(对象,...args) | 运行方法

#### 动态代理

* 定义抽象类指定代理的方法
* 创建实现类
* 创建代理类，Proxy.newProxyInstance方法抛出抽象类对象
* 执行创建代理对象并执行方法

```java
public class ProxyUtil {
    public static Broker createProxy(Star star) {
        Broker p = (Broker) Proxy.newProxyInstance(
                ProxyUtil.class.getClassLoader(), //指定代理器
                new Class[] {Broker.class},//指定代理的抽象类
                new InvocationHandler(){//重写invoke方法
                    @Override
                    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
                        if("sing".equals(method.getName())){
                            System.out.println("经纪人：收通告费，准备安排乐队");
                        }else if("dance".equals(method.getName())){
                            System.out.println("经纪人：收通告费，准备安排伴舞");
                        }
                        return method.invoke(star, args);
                    }
                }
        );
        return p;
    }
}
```
