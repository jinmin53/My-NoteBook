![](G:\Java se笔记\assets\IO流中不同JDK版本的捕获方案.png)

==**注：这一章节我们仅作了解，因为在实际开发过程中，遇到异常我们都会选择抛出处理。**==

# 课堂讲解：IO 流 try‑with‑resources（JDK7 / JDK9）

同学们，我们 IO 流操作，**用完流一定要关闭释放系统资源**，如果不关闭，会占用系统句柄，造成资源泄露。我们来看三种写法。

------

### 1️⃣ 传统基础写法 try‑catch‑finally

```java
try{
    //IO读写，可能抛出异常
}catch(IOException e){
    //异常处理
}finally{
    //手动写代码调用close()释放流资源
}
```

> 特点：**手动释放资源**
>
> 问题：所有关闭逻辑都要我们程序员自己写。代码繁琐，容易忘记写`close()`，而且关闭流本身也会抛出异常，异常处理很麻烦。
>
> `finally`无论是否发生异常都会执行，所以把资源释放写在这里。

------

### 前置核心前提（考试高频考点）

> ✅ **JDK7、JDK9 的自动关闭语法 try‑with‑resources，有硬性条件：放入`try( )`括号中的资源对象，它的类必须实现 `AutoCloseable`接口！**
>
> IO 流的 FileInputStream、FileWriter 等 JDK 提供的流都已经实现该接口。这个接口只有一个抽象方法 `close()`，JVM 会自动调用这个方法完成资源释放。
>
> 如果类没有实现这个接口，直接放到 try () 括号，直接编译报错。

------

### 2️⃣ JDK7 方案 try‑with‑resources

```java
try(
    // 在try小括号内部直接创建实例对象，多个资源用分号隔开
    FileInputStream fis = new FileInputStream("a.txt");
    FileOutputStream fos = new FileOutputStream("b.txt");
){
    // IO读写业务代码
}catch(IOException e){
    //异常处理
}
```

> 特点：**资源用完自动释放，不需要写 finally 做关闭！**
>
> 执行逻辑：不管代码正常运行结束，还是中途抛出异常，JVM 自动调用 fis、fos 的`close()`关闭流。
>
> ⚠️限制：**JDK7 必须在 try () 括号里面直接 new 创建对象**，不能放外面已经定义好的变量。

------

### 3️⃣ JDK9 方案：语法升级

JDK7 有个局限：资源只能在`try()`内部 new。如果我已经在外面把流对象创建好了，JDK9 就支持把已经存在的变量放进 try 括号。

```java
// 流对象先在外部创建
FileInputStream fis = new FileInputStream("a.txt");
FileOutputStream fos = new FileOutputStream("b.txt");

try( fis ; fos ){ //直接传入外部已经定义好的变量，不再new
    // IO读写业务代码
}catch(IOException e){
    //异常处理
}
```

> 特点：依旧是**自动释放资源，不用写 finally**
>
> ⚠️注意：前提不变！`fis`、`fos`所属类依旧必须实现`AutoCloseable`接口。

------

## 课堂小结对比

|          写法           |          资源创建位置           |              资源释放方式              |
| :---------------------: | :-----------------------------: | :------------------------------------: |
| 基础 try‑catch‑finally  |          try 代码块内           |     **手动 finally 调用 close ()**     |
| JDK7 try‑with‑resources |     `try( )`括号内 new 对象     | JVM 自动调用 AutoCloseable 的 close () |
| JDK9 try‑with‑resources | 写在 try 外部，变量传入`try( )` | JVM 自动调用 AutoCloseable 的 close () |

> 💡考点记忆：
>
> 1. 自动关闭的核心：**AutoCloseable 接口**，没有实现就不能放 try () 括号；
> 2. JDK7：try 括号里 new 对象；JDK9：可以传入外部已经创建好的变量；
> 3. 两种新版本都不需要写 finally 做资源关闭。