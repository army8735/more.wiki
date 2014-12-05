谨慎添加预编译功能，致力于css简洁性，防止为了功能过于繁杂或笨重的实现。不更改css本身规范，确保转换后代码执行一致，调试行数一致。
===
层级功能
---
支持选择器嵌套层级，简化书写，易于维护阅读。行数和样式严格保证不动以便对应调试。
```css
.outer {
  margin: 0;
  .inner {
    padding: 0;
  }
}
```
```css
.outer {
  margin: 0;
  }.outer .inner {
    padding: 0;
  }
 
```
变量
---
推荐使用$声明变量，也兼容less的@，原因是@作为关键字被css保护。在字符串中的字符串变量会忽略引号。值得注意的是，more提供config接口配置全文件可访问的全局变量。
```css
$a: 1;
@b: 'Verdana';
div {
  margin: $a;
  font-family: @b, "@b", "${b}";
}
```
```css
 
 
div {
  margin: 1;
  font-family: 'Verdana', "Verdana", "Verdana";
}
```
继承
---
可以多继承、层级继承，对选择器写法没有要求（空格不敏感），支持深继承（包括子选择器和伪对象等）。循环继承按出现顺序处理。值得注意的是，继承以顺序出现，且只继承到声明处为止已出现的样式部分，不会补齐后面再次声明的样式。@extend关键字为兼容less可省略，不推荐此写法。
```css
.father {
  margin:0;
  .inner { padding: 0; }
}
.child {
  @extend .father;
}
.child2 {
  @extend .father .inner;
}
```
```css
.father {
  margin:0;
  }.father .inner { padding: 0; }
 
.child {
  margin:0;
}
.child2 {
  padding: 0;
}
```
文件拆分
---
没有改变，因此可以严格对应到源文件以及行数，构建工具可选将@import的文件合并进来。按照css的规范草案，变量作用域为页面级，即一个页面上的所有css共享变量名，包括@import导入的，后出现的拥有高优先级。想要使用此功能，请用parseFile接口并适配第2个参数combo为true，具体请见下方[parseFile高级用法](https://github.com/army8735/more/wiki/document#parsefile高级用法)。
```css
@import "child.css";
```
```css
@import "child.css";
```
自动拆分字符串
---
此为兼容less的功能。
```css
div {
  font-family: ~"宋体, arail";
}
```
```css
div {
  font-family: "宋体", "arail";
}
```
方法/混入/代码块
---
以变量名紧跟()语法出现，方法可以在任意处调用。建议使用$格式声明方法名，以便易读。不像变量声明，方法声明只能在最外层，不能在`{}`里出现。
```css
fn() {
  margin:0
}
$fn2($v) {
  padding:$v
}
$fn3($v) {
  $v
}
body{fn();$fn2(1);$fn3(*background:#FFF);color:$fn3(#FFF)}
```
```css
body{margin:0;padding:1;*background:#FFF;color:#FFF}
```
函数的参数和变量一样，可以是纯值，也可以是复合类型，甚至是一整个样式。但不能只是样式名，也不能有选择器。

单行注释
---
支持c风格的单行注释。
```c
//这是注释
```
parseFile高级用法
---
由于more独特的设计，@import的文件并未静态合并解析，而是按浏览器标准拆开，而诸如变量等作用域却是页面级共享，拆开的文件难以知晓是否同属于一个页面。

在忽略parseFile的第2个参数的时候，变量等作用域是文件级，即使用一个变量时变量的声明需要在本文件任意处，其它文件的则访问不到。想要跨文件访问可以使用config方法来配置全局作用域的变量。

如果需求按照严格css规范，作用域是页面级共享，不同文件之间要相互访问变量，请将parseFile的第2个参数传true，它会静态合并所有@import进来的文件为一个。但这样其实也只保证了此css及关联的css共享变量，页面中多个无关的css还是做不到。

推荐使用config来配置，它更合理且不会冲突。

四则运算
---
无论变量声明，或者函数调用，还是css属性，都可以用四则运算。注意按照css规范，`+``-`法两边必须要有空格，`*``/`则不需要。
```css
$a:1;
$b:$a + 1px;
$c:$b * 50%;
$d:($c + 2pt);
a{margin:$a $b $c $d}
```
```css
a{margin:1 2px 3px 3pt}
```
运算支持单位，值得注意的是当两个参与运算的值的单位不同时，除非是百分号`%`，否则以后出现的为准。运算符支持重载和`()`优先级。