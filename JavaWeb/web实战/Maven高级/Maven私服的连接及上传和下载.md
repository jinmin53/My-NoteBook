![](G:\JavaWeb\asset\Maven私服的连接步骤（1）.png)

补充：我们自己定义的`jar`上传到私服的`release`还是`snapshot`仓库取决于你`jar`包的`Version`是`release`还是`snapshot`。

![](G:\JavaWeb\asset\Maven私服的连接步骤（2）.png)

![Maven私服的连接步骤（2）](G:\JavaWeb\asset\Maven私服的连接步骤（3）.png)

补充：因为私服的`snapshot`仓库默认是不让我们进行访问的，因为快照版本仓库的依赖是不安全、不稳定的，所以如果要访问则一定要在`settings.xml`中加上`<profile>`标签来`allow-snapshot`允许访问快照仓库。

![](G:\JavaWeb\asset\Maven私服的连接步骤（4）.png)