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
没有改变，因此可以严格对应到源文件以及行数，构建工具可选将@import的文件合并进来。按照css的规范草案，变量作用域为页面级，即一个页面上的所有css共享变量名，包括@import导入的，后出现的拥有高优先级。想要使用此功能，请用parseFile接口并适配第2个参数，具体请见下方[parseFile高级用法](https://github.com/army8735/more/wiki/document#parsefile高级用法)。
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
以变量名+()语法出现，方法可以在任意处调用。建议使用$格式声明方法名，以便易读。
```css
fn() {
  margin:0
}
$fn2($v) {
  padding:$v
}
body{fn();$fn2(1)}
```
```css
body{margin:0;padding:1}
```
单行注释
---
支持c风格的单行注释。
```c
//这是注释
```
parseFile高级用法
---
由于more独特的设计，@import的文件并未静态合并解析，而是按浏览器标准拆开，而诸如变量等作用域却是页面级共享，拆开的文件难以知晓是否同属于一个页面。

在忽略parseFile的第2个参数的时候，变量等作用域是顺序级，即使用一个变量时变量的声明需要在本文件任意处或者已被@import的文件中（包括递归）；被@import的文件中无法使用后面文件中才出现的变量等。

一般情况下这个问题可以忽略，影响不大。

如果需求按照严格css草案规范，作用域是页面级共享，被@import的文件也要使用后面文件中出现的变量等，请将入口css文件的parseFile的第2个参数传true：parseFile(File:String, true)。

它会在内部维护一个导入关系，页面引用的主css文件会分析所有@import的文件，然后将变量等作用域共享为页面级，当被@import的文件被解析时，优先使用这个已存在的作用域。

判断css是否是入口（即被文件link标签导入）的方法是查看request的refferrer，入口的refferrer是页面地址，被@import的是@import它的css，直接访问是空。