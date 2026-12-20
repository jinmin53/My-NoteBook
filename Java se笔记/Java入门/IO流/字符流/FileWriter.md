## 一、FileWriter 是什么？

它是 `java.io.Writer` 的子类，**字符输出流**，专门用来把**字符 / 字符串写入纯文本文件**。

- 本质：底层封装了 `FileOutputStream` + 字符集编码逻辑，自动帮你把字符转成字节写入磁盘，不用手动调用 `getBytes()`。
- 适用场景：`.txt`、`.java`、`.html` 这类纯文本文件。
- ❌ 禁止场景：图片、视频、压缩包等非文本文件，字符流的编解码会损坏数据。

------

## 二、核心：图中 4 个构造方法精讲

这 4 个方法可以分为**覆盖模式**和**追加模式**两类，和 `FileOutputStream` 的逻辑完全一致，我们对比拆解：

### 1. 覆盖模式（文件存在则清空原有内容）

```java
// 方式1：传入File对象
FileWriter fw1 = new FileWriter(new File("test.txt"));

// 方式2：传入文件路径字符串（更常用）
FileWriter fw2 = new FileWriter("test.txt");
```

- 特点：

  - 文件**不存在**：自动创建空文件
  - 文件**已存在**：清空文件原有内容，从头写入新数据
  - **父路径不存在**：直接报错

  

- 适用场景：需要覆盖旧文件、写入全新内容的场景。

### 2. 追加模式（文件末尾续写，不覆盖）

```java
// 方式1：File对象 + append=true
FileWriter fw3 = new FileWriter(new File("test.txt"), true);

// 方式2：路径字符串 + append=true
FileWriter fw4 = new FileWriter("test.txt", true);
```

- 关键参数 `append`：

  - `true`：追加模式，在文件末尾续写内容，原有数据保留
  - `false`：等价于覆盖模式，和不带该参数的构造方法效果一致

  

- 适用场景：日志记录、数据追加写入，比如每次程序运行都往日志文件末尾加内容。

------

## 三、核心写入方法（和 FileReader 的 read 方法配对）

`FileWriter` 提供了多种 `write()` 重载，支持不同粒度的写入操作：

|                    方法                     |                             作用                             |
| :-----------------------------------------: | :----------------------------------------------------------: |
|             `void write(int c)`             | 写入单个字符（int 是字符的 Unicode 编码，如`write(97)`写`'a'`） |
|          `void write(char[] cbuf)`          |                       写入整个字符数组                       |
| `void write(char[] cbuf, int off, int len)` |      写入字符数组的一部分（从`off`开始，写`len`个字符）      |
|          `void write(String str)`           |                 直接写入字符串（开发最常用）                 |
| `void write(String str, int off, int len)`  |                      写入字符串的一部分                      |

------

## 四、必懂：flush () 和 close () 的区别（字符流重点）

字符流自带缓冲区，数据不会直接写入磁盘，而是先存到内存缓冲区，所以必须调用这两个方法：

### 1. `flush()`：刷新缓冲区

- 作用：把缓冲区里的数据强制写入磁盘，流刷新后**可以继续使用**。
- 场景：需要边写边刷新，比如实时写入日志，确保数据不丢失。
- 与`FileOutputStream`不一样，`FileWriter`的`flush`方法并不是空实现

### 2. `close()`：关闭流

- 作用：先自动调用 `flush()` 刷新缓冲区，再关闭流，释放系统资源。
- 注意：流关闭后**不能再写入数据**，否则会抛出异常。

### 新手必避坑：不调用 flush/close 会怎样？

数据会一直留在内存缓冲区，**程序结束后数据会丢失，文件里看不到内容**！