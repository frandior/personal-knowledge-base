# Hutool 工具类参考文档

> 本文档整理自 Hutool 官方文档，涵盖 **BeanUtil**、**StrUtil**、**RandomUtil** 三个核心工具类。

---

## 目录

- [1. BeanUtil —— JavaBean 工具](#1-beanutil--javabean-工具)
  - [1.1 概述](#11-概述)
  - [1.2 Bean 判定方法](#12-bean-判定方法)
  - [1.3 Bean 属性描述](#13-bean-属性描述)
  - [1.4 Bean 属性读写](#14-bean-属性读写)
  - [1.5 Map 填充 Bean](#15-map-填充-bean)
  - [1.6 对象/Map 转 Bean](#16-对象map-转-bean)
  - [1.7 Bean 转 Map](#17-bean-转-map)
  - [1.8 Bean 属性复制](#18-bean-属性复制)
  - [1.9 Bean 集合复制](#19-bean-集合复制)
  - [1.10 Bean 编辑与判断](#110-bean-编辑与判断)
  - [1.11 CopyOptions 配置项](#111-copyoptions-配置项)
- [2. StrUtil —— 字符串工具](#2-strutil--字符串工具)
  - [2.1 概述](#21-概述)
  - [2.2 判空方法](#22-判空方法)
  - [2.3 hasBlank / hasEmpty](#23-hasblank--hasempty)
  - [2.4 removePrefix / removeSuffix](#24-removeprefix--removesuffix)
  - [2.5 sub 截取](#25-sub-截取)
  - [2.6 str / bytes 编码转换](#26-str--bytes-编码转换)
  - [2.7 format 格式化](#27-format-格式化)
  - [2.8 其他常用方法](#28-其他常用方法)
  - [2.9 常量定义](#29-常量定义)
- [3. RandomUtil —— 随机工具](#3-randomutil--随机工具)
  - [3.1 概述](#31-概述)
  - [3.2 随机数生成器](#32-随机数生成器)
  - [3.3 随机整数](#33-随机整数)
  - [3.4 随机长整数](#34-随机长整数)
  - [3.5 随机浮点数](#35-随机浮点数)
  - [3.6 随机字符与字符串](#36-随机字符与字符串)
  - [3.7 随机 Bytes](#37-随机-bytes)
  - [3.8 随机集合元素](#38-随机集合元素)
  - [3.9 权重随机](#39-权重随机)
  - [3.10 UUID](#310-uuid)
- [4. Maven 依赖](#4-maven-依赖)

---

## 1. BeanUtil —— JavaBean 工具

### 1.1 概述

BeanUtil 是 Hutool 中对 JavaBean 内省（Introspection）操作的封装工具类。JavaBean 是指包含 `setXXX` 和 `getXXX` 方法的类，BeanUtil 采用简化判定规则：**是否存在只有一个参数的 `setXXX` 方法或 `public` 类型字段**。

> **内省（Introspection）**：将属性访问权限设为 `private`，仅通过 `public` 的 `set/get` 方法对属性进行赋值和读取，外部使用者无需知道内部实现细节。

### 1.2 Bean 判定方法

| 方法 | 说明 |
|---|---|
| `isBean(Class<?> clazz)` | 判断是否为 Bean 对象（存在单参数 setXXX 方法或 public 字段） |
| `isReadableBean(Class<?> clazz)` | 判断是否为可读的 Bean（存在无参 getXXX/isXXX 方法或 public 字段） |
| `hasSetter(Class<?> clazz)` | 判断是否有 Setter 方法 |
| `hasGetter(Class<?> clazz)` | 判断是否有 Getter 方法 |
| `hasPublicField(Class<?> clazz)` | 判断是否有 public 类型字段（不含 static） |

### 1.3 Bean 属性描述

| 方法 | 说明 |
|---|---|
| `getBeanDesc(Class<?> clazz)` | 获取 BeanDesc 描述信息 |
| `getPropertyDescriptors(Class<?> clazz)` | 获得 Bean 字段描述数组 `PropertyDescriptor[]` |
| `getPropertyDescriptorMap(Class<?> clazz, boolean ignoreCase)` | 获得字段名和字段描述 Map，结果缓存在 `BeanInfoCache` 中 |
| `getPropertyDescriptor(Class<?> clazz, String fieldName)` | 获得指定属性描述（大小写敏感） |
| `getPropertyDescriptor(Class<?> clazz, String fieldName, boolean ignoreCase)` | 获得指定属性描述（可选忽略大小写） |
| `descForEach(Class<?> clazz, Consumer<PropertyDescriptor> action)` | 遍历 Bean 的属性 |
| `getFieldName(String getterOrSetterName)` | 从 Getter/Setter 方法名中提取字段名 |

### 1.4 Bean 属性读写

| 方法 | 说明 |
|---|---|
| `getFieldValue(Object bean, String fieldNameOrIndex)` | 通过反射直接获取字段值（不调用 getXXX），支持 Map/List/Array |
| `setFieldValue(Object bean, String fieldNameOrIndex, Object value)` | 通过反射直接设置字段值（不调用 setXXX），支持 Map/List/Array |
| `getProperty(Object bean, String expression)` | 解析 Bean 属性值，支持表达式如 `person.friend[5].name` |
| `setProperty(Object bean, String expression, Object value)` | 设置 Bean 属性值，支持表达式 |
| `findEditor(Class<?> type)` | 查找类型转换器 `PropertyEditor` |

### 1.5 Map 填充 Bean

| 方法 | 说明 |
|---|---|
| `fillBeanWithMap(Map, T bean, boolean isIgnoreError)` | 使用 Map 填充 Bean 对象 |
| `fillBeanWithMap(Map, T bean, CopyOptions copyOptions)` | 使用 Map 填充 Bean 对象，支持 CopyOptions 配置 |
| `fillBeanWithMapIgnoreCase(Map, T bean, boolean isIgnoreError)` | 使用 Map 填充 Bean 对象，忽略大小写 |

### 1.6 对象/Map 转 Bean

| 方法 | 说明 |
|---|---|
| `toBean(Object source, Class<T> clazz)` | 对象或 Map 转 Bean |
| `toBean(Object source, Class<T> clazz, CopyOptions options)` | 对象或 Map 转 Bean，支持 CopyOptions |
| `toBean(Object source, Supplier<T> targetSupplier, CopyOptions options)` | 对象或 Map 转 Bean，自定义创建器 |
| `toBean(Class<T> beanClass, ValueProvider<String> valueProvider, CopyOptions copyOptions)` | 通过 ValueProvider 注入参数转 Bean |
| `toBeanIgnoreCase(Object source, Class<T> clazz, boolean ignoreError)` | 忽略大小写转 Bean |
| `toBeanIgnoreError(Object source, Class<T> clazz)` | 忽略字段转换异常转 Bean |

> **注意**：`mapToBean` 和 `mapToBeanIgnoreCase` 系列方法已过时（@Deprecated），推荐使用 `toBean` 系列替代。

### 1.7 Bean 转 Map

| 方法 | 说明 |
|---|---|
| `beanToMap(Object bean, String... properties)` | 将 Bean 的指定属性转为 Map |
| `beanToMap(Object bean, boolean isToUnderlineCase, boolean ignoreNullValue)` | 对象转 Map，可选驼峰转下划线、忽略空值 |
| `beanToMap(Object bean, Map targetMap, boolean isToUnderlineCase, boolean ignoreNullValue)` | 指定目标 Map 的对象转 Map |
| `beanToMap(Object bean, Map targetMap, boolean ignoreNullValue, Editor<String> keyEditor)` | 通过 Editor 自定义 key（可筛选/变换字段） |
| `beanToMap(Object bean, Map targetMap, CopyOptions copyOptions)` | 通过 CopyOptions 自定义转换选项 |

### 1.8 Bean 属性复制

| 方法                                                                           | 说明                           |     |
| ---------------------------------------------------------------------------- | ---------------------------- | --- |
| `copyProperties(Object source, Object target)`                               | 复制 Bean 属性（默认选项）             |     |
| `copyProperties(Object source, Object target, boolean ignoreCase)`           | 复制 Bean 属性，可选忽略大小写           |     |
| `copyProperties(Object source, Object target, String... ignoreProperties)`   | 复制 Bean 属性，指定忽略的字段           |     |
| `copyProperties(Object source, Object target, CopyOptions copyOptions)`      | 复制 Bean 属性，支持 CopyOptions 配置 |     |
| `copyProperties(Object source, Class<T> tClass, String... ignoreProperties)` | 创建目标 Class 对象并复制属性，忽略指定字段    |     |

### 1.9 Bean 集合复制

| 方法 | 说明 |
|---|---|
| `copyToList(Collection collection, Class<T> targetType)` | 遍历集合中每个 Bean，复制属性到新 List 中 |
| `copyToList(Collection collection, Class<T> targetType, CopyOptions copyOptions)` | 同上，支持 CopyOptions 配置 |

> 需要 Hutool **5.6.6+** 版本。

### 1.10 Bean 编辑与判断

| 方法 | 说明 |
|---|---|
| `edit(T bean, Editor editor)` | 编辑 Bean 的字段（static 字段不处理），可判空、null 转 "" 等 |
| `trimStrFields(T bean, String... ignoreFields)` | 对 Bean 中的 String 属性做 trim 操作 |
| `isEmpty(Object bean, String... ignoreFieldNames)` | 判断 Bean 是否为空（本身为 null 或所有属性为 null） |
| `isNotEmpty(Object bean, String... ignoreFieldNames)` | 判断 Bean 是否非空 |
| `hasNullField(Object bean, String... ignoreFieldNames)` | 判断 Bean 是否包含值为 null 的属性 |
| `isMatchName(Object bean, String beanClassName, boolean isSimple)` | 判断 Bean 类名是否匹配指定类名 |
| `createDynaBean(Object bean)` | 创建动态 Bean |

### 1.11 CopyOptions 配置项

通过 `CopyOptions.create()` 创建默认配置项，再通过 `setXXX` 方法设置：

| 配置项 | 说明 |
|---|---|
| `editable` | 限制拷贝属性的类/接口，必须是目标对象的父类或实现的接口 |
| `ignoreNullValue` | 是否忽略空值：true = 源为 null 时不注入；false = 注入 null |
| `ignoreProperties` | 忽略的属性列表，不拷贝这些属性值 |
| `ignoreError` | 是否忽略字段注入错误 |


---

## 2. StrUtil —— 字符串工具

### 2.1 概述

StrUtil 类似于 Apache Commons Lang 中的 StringUtil，但命名更简洁。它提供了一系列静态方法用于字符串的判空、截取、格式化、编码转换等操作。

### 2.2 判空方法

| 方法 | 说明 |
|---|---|
| `isBlank(CharSequence str)` | 是否为 null / "" / 全空格（含全角空格、制表符、换行符等不可见字符） |
| `isNotBlank(CharSequence str)` | 是否非空白 |
| `isEmpty(CharSequence str)` | 是否为 null 或 ""（**不**忽略空格） |
| `isNotEmpty(CharSequence str)` | 是否非空 |
| `isBlankIfStr(Object obj)` | 如果对象是字符串，判断是否为空白 |
| `isEmptyIfStr(Object obj)` | 如果对象是字符串，判断是否为空串 |
| `hasBlank(CharSequence... strs)` | 给定多个字符串，一旦有空白则返回 true |
| `hasEmpty(CharSequence... strs)` | 给定多个字符串，一旦有空（null 或 ""）则返回 true |
| `isAllBlank(CharSequence... strs)` | 判断是否全部为空白 |

> **区别**：`hasEmpty` 只判断 null 或 `""`；`hasBlank` 还会把不可见字符（空格、制表符等）算作空。

### 2.3 hasBlank / hasEmpty

常用于 Web 表单数据校验，判断多个字段是否存在空值：

```java
// 多个字段判空
if (StrUtil.hasBlank(name, email, phone)) {
    // 存在空字段
}
```

### 2.4 removePrefix / removeSuffix

去掉字符串的前缀或后缀，常用于文件名处理：

```java
String fileName = StrUtil.removeSuffix("pretty_girl.jpg", ".jpg"); 
// fileName -> pretty_girl
```

同时提供忽略大小写版本：`removePrefixIgnoreCase`、`removeSuffixIgnoreCase`。

还支持 `addPrefixIfNot`、`addSuffixIfNot` 等方法，在不存在前缀/后缀时才添加。

### 2.5 sub 截取

增强版字符串截取，相比 `String.substring()` 的优势：
- **不会越界抛异常**，自动处理边界
- **支持负数索引**，-1 表示最后一个字符前（类似 Python 切片）
- **自动修正起止位置**（即使 start > end 也能正常工作）

```java
String str = "abcdefgh";
StrUtil.sub(str, 2, 3);    // "c"
StrUtil.sub(str, 2, -3);   // "cde"
StrUtil.sub(str, 3, 2);    // "c"（自动修正）
StrUtil.sub(str, 2, -1);   // "cdefg"（注意 -1 不包含最后一个字符）
```

相关方法：`subBefore`、`subAfter`、`subBetween`、`subPre`、`subSuf`、`subByCodePoint` 等。

### 2.6 str / bytes 编码转换

强制指定字符集进行编码/解码，避免原生 `String.getBytes()` 使用系统默认编码导致的乱码问题：

| 方法 | 说明 |
|---|---|
| `str(byte[] bytes, String charset)` | byte 数组按指定字符集转为字符串 |
| `str(byte[] data, Charset charset)` | byte 数组按指定 Charset 解码 |
| `str(ByteBuffer data, Charset charset)` | ByteBuffer 按指定字符集转为字符串 |
| `utf8Str(Object obj)` | 将对象转为 UTF-8 字符串（推荐） |
| `bytes(CharSequence str, String charset)` | 字符串按指定字符集转为 byte 数组 |
| `utf8Bytes(CharSequence str)` | 字符串按 UTF-8 转为 byte 数组 |

### 2.7 format 格式化

类似 SLF4J 的占位符语法，使用 `{}` 作为变量占位符，替代字符串拼接：

```java
String template = "{}爱{}，就像老鼠爱大米";
String str = StrUtil.format(template, "我", "你"); 
// str -> 我爱你，就像老鼠爱大米
```

参数类型为 `Object`，会自动调用 `toString()` 方法。

还支持 Map 格式化（使用 `{varName}` 占位）：

```java
Map<String, Object> map = MapUtil.of(new String[][]{{"a","aValue"},{"b","bValue"}});
StrUtil.format("{a} and {b}", map); // "aValue and bValue"
```

### 2.8 其他常用方法

| 方法 | 说明 |
|---|---|
| `trim(CharSequence str)` | 去除首尾空白（含全角空格、制表符等） |
| `trimToNull(CharSequence str)` | 去除空白后若为空则返回 null |
| `trimToEmpty(CharSequence str)` | 去除空白后若为空则返回空字符串 |
| `reverse(String str)` | 反转字符串 |
| `reverseByCodePoint(String str)` | 按 Unicode code point 反转（支持表情符号等多字节字符） |
| `similar(String str1, String str2)` | 计算两个字符串的相似度（返回 double） |
| `similar(String str1, String str2, int scale)` | 计算相似度百分比 |
| `format(CharSequence template, Map map)` | 使用 `{varName}` 占位格式化 |
| `builder()` / `builder(int capacity)` | 创建 StringBuilder 对象 |
| `strBuilder()` / `strBuilder(int capacity)` | 创建 StrBuilder 对象 |
| `getReader(CharSequence str)` | 获得 StringReader |
| `getWriter()` | 获得 StringWriter |
| `toString(Object obj)` | 调用 toString，null 返回 "null" |
| `toStringOrEmpty(Object obj)` | 调用 toString，null 返回 "" |
| `toStringOrNull(Object obj)` | 调用 toString，null 返回 null |
| `fillBefore(String str, char c, int len)` | 在字符串前填充字符至指定长度 |
| `fillAfter(String str, char c, int len)` | 在字符串后填充字符至指定长度 |
| `truncateUtf8(String str, int maxBytes)` | 按 UTF-8 字节长度截断字符串（自动追加 `...`） |
| `truncateByByteLength(String str, Charset, int maxBytes, int factor, boolean appendDots)` | 按指定编码字节长度截断 |
| `join(CharSequence delimiter, Iterable<?> iterable)` | 集合转字符串 |
| `split(CharSequence str, CharSequence delimiter)` | 分割字符串 |
| `equals(CharSequence str1, CharSequence str2)` | 安全比较（避免 NPE） |
| `contains(CharSequence str, CharSequence searchStr)` | 是否包含子串 |
| `toCamelCase(CharSequence str)` | 转小驼峰（如 `user_name` → `userName`） |
| `toUnderlineCase(CharSequence str)` | 转下划线（如 `userName` → `user_name`） |
| `upperFirst(CharSequence str)` / `lowerFirst(CharSequence str)` | 首字母大写/小写 |
| `padPre(str, size, padChar)` / `padAfter(str, size, padChar)` | 左/右侧填充 |

### 2.9 常量定义

StrUtil 中定义了一些常见字符串常量（实际继承自 `StrPool` 接口）：

| 常量 | 值 |
|---|---|
| `EMPTY` | `""`（空串） |
| `SPACE` | `" "`（空格） |
| `DOT` / `C_DOT` | `"."` |
| `COMMA` / `C_COMMA` | `","` |
| `COLON` / `C_COLON` | `":"` |
| `SLASH` / `C_SLASH` | `"/"` |
| `BACKSLASH` / `C_BACKSLASH` | `"\"` |
| `DASHED` | `"-"` |
| `UNDERLINE` / `C_UNDERLINE` | `"_"` |
| `CR` / `C_CR` | 回车符 `\r` |
| `LF` / `C_LF` | 换行符 `\n` |
| `CRLF` | `\r\n` |
| `TAB` / `C_TAB` | 制表符 |
| `HTML_AMP` / `HTML_LT` / `HTML_GT` / `HTML_NBSP` / `HTML_QUOTE` / `HTML_APOS` | HTML 转义字符 |

---

## 3. RandomUtil —— 随机工具

### 3.1 概述

RandomUtil 是对 JDK 中 `Random` 对象的封装，产生的是**伪随机数**，对大多数场景已经够用。

> 严格来说，Java 产生的随机数都是伪随机数。如需加密安全的随机数，可使用 `getSecureRandom()` 获取 `SecureRandom` 实例。

### 3.2 随机数生成器

| 方法 | 说明 |
|---|---|
| `getRandom()` | 获取 `ThreadLocalRandom` 实例（JDK 7+，线程安全，推荐） |
| `getSecureRandom()` | 获取 `SecureRandom` 实例（加密级强随机数，性能较慢） |

> ⚠️ `ThreadLocalRandom` **不可在多线程间共享对象**，否则会产生重复随机数。

### 3.3 随机整数

| 方法 | 说明 | 范围 |
|---|---|---|
| `randomInt()` | 随机整数 | `[0, 2^32)` |
| `randomInt(int limit)` | 指定上限的随机整数 | `[0, limit)` |
| `randomInt(int min, int max)` | 指定范围的随机整数 | `[min, max)` |

```java
// 产生 [10, 100) 的随机数
int num = RandomUtil.randomInt(10, 100);
```

### 3.4 随机长整数

| 方法 | 说明 | 范围 |
|---|---|---|
| `randomLong()` | 随机长整数 | `[0, 2^64)` |
| `randomLong(long limit)` | 指定上限的随机长整数 | `[0, limit)` |
| `randomLong(long min, long max)` | 指定范围的随机长整数 | `[min, max)` |

### 3.5 随机浮点数

| 方法 | 说明 | 范围 |
|---|---|---|
| `randomDouble()` | 随机浮点数 | `[0, 1)` |
| `randomDouble(Double limit)` | 指定上限的随机浮点数 | `[0, limit)` |
| `randomDouble(double min, double max)` | 指定范围的随机浮点数 | `[min, max)` |
| `randomDouble(double min, double max, int scale, RoundingMode mode)` | 指定范围+精度的随机浮点数 | `[min, max)` |
| `randomDouble(double limit, int scale, RoundingMode mode)` | 指定上限+精度的随机浮点数 | `[0, limit)` |
| `randomDouble(int scale, RoundingMode mode)` | 指定精度的随机浮点数 | `[0, 1)` |

### 3.6 随机字符与字符串

| 方法 | 说明 |
|---|---|
| `randomChar()` | 随机小写字母或数字 |
| `randomChar(String baseString)` | 从指定字符串中随机取一个字符 |
| `randomNumber()` | 随机数字（0~9 单个数字） |
| `randomString(int length)` | 指定长度的随机字符串（数字+大小写字母） |
| `randomString(String baseString, int length)` | 从指定字符集中生成指定长度的随机字符串 |
| `randomNumbers(int length)` | 指定长度的纯数字字符串 |
| `randomColor()` | 生成随机颜色 |

### 3.7 随机 Bytes

| 方法 | 说明 |
|---|---|
| `randomBytes(int length)` | 生成指定长度的随机 byte 数组 |

### 3.8 随机集合元素

| 方法 | 说明 |
|---|---|
| `randomEle(List<T> list)` | 从列表中随机取一个元素 |
| `randomEle(List<T> list, int limit)` | 从列表的前 N 项中随机取一个元素 |
| `randomEle(T[] array)` | 从数组中随机取一个元素 |
| `randomEle(T[] array, int limit)` | 从数组的前 N 项中随机取一个元素 |
| `randomEles(List<T> list, int count)` | 从列表中随机取多个元素（可重复） |
| `randomEleSet(Collection<T> collection, int count)` | 从集合中随机取不重复的元素，返回 Set |

### 3.9 权重随机

| 方法 | 说明 |
|---|---|
| `weightRandom(Iterable<WeightObj<T>> weightObjs)` | 创建带权重的随机生成器 |
| `weightRandom(WeightObj<T>[] weightObjs)` | 创建带权重的随机生成器（数组形式） |

### 3.10 UUID

| 方法 | 说明 |
|---|---|
| `randomUUID()` | 生成标准 UUID 字符串 |
| `simpleUUID()` | 生成简化 UUID（去掉横线） |

---

## 4. Maven 依赖

```xml
<dependency>
    <groupId>cn.hutool</groupId>
    <artifactId>hutool-all</artifactId>
    <version>5.8.46</version>
</dependency>
```

> 也可按需引入单个模块，如 `hutool-core`。

---

*文档来源：[Hutool 官方文档](https://doc.hutool.cn/)*
