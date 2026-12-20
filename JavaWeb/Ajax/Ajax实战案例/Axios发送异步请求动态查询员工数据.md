### Axios实战必看，精髓都在代码的注释中

使用界面中的查询和清空按钮，来做到动态展示员工信息的效果：

![](G:\JavaWeb\asset\使用axios异步请求动态展示员工信息界面.png)

**代码演示：**

```html
<body>


  <!--     ------------网页内容------------      -->
  <!-- 顶部导航栏 -->
  <div id="navbar">
    <!-- 定义标题tlias智能学习辅助系统 -->
    <h1>tlias智能学习辅助系统</h1>
    <!-- 定义退出登录的超链接 -->
    <a href="#" id="navbarLink">退出登录</a>
  </div>

<!-- 表单搜索区域 -->
<div id="container">
 
    <!-- 使用form表单标签 -->
  <div id="form-search">
    
    <!-- action属性表示要把表单项的数据提交到哪个URL地址-->
   <!-- method属性表示当前表单数据提交的方式 1.get（请求量有大小限制） 2.post（请求量没有大小限制，同时更安全 -->
    <form action="/save" method="post">


      <!-- 用label标签对姓名进行包裹，让其和input标签中的id相匹配 -->
      <label for="name">姓名</label>
      <!-- input标签中的属性name表示表单项的名称，placeholder属性表示输入框中的文本提示 -->
      <input type="text" id="name" name="name"  v-model="searchForm.name" placeholder="请输入员工姓名" class="name">

      <!-- 用label标签对性别进行包裹，让其和select标签中的id相匹配 -->
      <label for="gender">性别</label>
        <!--使用v-model指令让Vue实例中的searchForm.gender与该下拉列表进行双向数据绑定-->
      <select name="gender" id="gender" v-model="searchForm.gender">
        <option value="">请选择</option>
        <option value="1">男</option>
        <option value="2">女</option>
      </select>

      <!-- 用label标签对性别进行包裹，让其和select标签中的id相匹配 -->
      <label for="position">职位</label>
      <!--假设此时我在页面的下拉列表中选择了"讲师"这个选项，select 标签的 value="2" 会被赋值给 searchForm.job；反之，如果 searchForm.job 的值被修改5，那么在页面中会自动选择 "咨询师" 选项，这体现了Vue应用实例中数据模型与表单项数据的同步操作。-->
      <select name="position" id="position" v-model="searchForm.job">
        <option value="">请选择</option>
        <option value="1">班主任</option>
        <option value="2">讲师</option>
        <option value="3">学工主管</option>
        <option value="4">教研主管</option>
        <option value="5">咨询师</option>
      </select>

      <!-- 定义清空和查询按钮，同时使用v-on指令来进行事件监听的绑定 -->
      <!-- search和clear方法需要被定义在Vue实例的method方法中 -->
      <input type="button" value="查询" v-on:click="search" class="submission">
      <input type="button" value="清空" v-on:click="clear" class="clear">

  

    </form>
  </div>


 

  <!-- 定义table标签表格 -->
  <table>
    <!-- 表头 -->
    <thead id="table-head">
      <!-- 行 -->
      <tr>
        <th>序号</th>
        <th>姓名</th>
        <th>性别</th>
        <th>头像</th>
        <th>职位</th>
        <th>入职日期</th>
        <th>最后操作时间</th>
        <th>操作</th>
      </tr>
    </thead>
    <!-- 表体 -->
    <tbody>

      <!-- 张三 -->
       <!-- 使用Vue中的v-for指令来复制多个tr标签 -->
      <tr v-for="(elem, index) in empList" :key="elem.id">
        
        <!-- 注意：下面的插值表达式要和上面表头的内容是一一对应 -->

        <!-- 使用index来作为序号，插值表达式中也是可以做算数运算的，因为index是从0索引开始的，所以加1得到序号1 -->
        <td>{{index + 1}}</td>
          
        <!-- 使用插值表达式来进行页面的渲染 -->
        <td>{{elem.name}}</td>
          
        <!-- 在插值表达式中，可以使用三元运算符来进行判断 -->
        <td>{{elem.gender == 1 ? '男' : '女'}}</td>
          
        <!-- 对于头像，我们要使用的是empList该数组索引上的那个对象的头像 -->
         <!-- 使用v-bind指令动态的为img标签中的src和alt属性值进行动态绑定 -->
        <td><img v-bind:src="elem.image" alt="elem.name"></td>
          
        <td>
          <span v-if="elem.job == 1">班主任</span>
          <span v-else-if="elem.job == 2">学工主管</span>
          <span v-else-if="elem.job == 3">教研主管</span>
          <span v-else-if="elem.job == 4">咨询师</span>
          <span v-else-if="elem.job == 5">讲师</span>
          <span v-else>其他</span>
        </td>
          
          <!-- 入职时间 -->
        <td>{{elem.entrydate}}</td>
          
          <!-- 最后操作时间 -->
        <td>{{elem.updatetime}}</td>
        <td style="color: rgb(234,182,108);">编辑&nbsp;&nbsp;删除</td>
      </tr>


    </tbody>
  </table>
</div>
    
  <!-- 定义页脚的版权和个人信息 -->
  <footer>
    <!-- &copy;实体字符代表版权符号 © -->
    <p>&copy; 2025 金顺冻品股份有限公司. 保留所有权利.</p>
    <p>联系方式: 2713774278@qq.com&nbsp;&nbsp;联系号码：13229212381</p>
  </footer>

  <!-- 引入axios的JS文件 -->
   <script src="https://unpkg.com/axios/dist/axios.min.js"></script>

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
          //因为返回的是一个JS对象，所以大括号里面要根据JS自定义对象的语法规则来进行编写（属性名：属性值，属性值除了可以是小数、整数、字符串，还可以是数组）
          
          empList: [],
        
          //定义数据模型，和表单项标签中的数据进行双向绑定
          searchForm:{
              name:'',
              gender:'',
              job:''
          }

        }
      },
      //定义methods方法，注意该方法与data方法是平级关系
      methods:{
          
        //当查询按钮被点击时，执行search方法
        search(){
            
      //使用axios发起异步请求操作，并在要请求的服务器的地址后附带请求参数（使用模板字符串来进行拼接）
      //这样服务端才能查询和筛选出相匹配的数据，并将结果返回到成功回调函数中的result变量
      axios.get(`https://web-server.itheima.net/emps/list?name=${this.searchForm.name}&gender=${this.searchForm.gender}&job=${this.searchForm.job}`).then((result) => {
            //result.data所得到的只是 .json格式的数据，而result.data.data才是我们真正想要的数据
            this.empList = result.data.data;
          })
          
        },

        //当清空按钮被点击时，执行clear方法
        clear(){
          //当表单项数据清空时，Vue应用实例中的数据模型也清空
          this.searchForm={name:'',gender:'',job:''};
          //当数据清空后，再次调用search方法重新展示员工信息
          this.search();
        }
      },
        
        //当Vue应用实例一旦挂载到页面后，Vue生命周期所对应的钩子方法mounted就会立即执行
        //注意：钩子方法与data方法、methods对象平级
      	mounted(){
        //执行methods方法中的search方法，发送异步请求操作，获取数据如此一来，就不会出现当刷新浏览器		页面时数据加载不出来的情况
        this.search();
      }

      

    }).mount("#container") //将Vue程序的应用实例挂载到HTML页面中table标签的DOM元素上
                        //让 Vue 实例所管理的数据和逻辑能够渲染到页面上
                      

              
      

  </script>


</body>
```

