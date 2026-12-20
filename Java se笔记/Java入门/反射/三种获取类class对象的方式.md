![](G:\Java se笔记\assets\反射的三种获取方式.png)

# 一、三个阶段

这是 Java 类从无到有的真实流程，**全程分 3 步，只有加载阶段才会生成内存中的 Class 对象**：

1. 源代码阶段硬盘上操作：`.java`源文件 → 用`javac`编译 → 生成`.class`字节码文件。

   ✅ 特点：全部在硬盘，没有加载到内存，内存中不存在任何 Class 对象。

2. 类加载阶段`JVM` 操作：把硬盘上的`.class`文件，加载到 JVM 内存中 → 自动生成一个唯一的 Class 字节码对象。

   ✅ 特点：Class 对象只在这个阶段诞生，是反射的核心。

3. 运行阶段程序运行：通过`new`关键字 → 在堆内存中创建类的实例对象。

   ✅ 特点：必须先有 Class 对象，才能创建实例对象。

------

# 二、三种获取 Class 对象的方式 → 精准对应这三个阶段

核心结论：

**Class 对象只在「加载阶段」存在于内存**，三种方式最终拿到的都是这同一个对象；

区别是：**每种方式的「使用前提」，严格对应三个阶段的程序状态**！

|       获取 Class 对象的方式       |                 对应阶段                  |                    核心原理（精准纠正版）                    |
| :-------------------------------: | :---------------------------------------: | :----------------------------------------------------------: |
|     `Class.forName("全类名")`     | **源代码阶段 → 加载阶段（主动触发加载）** | 它可以**主动把硬盘上的.class 文件加载到内存**，并生成 Class 对象。✅ 前提：只需要硬盘上有字节码文件（源代码阶段产物），就能触发加载。 |
| `类名.class`（如`Student.class`） |              **类加载阶段**               | 前提：类已经被 JVM 加载到内存（加载阶段完成），**直接获取内存中已存在的 Class 对象**，不需要创建实例对象。 |
|         `对象.getClass()`         |               **运行阶段**                | 前提：**必须先在运行阶段创建了实例对象**，通过对象反向获取内存中的 Class 对象。 |

```java
package DoForExam;

public class Test {
    public static void main(String[] args) throws ClassNotFoundException {

        /*
         * 获取class对象的三种方式:
         *  1. Class.forName("全类名");
         *  2. 类名.class
         *  3. 对象.getClass();
         *
         * */

        //1. 第一种方式
        //全类名 : 包名 + 类名
        //最为常用的
        Class clazz1 = Class.forName("DoForExam.Student");

        //2. 第二种方式
        //一般更多的是当做参数进行传递
        Class clazz2 = Student.class;

        //3. 第三种方式
        //当我们已经有了这个类的对象时，才可以使用。
        Student s = new Student();
        Class clazz3 = s.getClass();

        System.out.println(clazz1 == clazz2);
        System.out.println(clazz2 == clazz3);

    }
}

//定义Student类
class Student {

}
```

