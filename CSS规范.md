### 规范
#### 具体规则：

1. 缩进使用两个空格
2. 每一个声明的左花括号前加一个空格，右花括号单独成行
3. 每条声明语句的 : 后加一个空格，且声明语句最后以分号结尾，不可省略不写

建议如下:
```
.btn {
  color: red;
}
```
#### 另外选择器还需注意:

1、多个选择器时，将单个选择器放置在单独一行，如：
```
.selector,
.selector-secondary {
  padding-left: 15px;
}
```
2、 为选择器中的属性加双引号，如：
```
input[type="radio"]{
  padding-left: 15px;
}
```
3、选择器的层级不要超过5级

4、属性的顺序按照一定规则:
* 定位（position、left、right、top、bottom、z-index）
* 盒子模型（display、float、width、height、margin、padding、border、border-radius）
* 排印（font、color、background、line-height、text-align）

如：
```
.mod-example {
  /* 定位 */
  position: absolute;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 100;

  /* 盒模型 */
  display: block;
  float: right;
  width: 100px;
  height: 100px;
  margin: 15px auto;
  padding: 10px 15px;
  border: 1px solid #ccc;

  /* 排印 */
  font: normal 13px "Helvetica Neue", sans-serif;
  line-height: 1.5;
  color: #333;
  background-color: #f5f5f5;
  text-align: center;
}
```
5、 简写属性[如 background font]，要么选择使用简写，要么显示声明所有的值，如：
```
.btn {
  background-color: red;
  background-clip: content;
}
```
6、省略 0 后面的单位，颜色十六进制使用小写字母，且优先使用颜色的十六进制表示法
7、对于小数，省略小数点前面的0，如：
```
.btn {
  padding-left: .5rem;
}
```
8、url不使用双引号[属性值，属性选择器使用双引号]，如：
```
.btn {
  background-image: url(image.png);
}
```
9、自定义font-family，使用业务名称作为前缀，如淘宝的爱逛街
```
@font-face {
  /* 爱逛街业务自定义字体 */
  font-family: guang-iconfont; 
  src: url(//at.alicdn.com/t/font_1426561436_1444216.eot);
}
```
10、媒体查询可以遵循以下规则：
* 将媒体查询放在尽可能相关规则的附近，不要放在文档底部，否则容易被后来维护的人遗忘[代码量较少时]
* 媒体查询针对每一个种屏幕（大、中、小）的分别单独组织为一个文件[代码量较多时]
```
/* 代码量较少时 */
.element { 
}
.element-selected { 
}

@media (min-width: 480px) {
  .element {
  }
  .element-selected {
  }
}

/* 拆成单独文件 */

/* base.css */
.element {
}
.element-selected {
}
/* base-media-small.css */
@media (min-width: 480px) {
  .element {
  }
  .element-selected {
  }
}
```
11、注释：
* 代码注释，用来解释代码的用途，便于维护，如：
```
/* Wrapping element for .modal-title and .modal-close */
.modal-header {
}
```
* 文本注释，用来说明文件的作用，一般放在文件顶部，如：
```
/**
 * 这个文件的作用是什么
 */
body {
  color: red;
}
```
12、命名规范，小写字母和连字符，如：
```
.mod-example {
  padding-left: 15px;
}
```
13、需要在 javascript 中使用的类名以 J_ 开头，接“大驼峰”命名，并且这类的 class 不能出现在 CSS 文件中，如：
```
<div class="J_ExampleClass">Just a Example</div>
```