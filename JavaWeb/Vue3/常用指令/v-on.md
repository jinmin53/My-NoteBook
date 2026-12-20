**`v-on`** 指令的作用是为`HTML`标签来绑定事件监听，听到这个事件监听是不是很熟悉，没错，我们之前所学的是通过`querySelector` 等方法**手动获取 DOM 元素**，然后是再通过调用`addEventListenser`方法来进行绑定事件监听的。

#### 区别 （声明式 VS 命令式）：

**`v-on`** （`Vue指令`，属于声明式编程，直接在` HTML` 模板中通过指令绑定事件，无需手动获取 DOM 元素。）

**`addEventListener`**（原生 JS，属于命令式编程，**需要手动获取 DOM 元素**，再调用方法绑定事件。）

 

------

● 语法：

**1. 完整书写方式：`v-on : 事件名 = "方法名"`**

**2. 简写方式：`@事件名 = "方法名"`**

● 例如：

```html
<!-- v-on指令作用在button标签上，表示当前要对button标签进行事件监听，click则表示当前button按钮需要通过鼠标点击的方式来触发事件，当触发事件后，要执行handle这个方法，注意这里是方法，而不是函数了

注意：handle这个方法是要定义在Vue应用实例的methods方法中，该方法与data方法同级
-->
<button type="button" v-on:click="handle">点我</button>
<button type="button" @click="handle">再点我</button>
```



------

#### 下面是代码演示（==仔细看==）：

**（因为和`v-model` 指令那章的笔记相关，主要是使用`v-on`指令来解决表单项数据和`Vue`应用实例中数据模型，因`HTML`原生表单重置时，可能会出现显示与数据不同步的情况）**

```html
<body>
    
    <div id="container">
       
  <!-- 表单搜索区域 -->
  <div id="form-search">
   
    <form action="/save" method="post">


     
      <label for="name">姓名</label>
        
      <!-- 让输入到表单标签input中的数据与searchForm对象中的属性值name进行双向绑定 -->
      <input type="text" id="name" name="name"  v-model="searchForm.name" placeholder="请输入员工姓名" class="name">




      
      <label for="gender">性别</label>
        <!-- searchForm.gender与该select标签的表单项数据进行双向绑定 -->
 <!--假设此时我在页面的下拉列表中选择了"男"这个选项，select 标签的 value="1" 会被赋值给 searchForm.job。反之，如果 searchForm.job 的值被修改2，那么在页面中会自动选择 "女" 选项。-->
      <select name="gender" id="gender" v-model="searchForm.gender">
        <option value="">请选择</option>
        <option value="1">男</option>
        <option value="2">女</option>
      </select>

      
      <label for="position">职位</label>
        
        
     <!--假设此时我在页面的下拉列表中选择了"讲师"这个选项，select 标签的 value="2" 会被赋值给 searchForm.job。反之，如果 searchForm.job 的值被修改5，那么在页面中会自动选择 "咨询师" 选项，这体现了Vue应用实例中数据模型与表单项数据的同步操作。-->
      <select name="position" id="position" v-model="searchForm.job">
        <option value="">请选择</option>
        <option value="1">班主任</option>
        <option value="2">讲师</option>
        <option value="3">学工主管</option>
        <option value="4">教研主管</option>
        <option value="5">咨询师</option>
      </select>

      <!-- 定义清空和查询按钮，value为按钮的名称，同时使用v-on指令来进行事件监听的绑定 -->
      <input type="button" value="查询" v-on:click="search" >
      <input type="button" value="清空" @click="clear" >

    </form>
  </div>
        
        
        
        
  <!-- JS代码 -->
  <script type="module">
    //通过Vue3官方所提供的在线CDN地址来去导入Vue3模块（引入Vue3的JS文件）
    import { createApp } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js';
    //调用Vue3已经写好了的函数createApp，而createApp是可以用于创建应用实例的函数
    createApp({
      //在Vue程序的应用实例中书写data方法
      data() {
        //return关键字大括号里面，是我们想要定义的数据，同时要注意，return关键字返回的是一个JS对象
        return {
            
            //定义数据模型，和表单项标签中的数据进行双向绑定
            //注意：我们都知道return{}代表返回的是一个JS对象，所以大括号里面要根据JS自定义对象的语			  法规则来进行编写（属性名：属性值）
            //属性值除了可以是小数、整数、字符串，还可以是数组，甚至还可以是一个JS对象，没错，属性值             还可以是一个JS对象
          //以下面的searchForm:{}为例，searchForm表示对象名，大括号{}里面书写的就是它的属性值，同			时大括号里面的书写方式也是 属性名:属性值
             searchForm:{
                 //所有的属性值都定义为空串，防止代码运行时直接对表单项数据进行修改
              name:'',
              gender:'',
              job:''
          }
        }
      },
        
      //定义methods方法对象，注意（属性名:属性值）是对象的写法，该对象与data方法是平级关系
      methods:{
        //当查询按钮被点击时，执行methods这个对象中的search方法
        search(){
          //把结果打印到控制台
          //this代表Vue应用实例，searchForm代表的是Vue应用实例在data方法中所定义的一个JS对象
          //this.searchForm就强调的是当前Vue应用实例下的searchForm对象
          console.log(this.searchForm);
        },

        //当清空按钮被点击时，执行clear方法
        clear(){
          //因为表单数据和Vue应用实例的searchForm中的属性值是双向绑定的
          //所以只要为searchForm对象中的属性值都设为空串，就可以实现数据清空的效果
          //this.searchForm就强调的是当前Vue应用实例下的searchForm对象，等号的右边相当于就是把一个新的JS自定义对象赋值给searchForm。
          this.searchForm = {name:'',gender:'',job:''};
        }
      }

    }).mount("#container")//与HTML页面中id为container的标签进行绑定
        </script>
    </body>
```



![](G:\JavaWeb\asset\与data平级的methods方法.png)
