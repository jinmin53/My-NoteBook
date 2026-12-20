#### ==**在说this关键字之前请认真看下面的代码：**==

```java
public class GirlFriend{
    //成员变量age
    private int age;
    
    public void method(){
        //method方法中的age是局部变量
        int age = 10;
        System.out.println(age);
    }
}
```

根据上述代码，打印的结果是局部变量age所记录的值10，那为什么不是打印成员变量的age呢？这个就涉及到就近原则，打印语句输出的变量值，在局部变量和成员变量都是同名的情况下，谁离得近就打印谁，那如果我就只是想打印成员变量的话就要用this关键字，如**this.age** 始终表示的是**成员变量的age**。

**this关键字的作用：用于区分成员变量和局部变量。**

==**`this` 的含义**：在**非静态方法 / 构造方法**中，`this` 代表 **当前类的实例对象本身**。==