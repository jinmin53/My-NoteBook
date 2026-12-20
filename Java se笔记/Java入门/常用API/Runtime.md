# Java API 核心类：Runtime 类 讲解

同学们好！我们已经学习了 `Math`（数学运算）、`System`（系统交互），今天我们学习 **`java.lang` 包下第三个核心类 ——Runtime 类**。

它和前两个类有一个**面试必考的关键区别**，也是我们理解 JVM 运行机制的重要入口，大家认真听！

------

## 一、Runtime 类核心特点（必记）

1. **包路径**：`java.lang.Runtime`，**无需手动导包**；
2. **类修饰**：`final` 类，**不能被继承**；
3. **构造方法**：私有化，**绝对不能用 `new Runtime()` 创建对象**；
4. **设计模式**：**单例设计模式**（整个 JVM 中只会存在一个 Runtime 实例）；
5. **调用方式**：**不是全静态类**！必须先获取单例对象，再调用方法。

✅ 一句话定位：

**Runtime 是 Java 程序运行时的环境管理器**，专门用来：获取 JVM 内存信息、获取 CPU 核心数、执行系统命令、终止 JVM。

------

## 二、【最重要】获取 Runtime 实例（唯一方式）

因为是单例类，JVM 只提供一个静态方法获取唯一实例：

```java
// 获取当前Java程序对应的 Runtime 单例对象
Runtime runtime = Runtime.getRuntime();
```

这是使用 Runtime 所有功能的**第一步**，也是和 Math、System 最大的区别！

------

## 三、高频常用方法（开发 + 面试重点）

我把最实用的 5 个方法分成两类，逐个讲解演示：

### 第一类：监控 JVM 状态（最常用！）

用于查看 JVM 的内存、CPU 信息，单位默认是**字节（byte）**。

|          方法           |               功能                |
| :---------------------: | :-------------------------------: |
|     `totalMemory()`     |    获取 JVM 已申请的**总内存**    |
|     `freeMemory()`      |  获取 JVM 总内存中的**空闲内存**  |
|      `maxMemory()`      | 获取 JVM 能申请的**最大可用内存** |
| `availableProcessors()` |   获取电脑 CPU 可用处理器核心数   |

#### 代码演示（内存单位转换为 MB）

```java
Runtime runtime = Runtime.getRuntime();

// 1字节 = 1024KB，1KB=1024MB，所以除以 1024*1024
//补充：B(字节) KB(千字节) MB(兆字节) GB(吉字节)
long total = runtime.totalMemory() / (1024 * 1024);
long free = runtime.freeMemory() / (1024 * 1024);
long max = runtime.maxMemory() / (1024 * 1024);
int cpu = runtime.availableProcessors();

System.out.println("JVM 总内存：" + total + " MB");
System.out.println("JVM 空闲内存：" + free + " MB");
System.out.println("JVM 最大内存：" + max + " MB");
System.out.println("CPU 核心数：" + cpu);
```

------

### 第二类：控制 JVM / 系统操作

1. **终止 JVM 程序：`exit(int status)`**

   功能和 `System.exit()`**完全一样**！

   ✨ 底层原理：`System.exit(0)` 本质就是调用了 `Runtime.getRuntime().exit(0)`

   

2. **建议垃圾回收：`gc()`**

   和 `System.gc()` 完全一致，只是**建议 JVM 执行 GC**，不能强制立即回收。

   

3. **执行系统命令：`exec(String command)`（拓展了解）**

   让 Java 程序直接调用操作系统的命令（跨平台）。

   示例：Windows 系统打开记事本：

   ```java
   //需要抛出异常或捕捉异常
   runtime.exec("notepad");
   
   //shutdown : 关机指令
   //-s : 默认在1分钟之后关机
   //-s -t 指定时间 ； 指定时间之后关机
   //-a : 取消关机操作
   //-r : 关机并重启
   //示例：系统将在3600秒之后关机
   runtime.exec("shutdown -s -t 3600")
   ```
   
   

------

## 四、完整综合演示代码

所有知识点整合，直接复制运行：

```java
public class RuntimeDemo {
    public static void main(String[] args) throws Exception {
        // 1. 获取 Runtime 单例对象
        Runtime runtime = Runtime.getRuntime();

        // 2. 查看 JVM 内存信息（单位：MB）
        System.out.println("===== JVM 内存信息 =====");
        long total = runtime.totalMemory() / (1024 * 1024);
        long free = runtime.freeMemory() / (1024 * 1024);
        long max = runtime.maxMemory() / (1024 * 1024);
        System.out.println("总内存：" + total + "MB");
        System.out.println("空闲内存：" + free + "MB");
        System.out.println("最大内存：" + max + "MB");

        // 3. 获取 CPU 核心数
        System.out.println("CPU 核心数：" + runtime.availableProcessors());

        // 4. 建议垃圾回收
        runtime.gc();
        System.out.println("已建议 JVM 执行垃圾回收");

        // 5. 执行系统命令：打开记事本（Windows）
        // runtime.exec("notepad");

        // 6. 退出程序（测试时注释，否则后面代码不执行）
        // runtime.exit(0);
        System.out.println("程序执行完毕！");
    }
}
```

------

## 五、关键注意事项

1. **禁止 `new Runtime()`**：构造方法私有，编译报错，必须用 `getRuntime()`；
2. **内存单位**：默认是字节，查看时一定要转换为 MB；
3. **`exec()` 跨平台问题**：Windows 命令和 Linux/macOS 不通用；
4. **`exit()` 会终止 JVM**：一旦执行，程序直接结束；
5. **`gc()` 无强制效果**：只是向 JVM 发起回收请求，JVM 自主决定执行时机。