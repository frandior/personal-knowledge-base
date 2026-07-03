[TOC]

# 快捷键(mac|win)

*   抽取方法：ctrl + alt + M
*   生成构造方法：command + N | alt + insert
*   导包：alt + enter
*   打印：sout
*   入口：psvm（public static void main(String\[] args) {}）
*   增强for：集合名字.for
*   查看源码：ctrl + B
*   返回上层引用：command + alt + <-
*   查看类的参数：command + p (mac) | ctrl + P (win)
*   自动完善变量声明：command + alt + v | ctrl + alt + v
*   向下复制一行: ctrl + D
*   整行删除：command + delete | ctrl + Y
*   自动补充;：ctrl + shift + enter
*   快速引用：alt + enter
*   提示代码块：ctrl + J
*   使用环绕块：ctrl + alt + T
*   移动整行代码：ctrl + shift + ↑/↓
*   方法的形参提示：ctrl + P
*   批量修改变量名：shfit + F6
*   抽取代码：ctrl + alt + M
*   重写父类方法：ctrl + O
*   实现接口的方法：ctrl + I
*   单词大小写切换：ctrl + shift + U
*   批量导包：ctrl + alt + O
*   显示当前类结构：ctrl + F12
*   退回前一个页面：ctrl + alt + ←
*   查看类的继承关系：ctrl + H
*   类的UML关系图：ctrl + alt + U
*   回溯变量或者方法来源：ctrl + alt + B
*   全局搜索：ctrl + shift + F
*   格式化代码：ctrl + alt + L
*   多行注释：ctrl + shift + /
*   方法注释：/ + * + * + Enter

# 配置

*  项目预设：File → New Projects Setup → Settings for New Projects
*   serializable 自动生成和锁定本号：settings => Editor => Inspections => serializable class without 'serialVersionUID' & Transient field is not initialized on deserialization

*   提示不区分大小写：settings => Editor => General => Code Completion => 取消 Match case

*   自动补充声明：settings => Editor => General => Code Completion => 勾选Suggest variable and parameter names 和 Suggest names for class fields

*   取消双击shift搜索：settings => Advanced Settings => search Double => Disabled double modifier key shortcuts

*   自动导入：settings => Editor => General => Auto Import => Add unambiguous imports on the fly 和 Optimize imports on the fly

*   文件编码格式：settings => Editor => File Encodings => UTF-8

*   自动注释：settings => Editor => File and Code Templates => Includes => File Header

    /\*\*

    *   ClassName: \${NAME}
    *   Package: \${PACKAGE\_NAME}
    *   Description: TODO
    *   @Author: Frandior
    *   @Create: `${DATE} - $`{TIME}
    *   @Version: v1.0\
        \*/

*   自动编译：settings => Build,Execution,Deployment => Complier => Build project automatically 和 Compile independent modules in parallel

*   自动删除commit信息：settings => Version Control => Commit => Clear initial commit message

*   保存自动格式化：settings => Tools => Actions on Save => Reformat code
*   新增服务实例：services -> 右击 -> copy configuration -> modify options -> add VM options -> -Dserver.port=端口号

# 插件

*   any-rule：搜索正则
*   ptg：自动生成重载方法
*   Alibaba Java Coding Guidelines: 开发规范
*   Translation：翻译软件
*   GenerateAllSetter: 生成指定类的setter方法和默认值
*   Rainbow Brackets: 括号颜色
*   CodeGlance: 代码地图
*   Key Promoter X: 快捷键提示
*   JavaDoc: 方法注释工具
*   mybatisX：从数据库生成POJO
*   apifox: 文档助手
# 自定义代码模板

*   后缀补全\:setting => Editor => General => Postfix Completion => Java => + => Java

    Key: list Mininum lauguage level: jdk8&#x20;

*   ArrayList<\$EXPR\$> \$END$\ = new ArrayList<>();

*   实时模板: setting => Editor => Live Templates => 选中/创建Group CustomerDefine => + => Live Template

    Abbreviation: test Description: 调用单元测试方法 
    Template text： 
    @Test public void test\$var1\$(){  
    \$var2\$
    } 
    define: java

# Debug

1.  添加断点
2.  启动调试
3.  单步观察
4.  观察变量和执行流程，找到并解决问题

*   行断点
*   方法断点
*   属性断点
*   条件断点
*   异常断点
*   线程断点

