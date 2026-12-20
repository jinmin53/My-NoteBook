# `v-for`

- **作用：列表渲染，遍历容器（例如数组）的元素或者对象的属性。这个“列表渲染” 指的是`v-for` 指令会在其所作用的标签上生成多个相同的标签元素。**

- **语法（重点）：`<tr v-for="(item,index) in items" :key="item.id"> {{item}}</tr>`**

- 参数说明：

  - items ：表示要遍历的**数据源**（可以是数组、对象、数字等，这里通常是数组）

    

  - index ：表示当前要遍历数组的索引，从 0 开始；可以省略，省略 index 语法为：`v-for="item in items`

    

  - item ：表示当前循环到的**数组元素**（实际上是把循环到的数组元素赋值给名为`item`的这个变量，当然这个变量名是可以修改的，对变量的值进行修改也不会影响到原数组中的元素）

- key：

  - 作用：**给通过 `v-for` 循环所生成出来的每一个标签或者说每一个 DOM 元素都要绑定一个唯一的标识**，便于 Vue 进行列表项的正确排序和复用，**提升渲染性能。**
  - 推荐使用 id 作为 key（唯一），不推荐使用 index 作为 key（会变化，不对应）

![](G:\JavaWeb\asset\v-for指令的注意事项.png)

------

### 下面是代码示例==（很重要，建议从最底下看起）==：

```html
<body>
    <!-- 定义table标签表格 -->
  <table>
    <!-- 表头 -->
    <thead>
      <!-- 行 -->
      <tr>
        <th>序号</th>
        <th>姓名</th>
        <th>性别</th>
        <th>头像</th>
        <th>职位</th>
        <th>入职日期</th>
        <th>最后操作时间</th>
      </tr>
    </thead>
    <!-- 表体 -->
    <tbody>

       <!-- 使用Vue中的v-for指令来复制多个tr标签 -->
      <tr v-for="(elem, index) in empList" :key="elem.id">
        <!-- elem表示数组中的元素，实际上是接收数组元素的一个变量，要注意empList数组中存储的是对			 象，所以elem这个变量获取到的也只是个对象而已，还需要通过点.来去获取该对象中的属性值。

             index表示的是数组的索引，可以省略不写。

             empList表示的是当前我要遍历的数组。

             key的作用就是对每次循环所生成出来的tr标签或者说是tr的DOM元素，进行唯一标识的绑定  
			通常来说，我们会以对象中所提供的id来作为唯一标识的绑定。
		-->
        
        
        <!-- 注意：下面的插值表达式要和上面表头的内容是一一对应 -->

        <!-- 使用index来作为序号，插值表达式中也是可以做算数运算的，因为index是从0索引开始的，所以加1得到序号1 -->
        <td>{{index + 1}}</td>
        <!-- 使用插值表达式来进行页面的渲染 -->
        <td>{{elem.name}}</td>
        <!-- 在插值表达式中，还可以使用三元运算符来进行判断 -->
        <td>{{elem.gender == 1 ? '男' : '女'}}</td>
        <!-- 对于头像，我们要使用的是empList该数组索引上的那个对象的头像 -->
        <td><img src="{{elem.imagepath}}" alt="{{elem.name}}"></td>
        <!-- 职位 -->
        <td>{{elem.job}}</td>
        <!-- 入职时间 -->  
        <td>{{elem.entrydate}}</td>
        <!-- 最后操作时间 -->  
        <td>{{elem.updatetime}}</td>
        
      </tr>


    </tbody>
  </table>
    
    
    <!-- JS代码 -->
    <!-- 要想浏览器能区分"传统脚本"和"模块化脚本的区别"就要对typr属性值设为module，表示要浏览器以模块化的规则来对下面的脚本进行解析。 -->
  <script type="module">
      
    //通过Vue3官方所提供的在线CDN地址来去导入Vue3模块（引入Vue3的JS文件）
    import { createApp } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js';
      
    //调用Vue3已经写好了的函数createApp，而createApp是可以用于创建应用实例的函数
    createApp({
        
      //在Vue程序的应用实例中书写data方法
      data() {
          
        //return关键字大括号里面，是我们想要定义的数据，同时要注意，return关键字返回的是一个JS对象
        return {
            
      //因为返回的是一个JS对象，所以大括号里面要根据JS自定义对象的语法规则来进行编写（属性名：属性值）
      //要注意：属性值除了可以是小数、整数、字符串，还可以是数组
      empList: [
              
      //empList这个数组中的元素是JS对象，因为是JS对象，所以也要像return关键字那样用大括号把对象的内容括起来

            //第一个对象
            {
              //定义id
              id: 1,
              //定义姓名
              name: '张三',
              //定义性别
              gender:1,
              //定义头像的路径地址
              imagepath:"./img/头像.png",
              //定义职位
              job:1,
              //入职时间
              entrydate:'2023-06-09',
              //最后操作时间
              updatetime:'2023-06-09 9:01:20'
            },

            //第二个对象
            {
              //定义id
              id: 2,
              //定义姓名
              name: '李四',
              //定义性别
              gender:1,
              //定义头像的路径地址
              imagepath:"./img/头像.png",
              //定义职位
              job:1,
              //入职时间
              entrydate:'2023-06-09',
              //最后操作时间
              updatetime:'2023-06-09 9:01:20'
            }
            
          ]
        }
      }

    }).mount("table") //对Vue程序的应用实例绑定HTML页面中table标签的DOM元素
                      //也就是表示在table标签这个范围内可以使用Vue的相关语法

  </script>
    
    
</body>


```

### 运行结果：

![](G:\JavaWeb\asset\v-for实例代码的运行结果.png)

疑问：这里的头像似乎不能正常展示，这是因为我们把`{{elem.imagepath}}`和`{{elem.name}}`都定义在了img标签**里面，**说一个小小的细节，插值表达式**是不能定义在标签的里面的。要想解决这个问题，我们就要用到`Vue`中的`v-bind`指令。**

