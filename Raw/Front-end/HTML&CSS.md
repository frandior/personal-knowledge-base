[TOC]
# content 伪类应用

```html
<div class="list">
	<div class="li" self="音乐">aaa.mp3</div>
	<div class="li" self="电影">bbb.mp4</div>
	<div class="li" self="书籍">《ccc》</div>
</div>
<style>
.li{
    display: block;
    line-height: 40px;
    width: 200px;
    padding-top: 40px;
    position: relative;
    background: yellowgreen;
    overflow: hidden;
    margin:10px 0;
}
.li::after{
	content: attr(self);
	position: absolute;
	top: 0;
	right: 0;
	text-align: center;
	width: 80px;
	background: yellow;	
	transform: translate(20px) rotate(45deg);
}
</style>
```

# img

```html
    <img    srcset="/uploads/1703/wolf_1400.jpg 1400w,
            /uploads/1703/wolf_700.jpg 700w,
            /uploads/1703/wolf_400.jpg 400w" 
            sizes="(min-width: 700px) 700px, 100vw"
            alt="Wolf Garden">
```

# 解决因出现滚动条而产生的页面抖动

```css
    body{
        padding-left:calc(100vw - 100%);
    }
```

# clamp

> 最小值，百分比，最大值

```css
.content{
	width:500px;
	.main{
		width:clamp(100px,50%,200px)//=》200px
	}
}
```

# CSS动效库

> ### particles.js和css-doodle

```javascript
import particlesJS from 'particles.js';
 
const config = { /* 你的配置对象 */ };
particlesJS("particles-js", config, () => {
  console.log("Particles.js config loaded");
});
```

    //main.js
    import 'css-doodle'

    <css-doodle>
      /* put your code here */
    </css-doodle>

# 文档片段

> DocumentFragment

```html
//可以理解为template容器，不会对Dom结构产生影响

const list = document.querySelector("#list");
const fruits = ["Apple", "Orange", "Banana", "Melon"];

const fragment = new DocumentFragment();

fruits.forEach((fruit) => {
  const li = document.createElement("li");
  li.textContent = fruit;
  fragment.appendChild(li);
});

list.appendChild(fragment);

```

# 层叠上下文

*   层叠等级：同一Dom层级比较
*   层叠顺序：背景 < (z-index<0) < block块级水平盒子 < float浮动盒子 < inline/inline-block水平盒子 < (z-index:0) < (z-index > 0)

# Canvas和SVG区别

|  | Canvas | SVG |
| --- | --- | --- |
| 可访问性 | 位图（伸缩会失真） | 矢量图 |
| 动画 | 性能好 | 性能一般 |
| 交互 | 复杂 | 简单 |
| 应用场景 | 3D渲染，高性能的图形和动画 | 地图和图表 |

# 原点辐射渐进过渡
> radial-gradient

```css
background: radial-gradient(closest-side, #3f87a6, #ebf8e1, #f69d3c)
```

| 参数 | 描述|
| --- | --- |
| closest-side | 短边中心点 |
| closest-corner | 近角中心点 |
| farthest-side | 长边中心点 |
| farthest-corner | 远角中心点 |

# outline
```css
outline: 3px solid green;
outline-offset: 2px;
```

>outline和border区别

* outline 不占据空间，绘制于元素内容周围。
* 根据规范，outline 通常是矩形，但也可以是非矩形的

# 遮罩或者裁切(mask)


# 相对选择器(has)
```css
h1:has(+ h2) {
  margin: 0 0 0.25rem 0;
}
```
# 参数选择器(is)
```css
:is(ol, ul, menu, dir) :is(ol, ul, menu, dir) :is(ul, menu, dir) {
  list-style-type: square;
}
```
### 14.网格布局(grid)
- grid-template-columns（列宽）、grid-template-rows（行高）；
- grid-auto-columns（默认列宽）、grid-auto-rows（默认行高）；
- fr 代表份数；
- span表示跨越 grid-column: start / span 列数;
- auto-fill(等宽，空白),auto-fit（最大等宽，无空白）；
- repeat(列数,值)；
- minmax(最小值,最大值)，auto随内容扩展；
- 填充方式（grid-auto-flow）：row（默认）、column、row-dense（优先行密集）、column-dense（优先列密集）；
- gap（间距）、row-gap（行间据）、column-gap（列间距）；
- 对齐方式同flex：justify-content、align-content、justify-items、align-items，值为start/center/end；
- 单个对齐方式：justify-self、align-self，值为start/center/end；
- 合并列（grid-column-start，grid-column-end）、合并行（grid-row-start，grid-row-end），简写为grid-column：start/end;grid-row：start/end;
- 自定义区域布局:容器grid-template-areas，子块grid-area
```css
.content{
    display:grid;
    grid-template-columns:repeat(10,1fr);
    grid-template-rows：2fr 1fr;
    grid-auto-rows：minmax(100px,auto);
    gap：20px 10px;
    row-gap：20px;
    column-gap：20px;
    justify-content:start;
    align-content:end;
    grid-column-start:1;
    grid-column-end:2;
    grid-column：1/2;
    grid-row-start:2;
    grid-row-end:3;
    grid-row:2/3;
    grid-template-areas:"A A A" "B B C" "B C C";
}
.item1{
    grid-area:A;
}
.item2{
    grid-area:B;
    justify-self:center;
}
.item3{
    grid-area:C;
    align-self:center;
}
```
# 独立站推荐

- [电子科技](https://godly.website/website/umbrel-975)
- [椒卷工作室](https://godly.website/website/sol-ace-513)