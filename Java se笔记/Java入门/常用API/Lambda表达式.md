![](G:\Java se笔记\assets\Lambda表达式.png)

![](G:\Java se笔记\assets\Lambda表达式的省略写法.png)

对上面的`Arrays.sort`中的方法体采用`Lambda`的省略写法可以写成`Arrays.sort(arr, (o1, o2) -> o1 - o2);`

**但是这种方式我个人觉得在实际开发中代码的阅读性太差了，这种省略写法知道就好。**