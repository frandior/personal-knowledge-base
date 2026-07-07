# 安装OpenResty



# 1.安装

首先你的Linux虚拟机必须联网

## **1）安装开发库**

首先要安装OpenResty的依赖开发库，执行命令：

```sh
yum install -y pcre-devel openssl-devel gcc --skip-broken
```



## **2）安装OpenResty仓库**

你可以在你的 CentOS 系统中添加 `openresty` 仓库，这样就可以便于未来安装或更新我们的软件包（通过 `yum check-update` 命令）。运行下面的命令就可以添加我们的仓库：

```
yum-config-manager --add-repo https://openresty.org/package/centos/openresty.repo
```



如果提示说命令不存在，则运行：

```
yum install -y yum-utils 
```

然后再重复上面的命令



## **3）安装OpenResty**

然后就可以像下面这样安装软件包，比如 `openresty`：

```bash
yum install -y openresty
```



## **4）安装opm工具**

opm是OpenResty的一个管理工具，可以帮助我们安装一个第三方的Lua模块。

如果你想安装命令行工具 `opm`，那么可以像下面这样安装 `openresty-opm` 包：

```bash
yum install -y openresty-opm
```



## **5）目录结构**

默认情况下，OpenResty安装的目录是：/usr/local/openresty

![image-20200310225539214](assets/image-20200310225539214.png) 

看到里面的nginx目录了吗，OpenResty就是在Nginx基础上集成了一些Lua模块。



## **6）配置nginx的环境变量**

打开配置文件：

```sh
vi /etc/profile
```

在最下面加入两行：

```sh
export NGINX_HOME=/usr/local/openresty/nginx
export PATH=${NGINX_HOME}/sbin:$PATH
```

NGINX_HOME：后面是OpenResty安装目录下的nginx的目录

然后让配置生效：

```
source /etc/profile
```



# 2.启动和运行

OpenResty底层是基于Nginx的，查看OpenResty目录的nginx目录，结构与windows中安装的nginx基本一致，运行方式与nginx基本一致：

```sh
# 启动nginx
nginx
# 重新加载配置
nginx -s reload
# 停止
nginx -s stop
```


# 3.使用

加载OpenResty的lua模块：

```nginx
#lua 模块
lua_package_path "/usr/local/openresty/lualib/?.lua;;";
#c模块     
lua_package_cpath "/usr/local/openresty/lualib/?.so;;";  
```

配置代理的脚本文件
`default_type application/json;`
`content_by_lua_file lua/example.lua;`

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
    
    # 负载均衡 请求会被hash算法过滤指定访问地址
    upstream tomcat-cluster {
	    hash $request_uri;
	    server <ip>:<port>;
	    server <ip>:<port>;
    }
    
    server {
        listen       8081;
        server_name  localhost;
		
		location /path {
            proxy_pass http://<ip>:<port>
        }
		
        location /api/path {
            # 默认的响应类型
            default_type application/json;
            # 响应结果由lua/item.lua文件来决定
            content_by_lua_file lua/example.lua;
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


## 编写脚本
### 获取参数
| 参数格式     | 参数示例           | 参数解析代码示例                                                                                                                                |
| -------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 路径占位符    | `/item/1001`   | 正则表达式匹配:<br>`location ~ /item/(\d+) {content_by_lua_file lua/example.lua;}`<br>匹配到的参数会存入Nginx.var数组中，可以用角标获取<br>`local id = ngx.var[1]` |
| 请求头      | `id: 1001`     | 获取请求头，返回值是table类型<br>`local headers = ngx.req.get_headers()`                                                                            |
| Get请求参数  | `?id=1001`     | 获取GET请求参数，返回值是table类型<br>`local getParams = ngx.req.get_uri_args()`                                                                     |
| Post表单参数 | `id=1001`      | 读取请求体<br>`ngx.req.read_body()`<br>获取POST表单参数，返回值是table类型<br>`local postParams = ngx.req.get_post_args()`                                |
| JSON参数   | `{"id": 1001}` | 读取请求体<br>`ngx.req.read_body()`<br>获取body中的json参数，返回值是string类型<br>`local jsonBody = ngx.req.get_body_data()`                             |

### 封装工具

```lua
-- 封装函数request.lua，发送http请求，并解析响应
local function read_http(path, params)
    local resp = ngx.location.capture(path,{
        method = ngx.HTTP_GET,
        args = params,
    })
    if not resp then
        -- 记录错误信息，返回404
        ngx.log(ngx.ERR, "http not found, path: ", path , ", args: ", args)
        ngx.exit(404)
    end
    return resp.body
end
-- 将方法导出
local _M = {  
    read_http = read_http
}  
return _M
```

```lua
-- example.lua
local request = require('request')
-- 解析工具
local cjson = require('cjson')

local read_http = request.read_http
local id = ngx.var[1]
local itemJSON = read_http("/path"..id,nil)
local stockJSON =  read_http("/stock"..id,nil)
--json转table
local item = cjson.decode(itemJSON)
local stock = cjson.decode(stockJSON)

item.stock = stock.stock

ngx.say(cjson.encode(item))
```

