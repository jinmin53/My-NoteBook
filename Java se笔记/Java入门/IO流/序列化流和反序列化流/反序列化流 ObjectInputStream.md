![](G:\Java se笔记\assets\反序列化流的构造方法.png)

# 课堂讲解：反序列化流 ObjectInputStream

同学们，刚刚我们用`ObjectOutputStream`序列化流，把内存中的 Java 对象，输出成二进制字节保存到磁盘文件。

那**反序列化流`ObjectInputStream`，就是做逆向操作：读取这份二进制文件，把字节数据重新还原成 Java 对象，加载回程序内存中**。

> 序列化：Java 对象 → 二进制字节（写出去）
>
> 反序列化：二进制字节 → 还原 Java 对象（读回来）

## 1. 构造方法

```java
public ObjectInputStream(InputStream in)
```

- 和序列化流设计保持一致，它**不能直接接收文件路径**，必须包装底层基础字节输入流，例如`FileInputStream`。
- 属于包装高级流（装饰器模式）。

示例：

```java
//包装文件字节输入流，得到反序列化流
ObjectInputStream ois = new ObjectInputStream(new FileInputStream("student.data"));
```



## 2. 核心成员方法

```java
public Object readObject()
```

- 功能：读取文件中的对象二进制数据，还原成 Java 对象。

- 返回值类型是顶层父类`Object`，**读取完成后必须向下强制类型转换为我们自己的实体类类型**。

- ⚠️该方法会抛出两种受检异常：

  1. `IOException`：文件读取 IO 层面出错；
  2. `ClassNotFoundException`：读到了对象的二进制数据，但是当前项目找不到这个对象对应的 Java 类。

  

## 3. 完整配套演示代码

承接上节课序列化输出的`student.data`文件，读取还原 Student 对象：

```java
import java.io.FileInputStream;
import java.io.ObjectInputStream;

public class DeSerialDemo {
    public static void main(String[] args) throws Exception {
        	ObjectInputStream ois = new ObjectInputStream(new FileInputStream("student.data"));
            //读取对象，返回Object，强制向下转型
            Object obj = ois.readObject();
            Student stu = (Student) obj;
            System.out.println(stu);
        
    }
}
```

运行之后，控制台就打印出还原出来的 Student 对象数据。