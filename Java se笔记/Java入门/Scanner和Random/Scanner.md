![](G:\Java se笔记\assets\Scanner.png)

#### **键盘录入的第一套体系：**

接收整数的nextInt()、接收小数的nextDouble、接收字符串的next()，在遇到空格、制表符和回车这几个符号时就会停止接收数据，符号后面的数据就不会在接收了，例如下面的代码演示：

```java
   Scanner sc = new Scanner(System.in);

        System.out.println("请输入第一个整数");
        //键盘录入
        int i1 = sc.nextInt();
        System.out.println(i1);
        

        System.out.println("请输入第二个整数");
        //键盘录入
        int i2 = sc.nextInt();
        System.out.println(i2);
```

假设程序一开始运行时，我录入的是123 123，此时的变量 i1只会接收空格前的123，而空格后面123会停留在内存中赋值给下一个要键盘录入的变量 i2，这也导致了我还没有输入第二个整数程序就结束了。



#### **键盘录入的第二套体系：**

接收一整行文本的nextLine()，它可以做到接收空格和制表符，只有遇到回车才会停止接收数据。

==**备注：键盘录入的第一套体系不要和第二套混用，因为很可能会导致数据接收的不正确。**==