`StringBuilder` 是 Java 中用于**高效处理可变字符串**的类，位于 `java.lang` 包下。它解决了 `String` 类不可变导致的性能问题，**适合需要频繁修改字符串的场景。**



我们可以举一个简单的例子：

```java
String s = "";
for (int i = 0; i < 10000; i++) {
    s += i;  // 因为字符串本身是不可变的，每次拼接都生成新 String，性能极差
}
```

```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10000; i++) {
    sb.append(i);  // 直接操作原数组，性能高
}
```



**`StringBuilder` 的优势**：
==**内部实际上一个可变的字符数组**==，修改操作（如追加、插入）**直接在原数组上进行**，避免频繁创建新对象。因为StringBuilder只是一个处理字符串的容器，对字符串处理完后还需要通过toString方法来转回String类型。



![](G:\Java se笔记\assets\StringBuilder的构造方法.png)

![](G:\Java se笔记\assets\StringBuilder的常用方法.png)

**注意：当我在Java中创建了StringBuilder的对象时，直接使用sout语句对它进行打印时所得到的不是该对象的地址值，而是得到它的属性值，这是因为`StringBuilder`类重写了`Object`类的`toString()`方法，使其返回自身存储的字符串内容，而非默认的 “地址相关信息“。**