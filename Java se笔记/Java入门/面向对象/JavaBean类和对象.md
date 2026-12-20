在Java中我们通常会把**书写main方法的类叫做测试类**，而用于**描述一类抽象事物的类，我们称为JavaBean类**。**像我们在main方法中创建的对象Scanner、Random，这些都是Java已经帮我们写好的一些类**，我们只需要拿着**对象名.  **就能使用里面的成员方法。



下面深度解析什么是**JavaBean类**：

**Java作为面向对象编程的程序语言，所有东西都可以看作是对象，范围可以大到生活中常见的物品，小到可以是我们每一个人，例如一名学生，把他设计成一个JavaBean类，这个类里面有该学生的年龄、性别、姓名还有一些行为。**

```java
public class Student{
    //成员变量（代表属性）
    String name;
    int age;
    char gender;
    
    //成员方法（代表行为）
    public void action(){
        System.out.println("上学");
    }
    
    public void sleep(){
        System.out.println("睡觉");
    }
}
```

备注：设计JavaBean类需要注意，类名最好**根据大驼峰命名**，成员变量的完整格式是： 修饰符 数据类型 变量名 = 初始化值 。当我们不对成员变量进行赋值时，会有默认值（各数据类型的默认值是多少，请参考 "数组定义格式中的备注"），在有了学生这个类之后，我肯定是要去用这个类里面的行为或者变量啊，这个时候我们就需要去测试类也就是main方法中创建这个类的对象。

```java
public class Test{
    public static void main (String[] args){
        //创建学生这个类的对象
        Student s = new Student();
        //通过对象名.成员变量 访问成员变量
        s.name = "张三";
        //通过对象名.成员方法 访问成员行为
        s.sleep();
    }
}
```



------

**注意：一个Java文件中可以有多个class类，但是只能有一个类被public所修饰，被public所修饰的类名必须和Java文件的文件名保持一致**，如下面代码示例：

```java
package com.example.demo;

// 文件名：Person.java
public class Person { // ✅ 类名与文件名一致
    String name;
}

class Address { // 同一个文件中可以有其他类，但不能是 public 所修饰
    String city;
}
```

