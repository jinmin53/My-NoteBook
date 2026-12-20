使用Axios来向服务端来发送异步请求的基础代码演示：

```html
<body>

  <!-- 定义get方式的异步请求按钮 -->
  <input type="button" value="get方式请求按钮" id="getButton">
  <!-- 定义post方式的异步请求按钮 -->
  <input type="button" value="post方式请求按钮" id="postButton">

  <!-- 通过Axios在线的CDN地址来引入axios的JS文件 -->
  <script src="https://unpkg.com/axios/dist/axios.min.js"></script>

  <script>
      
    //获取id为getButton的input标签的DOM对象来绑定事件监听
    document.querySelector('#getButton').addEventListener('click', function () {
      //当点击了get方式请求按钮，就要使用axios来向服务端发送异步请求的操作
      axios({

        method: "get", //请求方式
        url: "https:mock.apifox.cn/m1/3083103-0-default/emps/list" //要请求的服务器的地址

      }).then((result) => {
       //要请求的服务端执行完后返回前端程序执行回调函数，服务端所响应的结果由result变量来进行接收。
       //因为result会包含服务端所返回来的所有信息，有一些信息我们是用不上的，所以我们只取其中有用的信息来输出到控制台。
       //将结果输出到浏览器的控制台。
        console.log(result.data);

      }).catch((error) => {
        //当向服务端请求失败时所要执行的函数
        alert("请求失败");
      });
    })

    document.querySelector('#postButton').addEventListener('click', function () {
      //当点击了post方式请求按钮，就要使用axios来向服务端发送异步请求的操作
      axios({

        method: "post", //请求方式
          
        url: "https://mock.apifox.cn/m1/3083103-0-default/emps/update", //要请求的服务器的地址
          
         //当请求方式为post时，我可以定义请求体中的内容，并一起提交到服务端
         //下面是使用字符串格式来定义请求体的数据，可以这样写，但不推荐 
         data:"id=1"  //建议使用对象格式写法 data:{ id : 1 }
          			   //拓展：数组格式写法 data: [1, 2, 3]


      }).then((result) => { //成功回调函数
        //将结果输出到浏览器的控制台
        console.log(result.data);

      }).catch((error) => { //失败回调函数
        //将结果输出到浏览器的控制台
        alert("请求失败");

      });

    })

  </script>

</body>
```

