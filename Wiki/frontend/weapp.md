---
title: 微信小程序
aliases:
  - Weapp
  - 小程序
  - 微信小程序
  - 小程序性能优化
  - 分包
status: draft
source: [[../raw/Front-end/Weapp.md]]
tags:
  - domain/frontend
  - concept/weapp
---

## 核心内容

### 启动性能优化
| 策略 | 说明 |
|------|------|
| **分包** | `subPackages` 拆分代码，减少主包体积 |
| **独立分包** | `independent: true`，不加载主包即可启动 |
| **分包预加载** | `preloadRule` 配置预加载规则（`network: all/wifi`） |
| **分包异步化**（2.11.2+） | 跨分包引用组件/JS，用 `componentPlaceholder` 占位 |
| **按需引入**（2.11.1+） | `lazyCodeLoading: "requiredComponents"` |
| **初始渲染缓存** | `initialRenderingCache: "static"` |
| **数据预拉取** | `setBackgroundFetchToken` + `getBackgroundFetchData` |

### 运行时性能
- **setData 合理使用**：减少调用频率和数据量
- **少用 onPageScroll**：高频触发影响渲染
- **图片优化**：固定图片尺寸，避免二次布局
- **内存管理**：定时器清理、事件解绑、避免全局变量

### 分包配置示例
```json
{
  "subPackages": [{
    "root": "packageA",
    "name": "pack1",
    "pages": ["pages/dog"],
    "independent": true
  }],
  "preloadRule": {
    "packageA/pages/cat": {
      "network": "all",
      "packages": ["__APP__"]
    }
  }
}
```

## 引用来源
- [[../raw/Front-end/Weapp.md]]

## 关联笔记
- [[frontend/uni-app]] — Uni-app 跨端框架与小程序的关系
- [[frontend/vite]] — Web 端构建优化与小程序的对比

## 待补充/疑问
- 小程序登录流程（wx.login + code2session）
- 小程序与公众号/企业微信的打通
