![](G:\Java se笔记\assets\File的三种构造方法.png)

同学们，今天我们来系统学习 Java IO 中的**File 类**，这是我们操作文件和目录的基础，先把核心概念讲透，再拆解你图里的三个构造方法，最后补充常用操作和避坑指南。

------

## 一、File 类的核心概述

File 类是`java.io`包下的核心类，它的核心作用是：**表示文件或目录的路径名的抽象表示**。

### 关键误区纠正（必看！）

1. **File 对象≠磁盘上的文件 / 目录**：创建 File 对象，只是在内存中创建了一个路径的表示，**不会在磁盘上真的创建文件 / 目录**，必须调用专门的创建方法（如`createNewFile()`）才会生成实体。
2. **File 类不操作文件内容**：它只能操作文件 / 目录本身（创建、删除、判断是否存在、获取路径、获取大小等），读写文件内容需要用 IO 流（如`FileInputStream`、`FileWriter`）。

简单说：File 类是「文件 / 目录的管理者」，不是「文件内容的读写者」。

------

## 二、三个构造方法详解（对应你图里的内容）

File 类提供了 3 个常用的构造方法，用来创建表示文件 / 目录路径的对象，我们一个个拆解：

### 1. 构造方法 1：`public File(String pathname)`

这是最常用的构造方法，**直接传入完整的路径字符串**，创建 File 对象。

#### 参数说明

- `pathname`：文件或目录的路径，可以是**绝对路径**，也可以是**相对路径**。

#### 代码示例

```java
import java.io.File;

public class FileDemo {
    public static void main(String[] args) {
        // 1. 绝对路径：Windows系统的文件路径（注意Java中\需要转义成\\）
        File file1 = new File("D:\\test\\a.txt");
        
        // 2. 也可以用/代替\\，Java会自动识别，跨平台更友好
        File file2 = new File("D:/test/a.txt");
        
        // 3. 相对路径：相对于当前项目的路径（IDEA中就是项目根目录下的b.txt）
        File file3 = new File("b.txt");
        
        // 4. 目录路径：表示一个文件夹
        File dir = new File("D:\\test\\myDir");
    }
}
```

#### 适用场景

- 路径固定、完整的场景，直接传入路径字符串创建对象，简单直接。

------

### 2. 构造方法 2：`public File(String parent, String child)`

**父路径（字符串） + 子路径（字符串）** 拼接创建 File 对象，适合父路径固定、子路径变化的场景。

#### 参数说明

- `parent`：父路径的字符串（比如`"D:\\test"`）
- `child`：子路径的字符串（比如`"a.txt"`或`"b.txt"`）
- 最终路径 = `parent` + 路径分隔符 + `child`

#### 代码示例

```java
import java.io.File;

public class FileDemo {
    public static void main(String[] args) {
        String parentPath = "D:\\test"; // 固定的父路径
        // 子路径可以灵活变化
        File file1 = new File(parentPath, "a.txt");
        File file2 = new File(parentPath, "b.txt");
        File dir = new File(parentPath, "myDir");
        
        System.out.println(file1); // 输出：D:\test\a.txt
        System.out.println(file2); // 输出：D:\test\b.txt
    }
}
```

#### 适用场景

- 父目录固定，需要创建多个子文件 / 目录时，避免硬编码拼接字符串，减少出错。

------

### 3. 构造方法 3：`public File(File parent, String child)`

**父路径（File 对象） + 子路径（字符串）** 拼接创建 File 对象，是三个构造方法中最灵活、最安全的写法。

#### 参数说明

- `parent`：父路径对应的 File 对象（可以先对父目录做判断，比如是否存在、是否是目录）
- `child`：子路径的字符串
- 最终路径 = `parent.getPath()` + 路径分隔符 + `child`

#### 代码示例

```java
import java.io.File;

public class FileDemo {
    public static void main(String[] args) {
        // 1. 先创建父目录的File对象
        File parentDir = new File("D:\\test");
        // 2. 先判断父目录是否存在，不存在就创建（更安全）
        if (!parentDir.exists()) {
            parentDir.mkdirs(); // 创建多级目录
        }
        
        // 3. 基于父目录对象创建子文件
        File file1 = new File(parentDir, "a.txt");
        File file2 = new File(parentDir, "b.txt");
        
        System.out.println(file1); // 输出：D:\test\a.txt
    }
}
```

#### 适用场景

- 父目录需要提前做校验（是否存在、是否是目录）的场景，比如文件上传时，先判断父目录是否存在，再创建子文件，避免路径不存在导致的错误。

------

## 三、跨平台路径分隔符的问题

不同操作系统的路径分隔符不一样：

- Windows：`\`（Java 中需要转义成`\\`）
- Linux/Mac：`/`

为了让代码跨平台运行，不要硬写分隔符，推荐用`File.separator`，它会自动适配当前系统的分隔符：

```java
// 跨平台写法，不管Windows还是Linux都能运行
String path = "D:" + File.separator + "test" + File.separator + "a.txt";
File file = new File(path);
```