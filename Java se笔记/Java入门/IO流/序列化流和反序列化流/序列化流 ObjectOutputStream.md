![](G:\Java se笔记\assets\序列化流的构造方法.png)

![](G:\Java se笔记\assets\序列化流的小细节.png)

# 课堂讲解：序列化流 ObjectOutputStream

同学们，前面我们学习的 IO 流，大多用来读写普通文本、字节数据。现在我们来学习**序列化流，ObjectOutputStream**，它属于字节体系下的高级包装流。

看 IO 体系图，它继承自`OutputStream`，是输出流，专门做一件事：**把内存里的 Java 对象，变成二进制字节，写入文件（或者网络）保存起来，这个过程叫序列化**。

> 序列化：内存中的 Java 对象 → 二进制字节序列，输出到外部。
>
> 对应的后面我们要学的反序列化，就是反过来：二进制字节 → 还原回 Java 对象。

## 1. 构造方法

```java
public ObjectOutputStream(OutputStream out)
```

- 它不能直接接收文件路径，**必须包装一个底层的字节输出流**，比如`FileOutputStream`。
- 属于装饰模式，高级流套基础流。

示例：

```java
//把基础文件字节输出流，包装成序列化高级流
ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("obj.txt"));
```

## 2. 核心成员方法

```java
public final void writeObject(Object obj)
```

- 作用：把 Java 对象执行序列化，写出到流中。
- 注意这个方法被`final`修饰，我们子类不能重写这个方法。

> ⚠️**硬性前提条件（考试高频考点）**
>
> 想要被序列化的那个实体类，**必须实现`java.io.Serializable`接口**。
>
> `Serializable`是**标记接口**，接口内部没有任何抽象方法，仅仅是给 JVM 打一个标记：这个类的对象允许序列化。

如果你的类没有实现该接口，调用`writeObject()`的时候，直接抛出运行时异常：`NotSerializableException`。

### 实体类示例（Student）

```java
import java.io.Serializable;

//必须实现Serializable标记接口
public class Student implements Serializable {
    private String name;
    private int age;

    public Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
    //省略getter、setter、toString
}
```



## 3. 完整演示代码

```java
import java.io.FileOutputStream;
import java.io.ObjectOutputStream;

public class SerialDemo {
    public static void main(String[] args) throws Exception {
        //1. 创建序列化流，包装基础字节输出流
        ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("student.data"))
            //2. 创建对象
            Student s = new Student("张三",20);
            //3. 将对象序列化写入文件
            oos.writeObject(s);
        	//4. 关流
        	oos.close();
    }
}
```

运行之后生成`student.data`文件。

> 注意：用记事本打开这个文件，看到的是一堆乱码！**这是正常现象**，文件存储的是二进制字节，不是普通文本，不要拿文本编辑器解读。

## 4. 序列化几个关键注意点

1. transient 瞬态关键字

   如果某个成员变量不想参与序列化保存，可以加上`transient`修饰。序列化的时候会忽略这个字段。

```java
private transient String password;
```

被 transient 修饰的成员，序列化不会保存它的数据，反序列化读取出来是默认值。

1. **static 静态变量不会参与序列化**

   静态变量属于类，不属于对象实例，序列化只保存对象的数据，static 字段不会被写入文件。

   

2. 关闭流规则

   关闭外层`ObjectOutputStream`序列化流，内部包装的`FileOutputStream`会自动关闭，不需要手动关闭内层流。

   这个流实现了`AutoCloseable`，支持 JDK7 try‑with‑resources 自动关闭。