## HTML元素
HTML文档是由HTML元素定义的。  

HTML元素指的是从开始标签（start tag）到结束标签（end tag）的所有代码。  

| 开始标签 | 元素内容 | 结束标签 |
| ------------- | ------------- | ------------- |
| \<p\> | This is a paragraph | \</p\> |
| \<a href="default.htm"\> | This is a link | \</a\> |
| \<br /\> |  |  |

> 开始标签常被称为开放标签（opening tag），结束标签常称为闭合标签（closing tag）。

## HTML元素语法
* HTML元素以开始标签起始
* HTML元素以结束标签终止
* **元素的内容**是开始标签与结束标签之间的内容
* 某些HTML元素具有空内容（empty content）
* 空元素在开始标签中进行关闭（以开始标签的结束而结束）
* 大多数HTML元素可拥有属性

## 嵌套的HTML元素
大多数HTML元素可以嵌套（可以包含其他HTML元素）。
HTML文档由嵌套的HTML元素构成。

HTML文档实例：  
```html
<html>

<body>
<p>This is my first paragraph.</p>
</body>

</html>
```
上面的例子包含三个HTML元素，分别是\<p\>元素、\<body\>元素、\<html\>元素，分别定义了HTML文档中的一个段落、HTML文档的主体、整个HTML文档。

## Tips
* HTML标签对大小写不敏感：\<P\>等同于\<p\>。
* 没有内容的HTML元素被称为空元素，空元素是在开始标签中关闭的。

> \<br\>就是没有关闭标签的空元素（\<br\>标签定义换行），在开始标签中添加斜杠，比如\<br /\>，是关闭空元素的正确方法。