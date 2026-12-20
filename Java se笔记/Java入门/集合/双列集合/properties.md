![](G:\Java se笔记\assets\properties配置文件.png)

![](G:\Java se笔记\assets\properties的特点.png)



# 课堂讲解：Properties 集合与 properties 配置文件

（老师课堂口吻）

同学们，前面我们学习了 IO 流读写普通文本、zip 压缩包。实际开发中，像账号、密码、路径这类经常变动的数据，我们不会硬编码写死在代码里面，而是放到**外部配置文件**。Java 专门提供`Properties`集合，用来处理`.properties`配置文件。

> 分清两个概念：

1. **`.properties`配置文件**：磁盘上的普通文本文件，后缀`.properties`，保存键值对。
2. **`Properties`集合类**：内存中的双列集合，负责和配置文件交互，完成读取、写出。

## 一、properties 配置文件语法

文件内容格式：`键=值

```properties
# 井号#代表注释，这一行代码读取时直接忽略
username=root
password=123456
dbUrl=jdbc:mysql://127.0.0.1:3306/mydb
```

⚠️几个硬性注意点：

1. **键和值全部都是字符串，不要加双引号**，加引号的话引号会被当成数据的一部分。
2. `=`两边不要随意打空格，空格会识别成 key 或者 value 的内容。
3. JDK8 使用字节流 load 读取时，默认编码`ISO‑8859‑1`，中文会乱码；优先使用字符流指定 UTF‑8 读取。
4. 只是普通文本，可以用记事本、IDEA 打开编辑。

## 二、Properties 集合

`java.util.Properties`，继承`Hashtable`，属于**Map 家族双列集合**。

> 重要提醒：虽然它是 Map，**不建议直接使用`put()`、`get()`方法**。
>
> `put()`可以存入非 String 类型对象，后续读写配置文件会异常。优先使用 Properties 专属 API，强制只能存字符串。

### 专属核心方法

1. `setProperty(String key, String value)`

   往集合存入键值对，等价于 put，只能存字符串。

   

2. `getProperty(String key)`

   根据键获取对应字符串值；找不到返回 null。

   

3. `getProperty(String key, String defaultValue)`

   根据键取值，如果 key 不存在，返回设置的默认值。

### 和 IO 流绑定的两大核心方法（考试重点）

1. `load(输入流)`

   **读取磁盘上 properties 配置文件，把文件里的键值对加载到 Properties 集合内存中**。

   参数可以接收字节输入流、字符输入流。

   

2. `store(输出流, String comments)`

   把内存 Properties 集合里面全部键值对，写出保存到磁盘生成 properties 文件。

   第二个参数：文件头部的注释文本；不想写注释传`null`。

   

> 数据流向：
>
> 读取：磁盘`.properties`文件 → IO 输入流 → `load()` → 内存 Properties 集合
>
> 写出：内存 Properties 集合 → `store()` → IO 输出流 → 磁盘`.properties`文件

## 演示代码 1：读取配置文件

先在项目根目录新建`config.properties

```properties
#数据库配置信息
username=admin
password=666888
```

```java
import java.io.FileReader;
import java.util.Properties;

public class PropertiesReadDemo {
    public static void main(String[] args) throws Exception {
        //1.创建Properties集合对象（空集合）
        Properties prop = new Properties();

        //2.创建字符输入流读取配置文件，指定UTF‑8编码，解决中文乱码
        FileReader fr = new FileReader("config.properties");

        //3.load方法：把磁盘文件的键值对加载到prop集合
        prop.load(fr);

        //关闭流
        fr.close();

        //从集合获取值
        String username = prop.getProperty("username");
        String password = prop.getProperty("password");
        //读取不存在的key，设置默认返回值
        String driver = prop.getProperty("driver","com.mysql.cj.jdbc.Driver");

        System.out.println(username);
        System.out.println(password);
        System.out.println(driver);
    }
}
```



## 演示代码 2：修改集合数据，store 写出到配置文件

```java
import java.io.FileWriter;
import java.util.Properties;

public class PropertiesWriteDemo {
    public static void main(String[] args) throws Exception {
        Properties prop = new Properties();

        //存入键值对
        prop.setProperty("username","zhangsan");
        prop.setProperty("password","999999");

        FileWriter fw = new FileWriter("newConfig.properties");
        //store：写出，第二个参数是文件开头注释
        prop.store(fw,"这是生成的配置文件");

        fw.close();
    }
}
```

## 课堂高频坑点总结

1. ❌不要用`map.put()`，`put`可以存入非 String，调用`store()`保存文件时会出现问题；统一使用`setProperty()`。
2. properties 文件不要给 key、value 加引号，引号会被当成内容。
3. `load()`只读取磁盘文件内容到集合；修改集合里面的数据不会自动同步磁盘！想要修改磁盘文件，修改集合后，必须调用`store()`写出。

> 很多同学踩坑：load 读取文件后，调用 setProperty 修改内存集合，打开磁盘文件一看，内容没变！因为只改内存，没有 store 写回磁盘。

1. `#`是注释，`load()`会自动忽略 #开头的行。
2. JDK8 字节流读取 properties 中文乱码：改用 FileReader 字符流指定 UTF‑8 编码。

> 课堂思考题：
>
> 如果我执行 load 读取配置文件，然后执行 setProperty 修改集合中的值，不调用 store ()，磁盘上的 properties 文件会变化吗？
>
> 答案：不会。load 读磁盘到内存；store 才把内存写回磁盘。内存集合和磁盘文件是两回事。

### 补充小拓展

`.properties`是老版本配置格式；现在开发也常用 `yml/yaml` 配置文件，但是**yml 文件不能用 Properties 集合解析**，需要第三方框架。