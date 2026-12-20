# 课堂讲解：forEach 遍历 + Lambda 表达式（你老师讲的重点）

同学们，我们先把**核心关系说清楚**：

- **forEach**：是 JDK8 给集合新增的**遍历方法**（所有 `Collection` 集合都能用）
- **Lambda 表达式**：是 JDK8 的**简化语法**，专门用来简化匿名内部类
- 你老师说「forEach 是 Lambda」，准确讲是：**用 Lambda 表达式简化 forEach 的遍历写法**，这是现在最简洁、最常用的集合遍历方式！

------

## 一、forEach 方法基础

1. **来源**：是`Iterable` 接口中的默认方法，`Collection` 继承了它，所以 **List、Set 全部支持**

2. 方法格式：`集合.forEach(匿名内部类/Lambda表达式);`

3. **作用**：自动遍历集合里的每一个元素，不用写循环、不用迭代器，直接处理元素

------

## 二、两种写法（从繁琐 → 极简 Lambda）

我们用同一个集合演示，一眼看懂简化过程：

```java
// 准备集合
Collection<String> coll = new ArrayList<>();
coll.add("张三");
coll.add("李四");
coll.add("王五");
```

### 1. 原始写法：匿名内部类（不用 Lambda）

`forEach` 需要传入一个 `Consumer`（消费者接口），专门处理元素

```java
// 匿名内部类写法（繁琐，了解即可）
coll.forEach(new Consumer<String>() {
    @Override
    public void accept(String s) {
        // 处理每一个元素 s
        System.out.println(s);
    }
});
```

### 2. 极简写法：Lambda 表达式（老师重点讲！）

Lambda 就是把**匿名内部类里的方法名、参数类型、大括号**能省则省，只留核心逻辑

```java
// Lambda 极简写法（背会这个！）
coll.forEach( s -> System.out.println(s) );
```

### 3. 终极简化：方法引用（再省一步，这种方式的书写不推荐）

```java
// 最简洁版本
coll.forEach(System.out::println);
```

------

## 三、运行结果（三种写法完全一样）

```
张三
李四
王五
```

------

## 四、Lambda 写法口诀（超好记）

```
(参数) -> { 执行语句 }
```

1. 只有**一个参数**：小括号 `()` 可以省略
2. 方法体**只有一行代码**：大括号 `{}`、分号 `;`、`return` 都可以省略
3. forEach 里**只有一个元素 s**，所以直接写 `s -> 处理s`



## 必考易错点（必背）

1. `forEach` 不能直接增删集合元素和迭代器一样，遍历过程中用 `集合.add/remove`会报 并发修改异常
2. `forEach` 是遍历，不是迭代器，它底层封装了迭代器，只是写法更简单
3. 只适用于 `Collection` 集合数组不能用 `forEach`，数组只能用增强 `for`
4. **底层通过增强 for 循环的语法糖，被编译器翻译成了迭代器代码，所以执行时是依赖迭代器的，但代码本身没有直接封装迭代器对象**。