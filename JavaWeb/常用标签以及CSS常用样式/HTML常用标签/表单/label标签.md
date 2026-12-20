代码演示：

```html
<form action="/save" method="post">
    <!-- 使用label标签对姓名进行包裹 -->
    <label for="name">姓名：</label>
    <input type="text" id="name" name="name" placeholder="请输入姓名">
</form>
```

**label标签中的for属性的作用：**

当`for`属性的值和`input`标签中`id`属性的值相同时，两者就会进行绑定，那么这个绑定有什么作用呢？请看下面的示例：

![](G:\JavaWeb\asset\label标签的for属性绑定1.png)

![label标签的for属性绑定2](G:\JavaWeb\asset\label标签的for属性绑定2.png)

**拓展：除了`input`标签有`id`属性外，`select`标签也是有的，意味着`label`标签中的`for`属性也是可以对其进行绑定。**
