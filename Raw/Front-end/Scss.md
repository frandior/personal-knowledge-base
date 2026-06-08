### 变量

> 默认值：!default可修改，width

```css
// variable.scss
$black: #000 !default;
$border-radius: 0.25rem !default;
$box-shadow: 0 0.5rem 1rem rgba($black, 0.15) !default;
$_color: blue; //私有变量，不能被引用
//引用
@use 'library' with (
  $black: #222,
  $border-radius: 0.1rem
);
code {
  border-radius: $border-radius;
  box-shadow: $box-shadow;
  color: $_color;//报错
}
```

> 作用域：!global修改全局变量

```css
//variable.scss
$variable1: global1;
$variable2：global2;
//引用
.content {
  $variable1: local;
  $variable2:global9 !global;
  value: $variable; //local
  val: $variable2;//global9
  
}

.sidebar {
  value: $variable; //global value
  val: $variable2; //global9
}
```
### 插值

> 一般使用#{$color},属性使用时$color

```css
@mixin inline-animation($duration) {
  $name: inline-#{unique-id()};
  @keyframes #{$name} {
    @content;
  }
  animation-name: $name;
  animation-duration: $duration;
  animation-iteration-count: infinite;
}
.pulse {
  @include inline-animation(2s) {
    from { background-color: yellow }
    to { background-color: red }
  }
}
```
### @use
>部分文件仅作为模块加载而不是自行编译的 Sass 文件以 _ 开头
```css
//_code.scss
@use code.scss
```
>加载成员
```css
// src/_corners.scss
$radius: 3px;
@mixin rounded {
  border-radius: $radius;
}
// style.scss
@use "src/corners";
.button {
  @include corners.rounded;
  padding: 5px + corners.$radius;
}
@use "src/corners" as c;
.button {
  @include c.rounded;
  padding: 5px + c.$radius;
}
@use "src/corners" as *;
.button {
  @include c.rounded;
  padding: 5px + $radius;
}
```
>配置模块
```css
@use 'opinionated' with ($black: #333);
```
### @forward
>添加前缀
```css
// src/_list.scss
@mixin reset {
  margin: 0;
  padding: 0;
  list-style: none;
}
//bootstrap.scss
@forward "src/list" as list-*;
// styles.scss
@use "bootstrap";
li {
  @include bootstrap.list-reset;
}
```
>控制可见性
```css
@forward "src/list" hide list-reset, $horizontal-list-gap;
```
>配置模块
```css
@forward 'library' with (
  $black: #222 !default,
  $border-radius: 0.1rem !default
)
```
### @use和@forward区别
> @forward写在@use前面

```css
//_b.scss
$color: yellow;
//_a.scss
@forword './b'
@use './b'
//index.scss
@use './a'
.box{
    color:a.$color;
}
```


| 名称 | @use | @forward |
| --- | --- | --- |
| 编译 | 引用编译 | 合并编译 |
| 效果 | 获取不到a.$color | 可以获取a.$color  |
| 控制成员 | 不可以 | 可以 |
| 添加前缀 | 不可以 | 可以 |
| 默认配置修改 | 可以 | 可以|

### @mixin 和 @include

> @mixin定义代码块，@include调用

```css
@mixin icon__bg($image, $x: 50%, $y: 50%) {
  text-indent: -99999em;
  overflow: hidden;
  text-align: left;
  background: {  //属性嵌套
    image: $image;
    repeat: no-repeat;
    position: $x $y;
  }
}
.mail-icon {
  @include icon__bg(url("/images/mail.svg"), 0);
}
```
### @content
> 接收样式

```css
$color: white;
@mixin colors($color: blue) {
  background-color: $color;  //blue
  border-color: $color; //blue
  @content; //white
}
.colors {
  @include colors { color: $color; }
```

### @extend
> 继承样式类

```css
.error:hover {
  background-color: #fee;
}
.error--serious {
  @extend .error;
  border-width: 3px;
}
```
> 调用占位符

```css
//使用 @extend 调用定义好的选择器占位符 %placeholder 有所限制，他不能在不同的 @media 中运行
@media screen {
    %demo1{border-radius:50%;}
    %demo2{background:red;}
}
a{
    @extend %demo1;
}
div{
    @extend %demo2;
}

```

### @function @return
> 方法 返回

```css
@function sum($numbers...) {
  $sum: 0;
  @each $number in $numbers {
    $sum: $sum + $number;
  }
  @return $sum;
}
.micro {
  width: sum(50px, 30px, 100px);
}
```

### @warn @error @debug
> 编译时输出信息

```css
    @warn "Property #{$property} must be either left or right.";
    @error "Property #{$property} must be either left or right.";
    @debug "Property #{$property} must be either left or right.";
```

### @if @else
> 编译时输出信息

```css
  @if $direction == up {
    border-bottom-color: $color;
  } @else if $direction == right {
    border-left-color: $color;
  } @else if $direction == down {
    border-top-color: $color;
  } @else if $direction == left {
    border-right-color: $color;
  } @else {
    @error "Unknown direction #{$direction}.";
  }
```

### @each
> 映射,数组和对象都可以

```css
//数组
$sizes: 40px, 50px, 80px;
@each $size in $sizes {
  .icon-#{$size} {
    font-size: $size;
    height: $size;
    width: $size;
  }
}
//对象
$icons: ("eye": "\f112", "start": "\f12e", "stop": "\f12f");
@each $name, $glyph in $icons {
  .icon-#{$name}:before {
    display: inline-block;
    font-family: "Icon Font";
    content: $glyph;
  }
}
```

### @for
> 向上或向下计数计数;to：小于;through：<=;

```css
@function cal($start:1,$end:4){
    @for $i from $start through $end {
      ul:nth-child(3n + #{$i}) {
        background-color: lighten(#036, $i * 5%);
      }
    }
}
```

### @while
> 持续执行直到条件满足

```css
@function cal($start:1,$end:4){
    @while $start > $end {
        $start: $start+1;
    }
    @return $start;
}
```
### @at-root
> 跳出嵌套 all（表示所有）, rule（表示常规）,  media（表示 media），support（表示 support ）

```css
@media print {
    .page {
        width: 800px;
        a {
            color: red;
            @at-root(without: media rule) {
                span { color: #00f }
            }
        }
    }
}
```