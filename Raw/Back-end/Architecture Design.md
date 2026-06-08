[TOC]
# oauth2
> 参考微信公众号或者小程序登录

- 访问客户端
- 跳转登录获取回调url
- 进入认证中心生成code
- 进入应用服务获得token
- 在认证中心记录token
- 返回token给客户端
- 请求头中携带token
- 认证中心校验返回结果
- 应用中心接收结果，并返回资源

# JWT（token的形式）
> 以.分割为三部分

```
eyJhbGciOiJIUzI1NiJ9.ew0KICAiYXV0aG9yaXRpZXMiIDogWyAiUk9MRV9BRE1JTiIsICJST0xFX1VTRVIiIF0sDQogICJjbGllbnRfaWQiIDogIm15LWNsaWVudC13aXRoLXNlY3JldCIsDQogICJleHAiIDogMTYwNzA5OTYwOCwNCiAgImp0aSIgOiAiOWJjOTJhNDQtMGIxYS00YzVlLWJlNzAtZGE1MjA3NWI5YTg0IiwNCiAgInNjb3BlIiA6IFsgInJlYWQiLCAid3JpdGUiIF0sDQogICJ1c2VyX25hbWUiIDogInVzZXIiDQp9.9lYaULTuoIDJ86-zKDSntJQyHPpJ2mZAbnWRfel99iI
```
> 头部 header base64编译

-声明类型，jwt
-声明加密的算法，HMAC SHA256

```json
{
    "typ":"JWT",
    "alg":"HS256"
}
```
> 有效载荷playload base64编译

- 标准中注册的声明(建议但不强制)
- 公共的声明
- 私有的声明
```json
{
    "iss"?: jwt签发者
    "sub"?: jwt所面向的用户
    "aud"?: 接收jwt的一方
    "exp"?: jwt的过期时间，这个过期时间必须要大于签发时间
    "nbf"?: 定义在什么时间之前，该jwt都是不可用的.
    "iat"?: jwt的签发时间
    "jti"?: jwt的唯一身份标识
    "uid"：公共/私有声明信息
    "role":公共/私有声明信息
}
```
> 签名signature

- 使用header中声明的加密方式加密
- 参数一使用base64编译后的header和payload以.分割
- 参数二是约定的盐secret

```javascript
HMASHA256(
base64UrlEncode(header)+'.'+base64UrlEncode(payload),
secret
)
```

# 单点登录（SSO）
- 用户尝试访问子系统A，但尚未登录。
- 子系统A检测到用户未登录，将用户重定向到中间跳转页面，向中央认证中心（IdP）发送请求进行身份验证。
- 没有令牌，中间跳转页面重定向到认证中心登录页，输入用户名和密码进行登录。
- 认证中心验证用户身份后，颁发一个令牌（如JWT），并将用户重定向回子系统A。
- 子系统A接收到令牌后，通常将其存储在客户端（如Cookie、localStorage或者 sessionStorage）中。
- 用户尝试访问子系统B，但尚未登录。
- 子系统B检测到用户未登录，将用户重定向到中间跳转页面，向中央认证中心（IdP）发送请求进行身份验证。
- 认证中心检查用户是否已经登录（通过检查存储在Cookie、localStorage或者 sessionStorage中的令牌）。
- 如果用户已经登录，认证中心将用户重定向回子系统B，并附带令牌。
- 子系统B接收到令牌后，通常将其存储在客户端（如Cookie、localStorage或者 sessionStorage）中。

## SESSION+COOKIE模式
```mermarid
flowchart TB
    browser((客户端))
    subgraph 鉴权
    auth{认证中心}
    session[(session)]
    end
    subgraph 应用
        sys1[[子系统1]]
        sys2[[子系统2]]
    end
    browser--->|登录|auth
    auth--->|查询/创建 sid|session
    session--->|sid|auth
    auth--->|cookie:sid|browser
    browser--->|cookie:sid|sys1
    sys1--->|sid|auth
    auth--->|valid|sys1
    sys1--->|source|browser
    browser--->|cookie:sid|sys2
    sys2--->|sid|auth
    auth--->|valid|sys2
    sys2--->|source|browser
```
> 原理

利用cookie同主域共享递的特性，避免重复登录，共享用户信息。

> 优势

- 统一由认证中心控制登录状态，对用户强控制；

> 劣势

- 子系统越多，认证中心服务器性能要求越高；
- 认证中心处理并发请求压力会很大；

## Token模式
```mermarid
flowchart LR
    browser((客户端))
    auth{认证中心}
    subgraph 应用
        sys1[[子系统1]]
        sys2[[子系统2]]
    end
    browser--->|登录|auth
    auth--->|Token|browser
    browser--->|Token|sys1
    sys1--->|source|browser
    browser--->|Token|sys2
    sys2--->|source|browser
```
> 原理

Token（通常为JWT），包含用户信息。

> 优势

- 验证过程在子系统中进行，认证中心压力小；

> 劣势

- 认证中心失去了对用户的控制；

## 双Token模式
```mermarid
flowchart LR
    browser((客户端))
    auth{认证中心}
    subgraph 应用
        sys1[[子系统1]]
        sys2[[子系统2]]
    end
    browser--->|登录|auth
    auth--->|Token + Refresh Token|browser
    browser--->|Token|sys1
    sys1--->|source|browser
    browser--->|Token|sys2
    sys2--->|source|browser
```
> 原理

Token用于子系统验证，Refresh Token用于Token过期后，重新向认证中心获取Token；
> 优势

- 访问令牌的生命周期较短，更安全；
- 可以独立管理访问令牌和刷新令牌的过期时间，对用户有一定的控制力。

> 劣势

- 复杂性增加，成本增加；

