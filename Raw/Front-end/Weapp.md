### 性能与体验

#### 启动性能
1. 分包


```json
// app.json subPackages
{
  "pages":[
    "pages/index",
    "pages/logs"
  ],
  "subPackages": [
    {
      "root": "packageA",
      "name": "pack1",
      "pages": [
        "pages/dog"
      ],
      "entry": "index.js"，
      //入口文件，加载包之前先加载该文件
      "independent": true
      //独立分包 不会加载主包信息
    },
    {
      "root": "packageB",
      "name": "pack2",
      "pages": [
        "pages/apple"
      ]
    }
  ],
  "preloadRule": {
    "packageA/pages/cat": {
      "network": "all",
      "packages": ["__APP__"]
    },
    "packageB/pages/apple": {
      "network": "wife",
      "packages": ["pack1"]
    },
  }
}
```

2. 独立分包

> getApp()获取取决于主包是否被加载,未被加载可获得默认值getApp({allowDefault: true})

3. 分包预加载

> "__APP__" 代表主包，独立包使用，network：all/wifi,packages：name/root


4. 分包异步化

> ^2.11.2,跨包调用组件/js文件

```json
{
  "usingComponents": {
    "button": "../../packageB/components/button",
  },
  //占位符，异步加载前显示
  "componentPlaceholder": {
    "button": "view",
  }
}
```


```js
require('../subPackageB/utils.js', utils => {
  console.log(utils.whoami) // Wechat MiniProgram
}, ({mod, errMsg}) => {
  console.error(`path: ${mod}, ${errMsg}`)
})
```
5. 按需引入

> ^2.11.1


```json
{
  "lazyCodeLoading": "requiredComponents"
}
```
6. 初始渲染缓存

> ^2.11.1 单页面或者全局都可以


```json
{
  "initialRenderingCache": "static"
}

```
7. 数据预拉取

- 小程序管理中台开启并配置
- 编辑器中开起数据预拉取
- `setBackgroundFetchToken` 设置token/默认toekn，用于预拉取数据接口的校验
- `getBackgroundFetchData`在app启动后主动拉取数据 fetchType：periodic周期性/pre预拉取
- `onBackgroundFetchData`监听微信周期性拉取数据

```js
App({
  let targetData = {};
  let dataTimeStamp = 0;

  onLaunch() {
    wx.setBackgroundFetchToken({
      token: 'your-token-here' // 使用固定的或者基于设备的TOKEN
    });

    wx.onBackgroundFetchData((res) =&gt; {
      if (res.timeStamp &gt; dataTimeStamp) {
        targetData = res.fetchedData;
        dataTimeStamp = res.timeStamp;
        // 处理新数据
      }
    });

    wx.getBackgroundFetchData({
      fetchType: 'pre',
      success(res) {
        if (res.timeStamp &gt; dataTimeStamp) {
          targetData = res.fetchedData;
          dataTimeStamp = res.timeStamp;
          // 处理新 or 旧数据
        }
      }
    });
  }
});
```

### 运行时性能
1. setData合理使用
2. 渲染性能
- 少用 onPageScroll
3. 页面切换优化
- 首屏渲染
- 数据预拉取
- 分包预加载
4. 资源下载优化
- 图片资源优化
- 固定图片大小，防止图片大小二次改变
5. 内存优化
- 定时器清理
- 事件监听解绑
- 不要页面全局变量
- 内存分析



