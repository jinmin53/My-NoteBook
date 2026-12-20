**因为在DOM中，HTML文档及其里面的内容都是看作对象，所以对HTML页面内容进行修改，第一步就要先通过方法来获取HTML元素的DOM对象，下面是两种获取DOM对象的方法：**

![](G:\JavaWeb\asset\获取DOM对象（定位到要操作的那个对象）.png)

==备注：伪数组和常见的数组一样的地方就是，大家都有长度、索引，可以通过索引来获取元素，不同的地方就是伪数组不像常见的数组那样提供操作数组的方法。==

下面是通过**`document.querySelector()`**方法来获取DOM的对象的代码演示：

```html
<body>

  <h1>这是第一个test</h1>
  <h1 id="one">这是第二个test</h1>

  <script>
    //（假设括号里我写的不是'#one'而是'h1'，这个时候就是获取匹配到的第一个h1标签，所以匹配到的是<h1>这是第一个test</h1>，而不是<h1 id="one">这是第二个test</h1>）
      
    //通过document.querySelector来找到id为one的DOM对象。  
    // （这一步是先定位到要操作的对象）
     let a = document.querySelector('#one');

    //调用该对象里面的方法innerHTML，并对原来标题的内容进行修改
    a.innerHTML = "修改后的test";

  </script>

</body>
```



下面是通过**`document.querySelectorAll()`**方法来获取DOM的对象的代码演示：

```html
<body>

  <h1>test1</h1>
  <h1>test2</h1>

  <script>
    
    //通过document.querySelectorAll来找到HTML页面中所有标签为h1的DOM元素的对象
    // （这一步是先定位到要操作的对象）
     let a = document.querySelectorAll('h1');

    //注意：querySelectorAll方法返回的是一个伪数组，里面存储的全是h1标签的DOM对象
    //所以要使用索引来获取其中的h1对象，因为该代码中只有两个h1标签，所以只有0和1索引上是有DOM对象的
    //调用该对象里面的方法，并对原来标题的内容进行修改
    a[0].innerHTML = "修改后的test1";
    a[1].innerHTML = "修改后的test2";

  </script>

</body>
```

