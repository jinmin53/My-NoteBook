# Java 老师精讲：字节输出流 —— FileOutputStream

## 一、类的定位与概述

1. 包：`java.io.FileOutputStream`

   

2. 继承关系：

   `OutputStream`（抽象字节输出流父类）

   ↓

   `FileOutputStream` 文件字节输出流

   

3. 核心作用

   **专门用来把内存中的字节数据，写入到硬盘的文件中**。

- 属于**字节输出流**

- 万能流：可以写文本、图片、视频、音频、压缩包**所有类型文件**

- 操作单位：**一个字节一个字节**往外写

  

4. 配套记忆

`FileInputStream`是从文件读（输入）

`FileOutputStream`是往文件写（输出）

------

## 二、FileOutputStream 4 个常用构造方法

### 1. `FileOutputStream(String name)`

传入**文件路径字符串**，创建输出流。

- 文件**不存在**：自动帮你新建空文件

- 文件**已存在**：**默认清空原有内容，从头覆盖写入**

- 但如果是**父级路径不存在**：直接报错

  

### 2. `FileOutputStream(File file)`

传入 `File` 对象创建流，作用同上。



### 3. `FileOutputStream(String name, boolean append)`

第二个参数 `append`：

- `false`：默认，**覆盖原有内容**

- `true`：**追加写入**，在文件末尾接着写，不覆盖

  

### 4. `FileOutputStream(File file, boolean append)`

File 对象 + 是否追加，功能同上。

> 重点必记：
>
> 不传第二个布尔值 = **覆盖**
>
> 传 `true` = **追加**

------

## 三、3 个核心写入方法（重写自父类 OutputStream）

|                   方法                   |                            作用                            |
| :--------------------------------------: | :--------------------------------------------------------: |
|           `void write(int b)`            |                    一次写入**1 个字节**                    |
|          `void write(byte[] b)`          |                  一次写入**整个字节数组**                  |
| `void write(byte[] b, int off, int len)` | 写入字节数组**一部分**：从索引`off`开始，一共写`len`个字节 |

------

## 四、IO 流固定使用四步

1. 创建 `FileOutputStream` 流对象
2. 调用 `write()` 写数据
3. `flush()` 刷新缓冲区
4. `close()` 关闭流，释放资源

------

## 五、代码演示（逐个用法）

### 准备：异常都抛在 main 上，方便初学

### 1. 一次写一个字节

```java
import java.io.FileOutputStream;
import java.io.IOException;

public class FOSDemo {
    public static void main(String[] args) throws IOException {
        // 1. 创建输出流 对象
        FileOutputStream fos = new FileOutputStream("a.txt");

        // 2. 写一个字节
        fos.write(97);  // 97 对应 ASCII 字符 a
        fos.write(98);  // b
        fos.write(99);  // c

        // 3. 刷新
        fos.flush();
        // 4. 关闭
        fos.close();
    }
}
```

运行后 `a.txt` 内容：`abc`

------

### 2. 一次写一个字节数组（常用：写字符串）

字符串不能直接写，要转成**字节数组** `字符串.getBytes()`

```java
FileOutputStream fos = new FileOutputStream("a.txt");

// 把字符串转字节数组
byte[] bytes = "Hello Java IO".getBytes();
// 写入整个数组
fos.write(bytes);

fos.flush();
fos.close();
```

------

### 3. 写入字节数组的一部分

```java
FileOutputStream fos = new FileOutputStream("a.txt");

byte[] arr = {97,98,99,100,101};
// 从索引1开始，写3个字节：98 99 100 → b c d
fos.write(arr,1,3);

fos.flush();
fos.close();
```

------

### 4. 追加写入（不覆盖原有内容）

构造方法第二个参数传 `true`

```java
// 追加模式：在文件末尾续写
FileOutputStream fos = new FileOutputStream("a.txt",true);

fos.write("\r\n追加的内容".getBytes());

fos.flush();
fos.close();
```

`\r\n` 是 Windows 换行符。（`\r`：表示将终端上的光标移动到本行开头），再进行换行（`\n`：表示将终端上的光标垂直下移一行）

------

## 六、必背重点 & 易错点

1. 创建 `FileOutputStream` 时

   - 文件不存在 → **自动创建**
   - 文件已存在 → **默认清空覆盖**，加 `true` 才追加

   

2. 只能写字节

   字符串必须用 `getBytes()` 转成字节数组才能写入。

   

3. `flush()` 和 `close()` 区别

   - `flush()`：刷新缓冲区，**流还能继续使用**
   - `close()`：先刷新，再关闭流，**关闭后不能再读写**，可以理解为和文件传输的那个通道被捣毁了

   

4. 必须关流

   流占用系统资源，不关闭会造成**资源泄漏**，文件被占用无法删除。

   

5. 字节流写中文**不会乱码**

   因为直接原始字节写入，不做编码转换；字符流才容易乱码。

   

6. `FileOutputStream`中的`flush`方法是空实现

   ![](G:\Java se笔记\assets\对于FileOutputStream的flush方法是空实现.png)

   

   只有**带缓冲区的输出流（`BufferedOutputStream、BufferedWriter、PrintStream` 等）**，`flush()` 才有刷新内存缓存到磁盘的作用；原生无缓冲字节 / 文件输出流的 flush 是空方法，无需调用。

------

## 七、一句话总结

`FileOutputStream` 就是**字节方式往文件里写数据**，支持单字节、字节数组、部分数组写入，支持覆盖和追加，所有文件类型都能写。