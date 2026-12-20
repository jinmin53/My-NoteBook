作用：`v-if`和`v-show` 这两个指令都是**用来控制元素的显示与隐藏的。**

`1.` `v-if`

**语法：`<span v-if="表达式"> 元素 <span>` 当表达式值为true时，显示元素，为false时，元素不显示。**

**场景：如果在运行时条件很少改变，使用`v-if`更合适，因为在初始渲染时就可以避免不必要的 DOM 创建。**

**原理（重点）：当表达式的值为`true`时，Vue 会将该元素渲染到 DOM 树中；当表达式的值为`false`时，Vue 则不会将该元素进行渲染到 DOM 树中，也就是说该元素对应的 HTML 标签及其所有子节点都不会存在于 DOM 结构中。**

其它：`v-if` 可以配合 `v-else-if / v-else`进行条件判断。

![](G:\JavaWeb\asset\v-if和v-else-if、v-else使用时的注意事项.png)

------

`2.` `v-show`

**语法：`<span v-show="表达式"> 元素 <span>` 当表达式值为true时，显示元素，为false时，元素不显示。**

**场景：适用于需要频繁切换元素显示状态的情况。**

**原理（重点）：`v-show` 的工作机制就是无论表达式的结果是 `true` 还是 `false`，元素都会被正常渲染到 DOM 树中，只是在渲染时会根据条件通过 CSS 的 `display` 属性来控制显示或隐藏，这些元素从视觉上消失，但它依然存在于 DOM 树中，占据着原来的空间。**

------

#### **下面是使用`v-if`指令的代码演示（一定要认真看）：**

```html
<!-- 使用v-if指令 -->
<body>
  <div>
    <!-- 当第一个判断，也就是 v-if 条件成立时后面的 v-else-if、v-else就不会在执行了
  所以当运行代码时，页面只有学生这个元素，被渲染到DOM树结构中的也只有学生这个元素以及它的HTML标签。-->
    <span v-if="idArr[0] == 1">学生</span>
      
    <!-- 当 v-if 条件不成立时会执行 v-else-if 指令 -->
    <span v-else-if="idArr[1] == 2">班主任</span>
      
    <span v-else-if="idArr[2] == 3">校长</span>
      
    <!-- 当所有条件都不成立才会执行 v-else，因此在 v-else中不需要写表达式 -->
    <span v-else>其他</span>
      
  </div>


  <!-- type属性值设置为module是为了让浏览器能够正确识别import导入语句 -->
  <script type="module">
    //使用Vue官方所提供的在线CDN地址来引入Vue3的JS文件，也就是Vue3模块
    import { createApp } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js';

    createApp({
      //在Vue程序的应用实例中声明data方法
      data() {
        //return关键字返回的是我们想要定义的数据
        return {
          //定义存储id的数组
          idArr: [1, 2, 3]
        }
      }

      //与HTML页面中的div标签的DOM元素进行绑定，那么在div标签的作用域内就可以使用Vue的相关语法
    }).mount('div');

  </script>

</body>
```

------



#### 接下来是使用`v-show`指令的代码演示：

```html
<body>
  <div>
    <!-- 那么下面的前两个v-show指令的表达式都成了，所以学工主管和教研主管两个元素都能正常显示 -->
    <span v-show="idArr[0] == 1">学工主管</span>
    <span v-show="idArr[1] == 2">教研主管</span>
      
    <!-- 下面这个v-show的表达式就不成立了，所以在页面中是不显示的，但是在DOM树中该元素依旧会被正常渲染到 DOM 树中，只是在渲染时会通过CSS的display属性来进行隐藏。 -->
    <span v-show="idArr[2] != 3">咨询师</span>
    
  </div>


  <!-- type属性值设置为module是为了让浏览器能够正确识别import导入语句 -->
  <script type="module">
    //使用Vue官方所提供的在线CDN地址来引入Vue3的JS文件，也就是Vue3模块
    import { createApp } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js';

    createApp({
      //在Vue程序的应用实例中声明data方法
      data() {
        //return关键字返回的是我们想要定义的数据
        return {
          //定义存储id的数组
          idArr: [1, 2, 3]
        }
      }

      //与HTML页面中的div标签的DOM元素进行绑定
    }).mount('div');

  </script>

</body>
```

通过使用浏览器的开发者工具来查看`v-show` 指令是否真的对表达式为false的元素，进行display属性的设置为none，把元素隐藏起来：

![](G:\JavaWeb\asset\使用开发者工具查看v-show指令的原理.png)

