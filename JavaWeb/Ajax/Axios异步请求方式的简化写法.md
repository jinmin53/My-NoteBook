### Axios请求方式别名

为了方便起见，Axios已经为所有支持的请求方法提供了别名。

##### 1. GET 请求：`axios.get(url[, config])`

##### 2. POST 请求：`axios.post(url[, data[, config]])`

详细说明：

- `url` 是第一个参数，没有被方括号包裹，**必须传入**（它表示要请求的服务器地址）。
- `data` 被 `[ ]` 包裹，表示**可选参数**：当需要向服务器发送数据时（比如提交表单、新增信息），就传入这个参数；如果不需要发送数据，可以省略。
- `config` 也被 `[ ]` 包裹，同样是**可选参数**：它是一个配置对象（比如设置请求头、超时时间等），如果不需要额外配置，就可以省略。
- 上述格式中`[]`（方括号）是**参数可选的标记**，表示括号内的参数不是必须的，根据实际需求决定是否传入。

![](G:\JavaWeb\asset\Axios请求方式别名.png)

代码演示：

```html
<body>

  <!-- 定义get方式的异步请求按钮 -->
  <input type="button" value="get方式请求按钮" id="getButton">
  <input type="button" value="post方式请求按钮" id="postButton">

  <!-- 通过Axios在线的CDN地址来引入axios的JS文件 -->
  <script src="https://unpkg.com/axios/dist/axios.min.js"></script>

  <script>
    //获取DOM对象来绑定事件监听
    //当点击了get方式请求按钮，就要使用axios来向服务端发送异步请求的操作
    document.querySelector('#getButton').addEventListener('click', function () {
        
      // 只传递了url  
      axios.get("https:mock.apifox.cn/m1/3083103-0-default/emps/list").then((result) => {
        //成功回调函数
        console.log(result.data);
      }).catch((error) => {
        //失败回调函数
        console.log("请求失败");
      });
    })

      //当点击了post方式请求按钮，就要使用axios来向服务端发送异步请求的操作
    document.querySelector('#postButton').addEventListener('click', function () {
    
      // 传了url和data，省略了config
      axios.post("https://mock.apifox.cn/m1/3083103-0-default/emps/update",{name:"张三"}).then((result) => {
        //成功回调函数
        console.log(result.data);
      }).catch((error) => {
        //失败回调函数
        console.log("请求失败");
      });
    })

  </script>

</body>
```

