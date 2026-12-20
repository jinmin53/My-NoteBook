#### **`1.v-bind`** 是 Vue 中用于==**动态绑定 HTML 标签中的属性**==的指令，它可以**将我们在 Vue 应用实例中所定义的数据（如`data` 中的属性）与 DOM 元素的属性值关联起来，**实现 “数据驱动属性” 的效果。

#### ==**`2.v-bind`** 解决了插值表达式不能在标签内使用的问题。==

------

#### 语法：`v-bind:属性名="数据"`，可简写为 `:属性名="数据"`

![](G:\JavaWeb\asset\v-bind指令介绍.png)

**下面是代码示例 `1`：**

```html
<body>
	<!-- 完整写法，动态的为img标签中的src属性名来绑定一个属性值-->
	<img v-bind:src="imagePath" />

	<!-- 简写 -->
	<img :src="imagePath" />
    
    <!-- JS代码 -->
	<script type="module">
    	import { createApp } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js';
    	createApp({
		   data() {
  			return {
             // 图片地址会动态绑定到 src 属性
    		imagePath: "https://picsum.photos/200/300"  
  			   }
			}
    	}).mount('img');

</script>
</body>

```

![](G:\JavaWeb\asset\v-bind指令的注意点.png)



**下面是代码示例 `2`：**

```html
<body>
	<!-- 绑定 class 属性 -->
	<div v-bind:class="boxClass"></div>
    
    <!-- JS代码 -->
	<script type="module">
    	import { createApp } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js';
    	createApp({
        	data() {
  				return {
                 // 动态类名
   				 boxClass: "active",  
 			}
		}
    }).mount('div');
    
</script>
</body>    
```



