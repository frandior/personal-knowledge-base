---
title: Vite 构建工具
aliases:
  - Vite
  - 构建工具
  - 打包优化
  - Vite 插件
  - Vite 配置
status: ready
source: [[../raw/Front-end/Vite.md]]
tags:
  - domain/frontend
  - concept/vite
---

## 核心内容

### 核心概念
- **环境变量**：`loadEnv(mode, cwd)` 用于服务端配置；`import.meta.env` 用于浏览器端访问
- **前缀校验**：`envPrefix: 'VITE_'` 控制哪些环境变量可被客户端访问
- **依赖预构建**：`optimizeDeps.exclude` 排除指定依赖不预构建

### 路径与别名
```typescript
// __dirname → 当前文件绝对目录
// process.cwd() → Node 执行目录（项目根）
resolve: {
  alias: { '@': path.resolve(__dirname, './src') }
}
```

### CSS 配置
| 配置项 | 用途 |
|--------|------|
| `css.modules.localsConvention` | 类名格式：驼峰 vs 中划线 |
| `css.modules.scopeBehaviour` | 模块化 `local` / 全局 `global` |
| `css.preprocessorOptions.scss.additionalData` | 全局注入 SCSS 变量 |
| `css.devSourcemap: true` | 调试时定位源文件 |
| `css.postcss` | 后处理（如 `postcssPresetEnv` 语法降级） |

### 构建优化
| 策略 | 配置 | 说明 |
|------|------|------|
| 分包 | `build.rollupOptions.output.manualChunks` | 将 `node_modules` 打入 vendor chunk |
| 压缩 | `vite-plugin-compression` | 生成 `.gz` 文件（需服务端配合） |
| CDN | `vite-plugin-cdn-import` | 生产环境用 CDN 替代 node_modules |
| 资源内联 | `build.assetsInlineLimit: 4096` | 小于 4KB 的资源内联 base64 |
| 多入口 | `build.rollupOptions.input` | 多页面应用配置 |

### 代理配置
```typescript
server: {
  proxy: {
    '/api': {
      target: 'http://backend:8080',
      changeOrigin: true,   // 修改请求头 origin
      rewrite: (path) => path.replace(/^\/api/, '')
    }
  }
}
```

### 插件钩子执行顺序
```
Alias → enforce: 'pre' → Vite 核心 → 无 enforce → Vite 构建 → enforce: 'post' → 后置构建
```

| 钩子 | 用途 |
|------|------|
| `config(config, env)` | 修改 Vite 配置，接收插件参数 |
| `configResolved(resolved)` | 获取最终配置（只读） |
| `configureServer(server)` | 添加自定义中间件 |
| `transformIndexHtml(html)` | 修改 HTML 内容（如替换 `<title>`） |
| `handleHotUpdate` | 自定义 HMR 更新逻辑 |

### 常用插件
| 插件 | 用途 |
|------|------|
| `unplugin-auto-import` | 自动导入 Vue/VueRouter API，无需手动 import |
| `vite-plugin-mock` | Mock 数据（MockJS 生成随机数据） |
| `vite-plugin-checker` | 开发时 TypeScript 类型检查 |
| `vite-plugin-compression` | 构建后 Gzip 压缩 |
| `vite-plugin-cdn-import` | CDN 依赖引入（仅生产环境） |

### 动态资源加载
```typescript
// 方式一：动态 import
import(`./assets/${path}.jpg`).then(file => source.value = file.default);

// 方式二：new URL（推荐）
const url = new URL(`./assets/${path}.jpg`, import.meta.url);
```

## 引用来源
- [[../raw/Front-end/Vite.md]]

## 关联笔记
- [[frontend/vue3]] — `AutoImport` 自动导入 Vue API，`app.use(plugin)` 安装 Vite 插件
- [[frontend/typescript]] — `vite-env.d.ts` 声明合并，`checker({ typescript: true })` TS 检查
- [[tools/git]] — 构建产物与 Git 版本管理

## 待补充/疑问
- Vite 的底层原理（esbuild 预构建、Rollup 生产打包）
- `vite.config.ts` 完整配置参考（ssr、worker、esbuild 选项等）
- 与 Webpack 的详细对比与迁移指南
