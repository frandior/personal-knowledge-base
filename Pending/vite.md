### 环境变量

> loadEnv:用于服务端
> import.meta.env:用于浏览器端

```javascript
import BaseConfig from "./BaseConfig";
import ProdConfig from "./ProdConfig";
import DevConfig from "./DevConfig";
import { defineConfig,loadEnv } from 'vite'
const enResolver = {
	"build":()=>{
		return Object.assign({},BaseConfig,ProdConfig)	
	},
	"server":()=>{
		return Object.assign({},BaseConfig,DevConfig)
	}
}
export default defineConfig(({command,mode})=>{
	//获取环境变量
	const env = loadEnv(mode,process.cwd())//mode:server|build envDir:文件所在目录 prefixes：前缀变量默认'VITE_'(配合envPrefix校验前缀变量)
	return enResolver[command]();
})
```

```javascript
.env.development

VITE_APP_KEY = "development"
```

```javascript
.env.production

VITE_APP_KEY = "production"
```

```javascript
.env.test

VITE_APP_KEY = "test"
```

```javascript
"name": "Vite",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "test": "vite --mode test",
  },
  "dependencies": {},
  "devDependencies": {},
}
```

### 编译依赖管理

> optimizeDeps

```javascript
export default defineConfig({
	optimizeDeps:{
		exclude:[] //指定数组中的文件不进行依赖预构建
	}
})
```

### 前缀校验

> envPrefix

```javascript
export default defineConfig({
	envPrefix:"VITE_" //环境变量前缀校验字段，不然import.meta.env无法输出
})
```

### CSS配置

> modules配置

```javascript
export default defineConfig({
	css:{
		modules:{
			localsConvention:"dashesOnly",//scope格式 中划线:dashesOnly dashes  驼峰：camelCase camelCaseOnly
			scopeBehaviour:"local",//配置当前模块化行为:模块化local 全局化global
			generateScopedName:(name,filename,css)=>`${name}_${Math.random().toString(36).substr(3,8)}`,//生成规则 函数|字符串 "[name]_[local]_[hash:5]"
			hasPrefix:"",//生成混淆字符
			globalMoudulePaths:[],//存放参入css模块化的文件路径
		}
	}
})
```

### CSS预处理配置

> SASS引入全局变量

```javascript
export default defineConfig({
  css: {
    preprocessorOptions: {
      scss: {
        additionalData: `@import "@/styles/variables.scss";`
      }
    }
  }
})
```

### 调试文件路径查询

> devSourcemap

```javascript
export default defineConfig({
  css: {
    devSourcemap:true
  }
})
```

### POSTCSS

> 后编译器，语法兼容降级,postcssPresetEnv()返回插件包

```javascript
export default defineConfig({
  css: {
    postcss:{
		pulgins:[postcssPresetEnv()]
	}
  }
})
```

### 路径解析

> \_\_dirname：当前文件绝对路径目录\
> process.cwd()\:node执行文件目录
>
> path：路径字符串处理模块，解决不同系统路径的兼容性

```javascript
const path = reqiure("path")
//获取文件
__dirname => "E:\webWork\DUAP\large screen\src\styles"
path.resolve(__dirname,"./variable.scss") =>"E:\webWork\DUAP\large screen\src\styles\variable.scss"
process.cwd()=>"E:\webWork\DUAP\large screen"
```

### 文件路径别名

> alias

```javascript
const path = reqiure("path")
export default defineConfig({
  	resolve:{
		alias:{
			"@":path.resolve(__dirname,"./src")
		}
	}
})
```

### Mockjs

> 接口模拟数据

```shell
npm i mockjs vite-plugin-mock --save-dev
```

```typescript
import {viteMockServe} from "vite-plugin-mock";
import { defineConfig } from 'vite'
export default defineConfig({
  plugins:[
	viteMockServe()
  ]
})
```

```typescript
//项目文件夹下 创建文件夹 mock
import mockJS from "mockjs";
const userList = mockJS.mock({
   "data|100":[{
        name:"@name",
        "id|+1":0,
        time:"@time",
        date:"@date"
    }] 
})
module.exports = [
  {
    method: "post",
    url: "/api/users",
    response: ({ body }) => {
      return {
        code: "0",
        msg: "成功",
        data: userList
      };
    },
  },
];
```

### Build构建策略

> 静态文件的打包配置

```javascript
export default defineConfig({
  build:{
    rollupOptions:{
        output:{
			assetFileNames:"[hash].[name].[ext]"  //ext指文件后缀
		}
    },
	assetsInlineLimit:4096,//静态文件打包体积上线
	outDir:"dist",//打包文件的出口地址
	assetsDir:"static",//静态文件存放文件夹名称
  }
})
```

### AutoImport

> 自动导入vue的相关函数

```javascript
import { defineConfig } from 'vite'
import AutoImport from 'unplugin-auto-import/vite'
import vue from "@vitejs/plugins-vue"
export default defineConfig({
  plugins:[
    vue(),
    AutoImport({
        imports:['vue','vue-router']
    })
  ]  
})
```

### 设置代理

> proxy

```javascript
import { defineConfig } from 'vite'

export default defineConfig({
  server:{
      proxy:{
			"/api":{
				target:"",//访问地址
				ws:true,//websocket
				secure:false,//https->true,http->false
				changeOrigin:true,//是否跨域
				rewrite:(path)=>path.replace(/^\/api/,"")
			}
      }
  }
})
```

### 插件钩子

> 前置dep

```javascript
export default defineConfig({
    plugins:[
        viteAliasPlugin("1")
    ]
})
```

> config：用于接受参数，修改vite-plugins的默认参数。

```javascript
const viteAliasPlugin = (params) => ({
  	config: (config,env) => {
		console.log(params,config,env) //params=>1;config=>vite.config.js内容；env=>环境信息
		return {
    		resolve: {
      			alias: {
        			foo: 'bar'
    			}
  			}
		}
	}
})
```

> `configResolved`：解析完配置后回调，用于获取和存储参数

```javascript
export default () => ({
  configResolved(resolvedConfig) {
    console.log("configResolved",  resolvedConfig);//最后的config配置
  },
});
```

> configureServer：用于中间件\
> configurePreviewServer：服务器打包预览中间件

```javascript
const myPlugin = () => ({
  name: 'configure-server',
  configureServer(server) {
    // 请求->静态资源中间件->用户认证中间件->API中间件
    return () => {
      server.middlewares.use((req, res, next) => {
        // 自定义请求处理...
      })
    }
  }
})
```

> transformIndexHtml：HTML字符串转换

```javascript
const htmlPlugin = () => {
  return {
    name: 'html-transform',
    transformIndexHtml(html) {
      return html.replace(
        /<title>(.*?)<\/title>/,
        `<title>Title replaced!</title>`
      )
    }
  }
}
```

> handleHotUpdate：执行自定义 HMR 更新处理

> Plugins执行顺序

```markdown
Alias => enforce: 'pre'插件 => Vite 核心插件=> 无enforce 插件 => Vite 构建插件 => enforce: 'post' 插件 => Vite 后置构建插件（最小化，manifest，报告）
```

### TS 语法检查

> vite-plugin-checker

```typescript
//vite.config.ts
export default defineConfig({
    plugins:[
        checker({
            typescript:true
        })
    ]
})
//tsconfig.json
{
    "compilerOptions": {
        "skipLibCheck": true, //跳过检查node_modules
		"module":"ESNext", //js编译到指定版本
		"moduleResolution":"Node" //node_modules中寻找依赖路径
    }
}
//package.json
{
  "name": "vitePlugins",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "dev": "vite",
    "build":"tsc --noEmit && vite build",//先执行编译，通过才能打包
    "test": "test"
  },
  "author": "",
  "license": "ISC",
  "devDependencies": {
    "typescript": "^5.6.3",
    "vite": "^5.4.10",
    "vite-plugin-checker": "^0.8.0"
  }
}
//vite-env.d.ts 全局声明合并
//三斜线指令用于指定依赖关系
/// <reference types="vite/client" /> 
interface ImportMetaEnv {
    readonly VITE_PROXY_TARGET:string;
}
```

### 分包优化

> 将node\_modules的依赖打到vendor中，名字不变的情况下使用缓存加载

```javascript
import { defineConfig,loadEnv } from "vite";
import path from "path";
export default defineConfig(({command,mode})=>{
    return {
        build:{
            minify:false, //压缩
            rollupOptions:{
                input:{//多入口
                    main:path.resolve(__dirname,"./index.html"), 
                    product:path.resolve(__dirname,"./product.html"),
                },
                output:{//打包出口
					//自定义的公共 chunk
                    manualChunks:(id)=>{ 
						//命名为 vendor 的 chunk，它包含所有在 node_modules 中的依赖
                        if (id.includes('node_modules')) {
                            return 'vendor';
                        }
                    }
                }
            }
        }
    }
});
```

### 文件压缩

> vite-plugin-compression&#x20;

```typescript
import viteCompression from "vite-plugin-compression";
export default defineConfig({
    plugins:[
        viteCompression()
    ]
})
//服务端读取gzip文件需要这支响应头 content-type:"gzip" 文件小不用压缩，浏览器解压需要时间
```

### CDN网络

> vite-plugin-cdn-import  只在生产环境中生效

```typescript
import viteCDNPlugin from "vite-plugin-cdn-import";
export default defineConfig({
    plugins:[
        viteCDNPlugin({
			modules:[{
				name:"lodash",
				var:"_",
				path:"https://cdn.bootcdn.net/ajax/libs/lodash.js/4.17.21/lodash.min.js"
			}]
		})
    ]
})
```
### 静态资源动态加载

> vite会处理静态和半静态资源

```typescript
    const source = ref<string>('');
    const loadImg = path => {
        import(`./assets/${path}.jpg`).then(file =>{
            source.value = file.default;
        })
    }
    loadImg('icon');
```

```typescript
    const source = ref<string>('');
    const loadImg = path => {
        const url = new URL(`./assets/${path}.jpg`,import.meta.url);
        source.value = url.pathname;
    }
    loadImg('icon');
```
