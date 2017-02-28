### 规范
具体规则：

1. html5 使用简单的 doctype 来启动标准模式
2. 无特殊说明，字符编码采用 utf-8
3. 根据html5规范，鼓励作者指定lang属性，来指出页面的语言，这样做会有助于语言合成工具来确定怎样发音，以及翻译工具决定使用的规则等
4. 无特殊需要，可通过 edge mode 来通知 IE 使用最新的兼容模式
5. 引入css和js时，无需指定type，因为text/css text/javascript为默认值
6. css在head引入，js除基础库等基础文件外在body结束标签之前引入
7. 缩进使用两个空格 
8. 标签名称和标签属性统一使用小写

建议的脚手架如下:
```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <meta lang="zh">
    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
    <meta name="renderer" content="webkit">
    <meta name="description" content="">
    <meta name="keyword" content="">
    <title>标题</title>
    <link rel="stylesheet" href="example.css">
  </head>
  <body>
      <script src="example.js"></script>
  </body>
</html>
```
另外属性还需注意:

1. 属性使用双引号
2. Boolean属性不需要声明取值属性，如：```<input type="checkbox" value="1" checked>```
3. 建议自定义属性以``` data- ```为前缀，便于阅读
4. 属性应该按照特定的顺序出现以保证易读性，而且一致的属性顺序可能提升 1.5% 的 gzip 压缩率，顺序建议：class id name data-* 其他，如：```<a class="" id="" data-name="" href="#">Link</a>```
5. 不要在自动闭合标签最后使用斜线，如：```<br> <hr>```
6. 多媒体退化，img标签使用alt属性，audio、video等在标签内部提供该浏览器不支持的文字说明，如：```<video> Your browser does not support the vidio tag. </video>```
7. html代码一般不会经过预处理，为了安全，尽量不要出现任何敏感信息的注释
