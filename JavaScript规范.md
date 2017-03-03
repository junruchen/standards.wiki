### 规范
**编码**

使用utf-8编码

**严格模式**

强制采用严格模式，可以是代码更加健壮，在js头部声明严格模式，```'use strict';```

**空格与缩进**
* 使用两个空格缩进；
* 左边大括号前加一个空格，控制语句[if while]的左边小括号前加一个空格；
* 二元运算符两侧必须有空格，一元运算符无空格，等号前后有空格；如：
```
function () {
  var arr;
  var a = !arr.length;
  a++;
}

if () {
  var isRight = result === 0 ? false : true;
}

```
* 文件末尾有一个空行；
* key和value之间有一个空格，如：
```
{
  name: Junru
}
```
* 在使用长方法链时进行缩进，. 表示方法调用而不是新语句，如：
```
$('#items')
  .find('.selected')
    .highlight()
    .end()
  .find('.open')
    .updateCount();
```
* 在块末和新语句前插入空行

**块**
* 使用大括号包含所有的块[即使if只有一个语句]；
* else与if的闭合花括号在同一行

**逗号**
不使用额外的`行末`逗号，如：
```
{
  name: Junru,
  age: 22
}
```
**分号**
语句末尾，函数末尾都加上分号，以防止被当成一个合并
```
(function () {
  var name = 'Skywalker';
  return name;
})();
```
**对象**
* 使用字面量创建对象；
* 不使用保留字作为键名[IE8下不能正常工作]，可使用同义字替换；

**数组**
* 使用字面量创建数组，如`var items = [];`；
* 添加元素使用push，拷贝数组使用slice；
* 使用 Array#slice 将类数组对象转换成数组
```
function trigger() {
  var args = Array.prototype.slice.call(arguments);
  ...
}
```
**字符串**
* 使用单引号，如`var name = 'Junru'`;
* 程序化生成的字符串使用 Array#join 连接而不是使用连接符，如：
```
function inbox(messages) {
  items = [];

  for (i = 0; i < length; i++) {
    items[i] = '<li>' + messages[i].message + '</li>';
  }

  return '<ul>' + items.join('') + '</ul>';
}
```
**函数**
* 不要再非函数块［if while］中声明函数，如果需要，可以把函数赋给变量，如：`var test = function(){}`;
* 函数的参数最好不要超过三个，参数不要使用arguments命名。
**属性**
* 使用 . 访问属性，使用[]访问变量属性，如：
```
var luke = {
  jedi: true,
  age: 28
};

function getProp(prop) {
  return luke[prop];
}

var isJedi = getProp('jedi');
var age = luke.age;
```