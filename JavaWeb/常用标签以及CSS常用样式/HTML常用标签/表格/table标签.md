![](G:\JavaWeb\asset\表格标签.png)

代码演示：

```html
<style>
    table{
      /* 表格单元格中相邻的边框会被合并成一个整体 */
      border-collapse: collapse;
      width: 100%;
    }
    th,td{
      text-align: center;
      font-size: 20px;
    }
  </style>

<body>
  <!-- 定义表格标签table -->
   <table>
    <!-- 定义表头 -->
    <thead>
      <tr>
        <th>姓名</th>
        <th>年龄</th>
        <th>职位</th>
        <th>手机号码</th>
      </tr>
    </thead>
    <!-- 定义表格内容 -->
     <tbody>
         <!-- 第一行 -->
      <tr>
        <td>梁颂铧</td>
        <td>19</td>
        <td>护士</td>
        <td>1587378125</td>
      </tr>
         
         <!-- 第二行 -->
      <tr>
        <td>容舒淇</td>
        <td>19</td>
        <td>coser</td>
        <td>1387178125</td>
      </tr>
         
         <!-- 第三行 -->
      <tr>
        <td>李志悦</td>
        <td>19</td>
        <td>数学老师</td>
        <td>1859071125</td>
      </tr>
         
     </tbody>

   </table>
  
</body>
```

**运行效果：**

![](G:\JavaWeb\asset\table标签的页面演示.png)

**上述代码的理解：和理解表单标签一样，table标签也可以为一个容器，**表示我当前想要定义一个表格，那么表格里面肯定要有表头以及表头单元格，所以==**包含关系就是table(表格) > thead(表头)> tr(行) > th(表头单元格)**== 当表头定义完后，就是定义表格的内容，==**包含关系是 table(表格)>tbody(表格主体)>tr(行)>td(普通单元格)**==，**`th`和`td`两个的区别就是th所表示出来的字体会加黑加粗显示，而td则是普通文字样式。** 

