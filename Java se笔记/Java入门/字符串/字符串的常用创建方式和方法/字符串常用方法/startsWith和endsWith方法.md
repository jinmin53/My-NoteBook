# 一、`startsWith(String prefix)`：判断字符串**以指定内容开头**

## 1. 核心作用

检查**当前字符串**是否 **以传入的字符串（前缀）开头**，是返回 `true`，否则 `false`。

## 2. 方法语法

```java
// 基础用法（最常用）
public boolean startsWith(String prefix)

// 重载用法：从指定索引位置开始判断前缀
public boolean startsWith(String prefix, int offset)
```

## 3. 简单示例

```java
public class StringTest {
    public static void main(String[] args) {
        String str = "HelloJava";

        // 判断是否以 "Hello" 开头
        System.out.println(str.startsWith("Hello"));  // true
        // 判断是否以 "Java" 开头
        System.out.println(str.startsWith("Java"));   // false

        // 重载用法：从索引5开始判断是否以 "Java" 开头
        System.out.println(str.startsWith("Java", 5)); // true
    }
}
```

------

# 二、`endsWith(String suffix)`：判断字符串**以指定内容结尾**

## 1. 核心作用

检查**当前字符串**是否 **以传入的字符串（后缀）结尾**，是返回 `true`，否则 `false`。

> 🔥 **这个方法在文件操作中用得最多！** 比如筛选 `.txt` / `.jpg` / `.java` 文件。

## 2. 方法语法

```java
public boolean endsWith(String suffix)
```

## 3. 简单示例

```java
public class StringTest {
    public static void main(String[] args) {
        String fileName = "笔记.txt";

        // 判断是否以 .txt 结尾
        System.out.println(fileName.endsWith(".txt"));  // true
        // 判断是否以 .jpg 结尾
        System.out.println(fileName.endsWith(".jpg"));  // false
    }
}
```