![下拉列表标签和文本域标签](G:\JavaWeb\asset\下拉列表标签和文本域标签.png)

**代码演示（一定要耐心观看）：**

```html
<body>
  <!-- 定义表单标签
   action属性：表单数据要提交的URL地址
   method属性：表单数据的提交方式
        方式1：get（当不进行method属性设置时，默认使用get）
        方式2：post   
   -->
   
   <form action="/save" method="post">
   
    <!-- 注意：表单项要想能够正常采集数据，就必须得设置name属性，表示当前该表单项的名字。 
    ------------------------------------------------------------------------------
         定义表单项标签，placeholder属性的作用是在用户输入内容之前，在输入框中显示一段灰色的提示文	
         字，在输入框中输入内容时，提示文字会自动消失。-->
     姓名：<input type="text" name="name" placeholder="请输入姓名" >
     年龄：<input type="text" name="age">
     密码：<input type="password" name="password" placeholder="请输入您的密码">  

     <!--------------------------------------------------------------------------
	因为type的属性值是radio，所以性别中的表单项名字要一样，不然就会出现选男的同时，女的选项也可以选上这里的value表示的是表单数据提交之后，把value的值(1或者2)赋值给表单项名称gender -->
     性别：<label><input type="radio" name="gender" value="1">男</label>
          <label><input type="radio" name="gender" value="2">女</label>
       

     <!-- type属性选择checkbox（复选框）
       当选择对应的爱好时，所对应的value表示的是表单数据提交之后，会把value的值赋值给表单项名称hobby -->
     爱好：<label><input type="checkbox" name="hobby" value="Java">Java</label>
          <label><input type="checkbox" name="hobby" value="Game">Game</label>
          <label><input type="checkbox" name="hobby" value="Sing">Sing</label>
          
    
      <!-- 当文件上传之后，会把文件的内容赋值给表单项名称file -->
    文件上传：<input type="file" name="file">  
          
    日期：<input type="date" name="date">

    时间：<input type="time" name="time">

    日期时间：<input type="datetime-local" name="datetime-local">

    <!-- 格式很难记我知道，但这是咬咬牙的事
     通过下拉列表选择其中一个选项，并把该选项所对应的value值赋值给表单项名称degree -->
    学历：<select name="degree">
          <option value="">----------请选择----------</option>
          <option value="1">初中</option>
          <option value="2">高中</option>
          <option value="3">中专</option>
          <option value="4">大专</option>
          <option value="5">本科</option>
          <option value="6">硕士</option>
          <option value="7">博士</option>
    </select>
    
    <!-- cols属性表示的是该文本域一行最多能输入多少个字符，rows表示该文本域的行数 -->
    <!-- 输入文本并提交表单数据之后，会把文本域的内容赋值给表单项名称description -->
    文本域：<br>
    <textarea name="description" cols="30" rows="5"></textarea>
    

    <!-- 下面的value的值代表的是按钮的名称 -->
    <!-- 表单数据提交按钮 -->
    <input type="submit" value="提交">
    <!-- 表单数据重置按钮 -->
     <input type="reset" value="重置">
    <!-- 需要配合JavaScript使用的按钮 -->
     <input type="button" value="按钮">

    <!-- 这里的hidden隐藏域在实际运行中是不显示的，表单数据在提交之后会把value的值赋值给
		 表单项名称uid -->
    <input type="hidden" name="uid" value="1">
   </form>
  
</body>
```

**运行效果：**

![](G:\JavaWeb\asset\input等标签在网页的实际表现.png)

==**备注：**==

![](G:\JavaWeb\asset\label标签的注意事项1.png)

![label标签的注意事项2](G:\JavaWeb\asset\label标签的注意事项2.png)
