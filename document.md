谨慎添加预编译功能，致力于css简洁性，防止为了功能过于繁杂或笨重的实现。
不更改css本身规范，确保转换后代码执行一致，调试行数一致。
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
推荐使用$声明变量，也兼容less的@，原因是@作为关键字被css保护。在字符串中的字符串变量会忽略引号。值得注意的是，more的变量为局部变量，只可在本文件及子文件中访问。如果想要全文件可访问的全局变量，请使用静态方法进行配置。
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
可以多继承、层级继承，对选择器写法没有要求（空格不敏感），支持深继承（包括子选择器和伪对象等）。循环继承按出现顺序处理。@extend关键字为兼容less可省略，不推荐此写法。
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
没有改变，因此可以严格对应到源文件以及行数，构建工具可选将@import的文件合并进来。特别注意的是，子文件可访问父文件的变量和继承，反之不可。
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
$fn2($v) {
  padding:$v
}
body{margin:0;padding:1}
```
单行注释
---
支持c风格的单行注释。
```c
//这是注释
```