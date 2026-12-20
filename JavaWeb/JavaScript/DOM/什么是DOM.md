DOM

1、概念：DOM全称叫做 Document Object Model（文档对象模型）。**是JS提供的并且是专门用来操作网页内容。**

**2、作用：**在DOM中它实际是把HTML页面，也就是把HTML文档及HTML文档里的所有的标签都封装成一个又一个的 JS 对象。==**采用面向对象的方式来操作HTML页面中所有的元素。**==



![](G:\JavaWeb\asset\DOM封装对象.png)

**我们以上面这幅图的解析为例，来解释一下下面的代码：首先对整个HTML文档来说会被封装成Document的对象，也就是文档对象，然后对于html标签会封装成Element的对象，因为html是整个HTML页面的骨架，因此它是根元素，按照剩余标签的嵌套关系，也都会被封装成Element的对象，而对于标签中的属性则是封装成Attribute的对象，像标题及超链接的文本展示都会被封装成Text的对象。最终按照层级关系，连起来就成了DOM树。**



![](G:\JavaWeb\asset\DOM树.png)

**DOM树的作用：DOM 树把 HTML 标签、文本、属性都转化为 “对象节点”，并通过层级关系组织起来。JavaScript 可借助 `querySelectorAll`、`querySelector` 等方法，从 DOM 树中快速找到目标元素（比如某个按钮、标题）。**

- `document` 对象是整个 HTML 文档的根节点，代表了整个 DOM 树的入口点。
- 所有其他元素都是 `document` 的子节点或后代节点。



![](G:\JavaWeb\asset\DOM能干什么.png)
