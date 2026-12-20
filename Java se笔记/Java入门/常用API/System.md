# Java API 核心类：System 类 讲解

同学们好！上节课我们学了负责数学计算的 `Math` 类，今天我们来学习**Java 中与系统交互、做底层通用操作**的核心工具类 ——`System` 类。

它和 Math 类很像，也是 `java.lang` 下的工具类，平时写代码几乎天天用到，只是很多同学没意识到它的重要性。今天我们把它彻底讲透。

------

## 一、System 类核心特点（先记牢）

1. **包路径**：`java.lang.System`，**不需要导包**；
2. **类修饰**：`final` 类，**不能被继承**；
3. **构造方法**：私有化，**不能 new System () 创建对象**；
4. **使用方式**：所有字段和方法都是 **static 静态**的，直接用 `System.xxx` 调用。

一句话总结：

`System` 是 Java 提供的**系统级工具类**，用来做控制台打印、键盘输入、数组拷贝、获取系统时间、退出程序、获取系统信息等操作。

------

## 二、最重要的三个静态常量字段（必会）

System 类里最常用的就是**三个标准流**，我们写代码天天用：

|   静态字段   |      含义      |         日常用法         |
| :----------: | :------------: | :----------------------: |
| `System.out` |   标准输出流   | 控制台打印：`println()`  |
| `System.in`  |   标准输入流   |       接收键盘输入       |
| `System.err` | 标准错误输出流 | 打印错误信息（红色字体） |

### 代码示例

```java
public class SystemStreamDemo {
    public static void main(String[] args) {
        // 1. 标准输出：黑色字体
        System.out.println("普通打印信息");

        // 2. 标准错误输出：控制台红色字体
        System.err.println("这是一条错误提示！");

        // 3. System.in：配合Scanner接收键盘输入
        // Scanner sc = new Scanner(System.in);
    }
}
```

------

## 三、高频常用方法（开发 & 面试重点）

我把最常用的 5 个方法按重要程度排序，逐个讲解：

### 1. 获取系统时间戳：`System.currentTimeMillis()`

- 作用：返回从 **1970 年 1 月 1 日 00:00:00** 到当前系统时间的**毫秒数**（long 类型）；
- 用途：**计算程序运行时间**、生成时间戳、做计时操作。

```java
// 获取当前时间戳
long now = System.currentTimeMillis();
System.out.println("当前时间戳：" + now);

// 计时示例：计算循环耗时
long start = System.currentTimeMillis();
for (int i = 0; i < 100000; i++) {}
long end = System.currentTimeMillis();
System.out.println("循环耗时：" + (end - start) + "毫秒");
```

### 2. 高效数组拷贝：`System.arraycopy()`

- 作用：**底层原生实现**的数组拷贝，比自己写 for 循环拷贝**效率高很多**；

- 参数（共 5 个，必须记）：

  ```java
  arraycopy(原数组, 原数组起始索引, 目标数组, 目标数组起始索引, 拷贝长度)
  ```

```java
int[] src = {1,2,3,4,5};
int[] dest = new int[5];

// 把 src 从0开始，拷贝到 dest 从0开始，长度5
System.arraycopy(src, 0, dest, 0, 5);

// 打印目标数组
for (int num : dest) {
    System.out.print(num + " "); // 1 2 3 4 5
}
```

### 3. 退出 Java 程序：`System.exit(int status)`

- 作用：**终止当前正在运行的 JVM 虚拟机**，直接结束程序；
- 参数：
  - `0`：表示**正常退出**；
  - **非 0**：表示**异常退出**。

```java
System.out.println("程序开始");
// 执行后直接退出，后面代码不会执行
System.exit(0);
System.out.println("这行代码永远不会执行");
```

### 4. 建议垃圾回收：`System.gc()`

- 作用：**提醒 JVM 去执行垃圾回收（GC）**；
- 注意：**不是立即回收**，只是 “建议”，JVM 不一定马上执行；
- 开发中很少手动调用，JVM 会自动管理。

```java
System.gc();
```

### 5. 获取系统属性：`System.getProperty(String key)`

- 作用：获取当前操作系统、JDK 版本、用户目录等系统信息；

- 常用 key：

  - `os.name`：操作系统名称
  - `java.version`：JDK 版本
  - `user.dir`：项目当前路径

  

```java
// 获取操作系统
String os = System.getProperty("os.name");
// 获取JDK版本
String javaVer = System.getProperty("java.version");

System.out.println("系统：" + os);
System.out.println("JDK版本：" + javaVer);
```

------

## 四、完整综合演示代码

```java
public class SystemDemo {
    public static void main(String[] args) {
        // 1. 打印输出
        System.out.println("===== System 类综合演示 =====");

        // 2. 获取时间戳
        long time = System.currentTimeMillis();
        System.out.println("当前时间戳：" + time);

        // 3. 数组拷贝
        int[] a = {10,20,30};
        int[] b = new int[3];
        System.arraycopy(a, 0, b, 0, 3);
        System.out.println("拷贝后数组b：" + b[0]);

        // 4. 获取系统信息
        System.out.println("JDK版本：" + System.getProperty("java.version"));

        // 5. 错误输出
        System.err.println("演示结束！");
    }
}
```

------

## 五、关键注意事项

1. **不能 new System ()**：构造方法私有，创建对象会编译报错；
2. `System.arraycopy()` 是**浅拷贝**：拷贝引用类型数组时，只复制地址；
3. `System.exit(0)` 会直接终止程序，谨慎使用；
4. `System.gc()` 只是建议回收，不能强制；
5. `System.out` 是最常用的，面试常问它属于哪个类、什么流。