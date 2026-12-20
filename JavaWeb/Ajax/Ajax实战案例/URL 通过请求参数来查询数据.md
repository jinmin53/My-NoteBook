### Axios实战必看笔记

话不多说，直接上图展示（你肯定能看懂）：

![](G:\JavaWeb\asset\没有加请求参数的URL所得到的数据.png)

**首先我们要知道，浏览器默认是get的请求方式，**而上图中是直接将  https://web-server.itheima.net/emps/list 这个网址输入到浏览器中直接访问所得到的数据。那么如果说我在该URL地址后加上问号`?` ，并在问号的后面添加上请求参数，例如：https://web-server.itheima.net/emps/list?id=2&name=一笑，此时向服务器发送带有请求参数的请求时，服务器端可以解析这些参数，然后根据参数内容进行对应的业务逻辑处理（比如数据筛选、条件查询等），最终返回与请求参数相匹配的结果。

因此当输入 https://web-server.itheima.net/emps/list?id=2&name=一笑 该URL地址时，会返回如下图的数据：

![](G:\JavaWeb\asset\附带请求参数的URL地址所访问得到的数据.png)

如上图所示：请求参数为 id=2和name=一笑，那么在访问该服务端的URL地址时，服务端会对原来的数据进行筛选、查询，最终把与请求参数相匹配的结果进行展示。