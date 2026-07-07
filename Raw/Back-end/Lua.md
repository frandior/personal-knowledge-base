## 数据类型
> 判断数据类型：`type(<value>)`

| 数据类型     | 描述                                                                             | 例子                                                                          |
| -------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------- |
| nil      | 这个最简单，只有值 `nil` 属于该类，表示一个无效值（在条件表达式中相当于 `false`）。                              |                                                                             |
| boolean  | 包含两个值：`false` 和 `true`                                                         | local isSuccess = true                                                      |
| number   | 表示双精度类型的实浮点数                                                                   | local num = 3                                                               |
| string   | 字符串由一对双引号或单引号来表示                                                               | local str = "Hello world"                                                   |
| function | 由 C 或 Lua 编写的函数                                                                | function <函数名>(\[argument...])<br>return <返回值><br>end                       |
| table    | Lua 中的表（table）其实是一个“关联数组”（associative arrays），数组的索引可以是数字、字符串或表类型。数组是从1开始，而不是0。 | local arr = {"java","python","lua"}<br><br>local map = {name="Jack",age=21} |

## 语法
* 字符串拼接
```lua
local str = 'hello'..'world'
```
* table 取值
```lua
local arr = {"java","python","lua"};
arr[1]

local map = {name="Jack",age=21};
map["name"] or map.name
```
* for循环
```lua
local arr = {"java","python","lua"};
for index,value in ipairs(arr) do
	print(index,key)
end

local map = {name="Jack",age=21};
for key,value in ipairs(map) do
	print(key,key)
end
```
* 条件控制
```lua
if(布尔表达式)
then
--[ todo --]
else
--[ todo --]
end
```

## OpenResty

### 使用

*  配置lua文件访问路径
`lua_package_path "/usr/local/openresty/lualib/?.lua;;";`
`lua_package_cpath "/usr/local/openresty/lualib/?.so;;";`
* 配置代理的脚本文件
`default_type application/json;`
`content_by_lua_file lua/item.lua;`

```nginx
http {
	include       mime.types;
    default_type  application/octet-stream;
    sendfile      on;
    keepalive_timeout 65;

    #lua模块
    lua_package_path "/usr/local/openresty/lualib/?.lua;;";
    #c模块
    lua_package_cpath "/usr/local/openresty/lualib/?.so;;";
    
    server {
        listen       8081;
        server_name  localhost;

        location /api/item {
            # 默认的响应类型
            default_type application/json;
            # 响应结果由lua/item.lua文件来决定
            content_by_lua_file lua/item.lua;
        }

        location / {
            root   html;
            index  index.html index.htm;
        }

        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }
    }
}
```
