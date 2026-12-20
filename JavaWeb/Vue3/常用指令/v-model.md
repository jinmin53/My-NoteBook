在 Vue 中，`v-model`指令主要用于**表单项标签中的数据**和 **Vue 应用实例中数据模型**的**双向绑定**，实现应用实例中数据模型的值与表单项数据**同步操作。**

语法：`v-model = " . . . . " `

 **解析：双引号里面需要你传递当前你想要`Vue`应用实例中的数据模型中的哪个变量（该变量必须在`data`方法中的`return`关键字大括号里面进行声明）和该表单项标签的数据进行双向绑定 。**

------

#### 代码演示（认真看啊，求你了）：

```html
<body>
    
    <div id="container">
       
  <!-- 表单搜索区域 -->
  <div id="form-search">
      
    <!-- 使用form表单标签 -->
    <!-- action属性表示要把表单项的数据提交到哪个URL地址

    	method属性表示当前表单数据提交的方式 :
    	1.get（请求量有大小限制） 
		2.post（请求量没有大小限制，同时更安全） -->
    <form action="/save" method="post">


      <!-- 用label标签对姓名进行包裹，让其和input标签中的id相匹配 -->
      <label for="name">姓名</label>
        
      <!-- input标签中的属性name表示表单项的名称，placeholder属性表示输入框中的文本提示 -->
       <!-- 让输入到表单标签input中的数据与searchForm对象中的属性值name进行双向绑定 -->
      <input type="text" id="name" name="name"  v-model="searchForm.name" placeholder="请输入员工姓名" class="name">




      <!-- 用label标签对性别进行包裹，让其和select标签中的id相匹配 -->
      <label for="gender">性别</label>
      <!--假设此时我在页面的下拉列表中选择了"男"这个选项，select 标签的 value="1" 会被赋值给 searchForm.job。反之，如果 searchForm.job 的值被修改2，那么在页面中会自动选择 "女" 选项。 -->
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

      <!-- 定义清空和查询按钮，value为按钮的名称 -->
      <input type="submit" value="查询">
      <input type="reset" value="清空">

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
            //注意：我们都知道return{}代表返回的是一个JS对象，所以大括号里面要根据JS自定义对象的语法规则来进行编写（属性名：属性值）
            //属性值除了可以是小数、整数、字符串，还可以是数组，甚至还可以是一个JS对象，没错，属性值还可以是一个JS对象
          //以下面的searchForm:{}为例，searchForm表示对象名，大括号{}里面书写的就是它的属性值，同时大括号里面的书写方式也是 属性名:属性值
             searchForm:{
                 //所有的属性值都定义为空串，防止代码运行时直接对表单项数据进行修改
              name:'',
              gender:'',
              job:''
          }
        }
      }

    }).mount("#container")//与HTML页面中id为container的标签进行绑定
        </script>
    </body>
```



**注意（你到底认真看了没，认真看了上面在看这里，不然你肯定看不懂的，相信我）：**在表单搜索区域中，我还定义了一个清空按钮，当这个清空按钮当按下时，只会重置表单项的**显示状态（如下图所示）**，但是它却并不会影响 Vue 数据模型中的值，这就违背了 **双向绑定** 这个概念，本来说好的是表单项数据和 Vue 数据模型的值同步操作，这下反而变成了表单数据没了，数据模型的值还搁那存着。这就代表在某些情况下，特别是使用`HTML`原生表单重置时，可能会出现显示与数据不同步的情况，那么要解决这个问题就要用到  **`v-on指令。`**

![](G:\JavaWeb\asset\表单项的重置状态.png)

