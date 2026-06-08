### Vue-office

> 支持多种文件(docx、.xlsx、pdf)预览 &#x20;

[官网链接](https://501351981.github.io/vue-office/examples/docs/guide/)

### WangEditor V5

> 富文本编辑器

[官网链接](https://www.wangeditor.com/v5/)

### Vue-cropper

> 图片剪辑上传插件

[官网链接](https://github.com/xyxiao001/vue-cropper#readme)

### vue3-video-play

> 视频播放器

[官网链接](https://xdlumia.github.io/)

### XGplayer

> 视频播放器

[官网链接](https://v2.h5player.bytedance.com/)

### ECharts5

> 图表插件

[官网链接](https://echarts.apache.org/zh/index.html)

```javascript
// 引入 echarts 核心模块，核心模块提供了 echarts 使用必须要的接口。
import * as echarts from "echarts/core";
 
/** 引入柱状图and折线图图表，图表后缀都为 Chart  */
import { BarChart, LineChart } from "echarts/charts";
 
// 引入提示框，标题，直角坐标系，数据集，内置数据转换器组件，组件后缀都为 Component
import {
  TitleComponent,
  TooltipComponent,
  GridComponent,
  DatasetComponent,
  TransformComponent,
} from "echarts/components";
 
// 标签自动布局，全局过渡动画等特性
import { LabelLayout, UniversalTransition } from "echarts/features";
 
// 引入 Canvas 渲染器，注意引入 CanvasRenderer 或者 SVGRenderer 是必须的一步
import { CanvasRenderer } from "echarts/renderers";
 
// 注册必须的组件
echarts.use([
  TitleComponent,
  TooltipComponent,
  GridComponent,
  DatasetComponent,
  TransformComponent,
  BarChart,
  LabelLayout,
  UniversalTransition,
  CanvasRenderer,
  LineChart,
]);
 
// 导出
export default echarts;
```

### Vue-drag-resize

> 用于调整大小和拖动元素的 Vue2 && Vue3 组件

[官网链接](https://github.com/kirillmurashov/vue-drag-resize#readme)

### Vue.draggable.next

> 基于 Sortable.js 的 Vue 3 兼容拖放组件

[官网链接](https://github.com/SortableJS/vue.draggable.next#readme)

### Html2canvas

> JavaScript 截图

[官网链接](https://html2canvas.hertzen.com/)

### Vue3-openlayers

> 地图 Vue 3.x 组件

[官网链接](https://vue3openlayers.netlify.app/)

### Vue-qrcode

> 二维码

[官网链接](https://fengyuanchen.github.io/vue-qrcode/)

### Vue3-clipboard

> 剪贴板

[官网链接](https://github.com/soerenmartius/vue3-clipboard#readme)

### 复制网站插件

step1.dev