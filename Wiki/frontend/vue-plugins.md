---
title: Vue3 常用插件
aliases:
  - Vue 插件
  - Vue Plugin
  - 富文本编辑器
  - ECharts
  - 拖拽
  - 截图
status: draft
source: [[../raw/Front-end/Vue Plugin.md]]
tags:
  - domain/frontend
  - concept/plugins
---

## 核心内容

### 插件速查表
| 插件 | 用途 | 关键词 |
|------|------|--------|
| **Vue-office** | 文档预览（docx/xlsx/pdf） | 在线办公 |
| **WangEditor V5** | 富文本编辑器 | 内容编辑 |
| **Vue-cropper** | 图片裁剪上传 | 头像/封面 |
| **vue3-video-play / XGplayer** | 视频播放器 | 多媒体 |
| **ECharts 5** | 数据可视化图表 | 柱状/折线/按需引入 |
| **Vue-drag-resize** | 元素拖拽与缩放 | 布局调整 |
| **vue.draggable.next** | 列表拖拽排序（SortableJS） | 拖拽排序 |
| **Html2canvas** | 网页截图（JS 方式） | 分享海报 |
| **Vue3-openlayers** | 地图组件 | GIS |
| **Vue-qrcode** | 二维码生成 | 分享/支付 |
| **Vue3-clipboard** | 剪贴板操作 | 复制功能 |

### ECharts 5 按需引入
```typescript
import * as echarts from 'echarts/core';
import { BarChart, LineChart } from 'echarts/charts';
import { TitleComponent, TooltipComponent, GridComponent } from 'echarts/components';
import { CanvasRenderer } from 'echarts/renderers';

echarts.use([TitleComponent, TooltipComponent, GridComponent, BarChart, CanvasRenderer]);
```

### 插件选择原则
- 优先 Vue3 原生支持（而非 Vue2 兼容层）
- 按需引入减少打包体积
- 关注维护活跃度（Star/更新频率）

## 引用来源
- [[../raw/Front-end/Vue Plugin.md]]

## 关联笔记
- [[frontend/vue3]] — 插件在 Vue3 组合式 API 中的使用方式
- [[frontend/vite]] — 按需引入与 Vite 的 treeshaking 配合
- [[frontend/coding-standards]] — 项目目录中 plugins 的组织方式

## 待补充/疑问
- 各插件的详细使用示例和配置
- 插件间的功能重叠对比（如两个视频播放器的选择依据）
