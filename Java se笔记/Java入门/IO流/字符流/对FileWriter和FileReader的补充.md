## FileReader / FileWriter按照指定字符集读取和写出文件（JDK11 新增）

> ⚠️重要：**JDK8 没有带字符集的构造！JDK8 的 FileReader/FileWriter 只能使用系统默认编码。**

### FileReader

```java
// 根据文件路径 + 指定字符集
public FileReader(String fileName, Charset charset)
// 根据File对象 + 指定字符集
public FileReader(File file, Charset charset)
```

✅正确写法：

```java
FileReader fr1 = new FileReader("a.txt", Charset.forName("GBK"));
FileReader fr2 = new FileReader("a.txt", StandardCharsets.UTF_8);
```

❌编译报错！不存在传入字符串的构造：

```java
FileReader fr = new FileReader("a.txt","GBK");
```



### FileWriter

除路径 + 字符集外，还支持追加写入开关：

```java
public FileWriter(String fileName, Charset charset)
public FileWriter(File file, Charset charset)
//第三个boolean参数 true=开启文件追加
public FileWriter(String fileName, Charset charset, boolean append)
```

示例：

```java
// UTF‑8编码，追加写入
FileWriter fw = new FileWriter("out.txt", StandardCharsets.UTF_8, true);
```

### 底层真相（语法糖）

JDK11 新增的`FileReader(path,charset)`底层，内部依然封装了`InputStreamReader`，等价于：

```java
new FileReader("a.txt", Charset.forName("GBK"));
//等价
new InputStreamReader(new FileInputStream("a.txt"), Charset.forName("GBK"));
```