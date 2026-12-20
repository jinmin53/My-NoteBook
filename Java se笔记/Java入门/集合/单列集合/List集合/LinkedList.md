

![](G:\Java se笔记\assets\LinkedList介绍.png)

# 课堂讲解：LinkedList 集合核心知识

同学们，我们抛开具体的操作方法，**单独、系统地认识 LinkedList 这个集合**，搞懂它**是什么、底层靠什么、有什么核心特性、和其他集合有什么本质区别**，这才是掌握它的关键！

------

## 一、LinkedList 的基本定位

1. **归属**：`java.util` 包下，**List 接口的实现类**
2. **通用规则**：和所有 List 集合一样，**存取有序、元素可重复、允许存储 null 值**
3. **地位**：和 ArrayList 是 Java 中最常用的两个 List 集合，**两者底层完全不同，特点互补**

------

## 二、LinkedList 的底层核心（最重要）

LinkedList 的底层是 **JDK1.7+ 双向链表结构**

1. 链表由一个个 **节点（Node）** 组成，每存一个元素，就创建一个节点

2. 每个节点包含三部分：**前驱地址（指向前一个节点）、存储的数据、后继地址（指向后一个节点）**

3. 集合内部维护了两个指针：

   - `first`：永远指向链表的**第一个节点**
   - `last`：永远指向链表的**最后一个节点**

   

4. 节点在内存中**分散存储**，不是连续空间

------

## 三、LinkedList 的核心特性

1. **无扩容机制**

   链表是随用随创建节点的，不需要提前开辟数组空间，**永远不会触发扩容**，这是和 ArrayList 最大的区别之一。

   

2. **操作效率特点**

   - **首尾增删极快**：直接修改头尾指针就能完成操作，不用移动数据
   - **查询 / 中间增删很慢**：链表没有数组的随机访问能力，找元素必须从头 / 尾遍历

   

3. **多功能集合**

   它不仅是 List，还实现了 `Deque`（双端队列）接口，**一个集合可以当三种结构用**：

   - 普通 List 集合
   - 栈（先进后出）
   - 队列（先进先出）

   

4. **内存占用**

   每个节点除了存数据，还要存两个地址（前驱、后继），**内存消耗比 ArrayList 稍大**。

   

5. **线程安全**

   和 ArrayList 完全一样，**线程不安全**，多线程环境下不能直接使用。

   

------

## 四、LinkedList 的优缺点

### ✅ 优点

1. 首尾增删元素效率极高
2. 无需扩容，灵活分配内存
3. 功能强大，可替代栈、队列使用

### ❌ 缺点

1. 查询、修改元素的效率很低
2. 内存占用相对较高
3. 不支持高效的随机访问

------

## 五、LinkedList 的适用场景

1. 需要**频繁在集合头部、尾部添加 / 删除元素**的场景
2. 需要使用**栈、队列、双端队列**的业务场景
3. 数据量较小，且查询操作较少的场景

------

## 六、一句话核心总结

**LinkedList 是基于双向链表实现的 List 集合，首尾增删快、查询慢，无扩容，功能强大，是 ArrayList 的互补集合！**

![](G:\Java se笔记\assets\LinkedList集合常见方法.png)

## 前置说明

所有方法都是针对**链表的头 / 尾节点**操作，时间复杂度均为 `O(1)`（极快），ArrayList 没有这些 API。我们用同一个 `LinkedList` 示例演示所有方法。

```java
import java.util.LinkedList;

public class LinkedListDemo {
    public static void main(String[] args) {
        // 创建空LinkedList
        LinkedList<String> list = new LinkedList<>();
    }
}
```

------

# 逐个精讲：6 个方法

------

## 1. `public void addFirst(E e)`

### 核心作用

在 **链表的开头（头节点位置）** 插入指定元素，成为新的第一个元素。

### 代码示例

```java
// 1. 给空链表添加元素
list.addFirst("李四"); 
System.out.println("添加李四后：" + list);

// 2. 再在开头插入新元素
list.addFirst("张三"); 
System.out.println("开头插入张三后：" + list);
```

### 运行结果

```
添加李四后：[李四]
开头插入张三后：[张三, 李四]
```

### 细节说明

- 底层直接修改头节点的前驱指针，无需遍历，速度极快
- 空链表调用也安全，会直接创建新的头节点

------

## 2. `public void addLast(E e)`

### 核心作用

将指定元素追加到**链表的末尾（尾节点位置）**，成为新的最后一个元素。

### 代码示例

```java
// 在上一步的基础上，向末尾添加元素
list.addLast("王五"); 
System.out.println("末尾追加王五后：" + list);
```

### 运行结果

```
末尾追加王五后：[张三, 李四, 王五]
```

### 细节说明

- 和普通 `add(E e)` 方法**效果完全等价**（`add()` 默认就是加到链表尾部）
- 这个方法的意义是**语义更明确**，专门表示 “追加到末尾”

------

## 3. `public E getFirst()`

### 核心作用

返回链表中的**第一个元素（头节点元素）**，不会删除元素。

### 代码示例

```java
// 获取链表的第一个元素
String first = list.getFirst();
System.out.println("链表的第一个元素：" + first);
System.out.println("获取后链表不变：" + list);
```

### 运行结果

```
链表的第一个元素：张三
获取后链表不变：[张三, 李四, 王五]
```

### 易错细节（必背）

- 如果链表为空，调用 `getFirst()` 会抛出 `NoSuchElementException`（没有这样的元素异常）
- 使用前建议先判断 `!list.isEmpty()`

------

## 4. `public E getLast()`

### 核心作用

返回链表中的**最后一个元素（尾节点元素）**，不会删除元素。

### 代码示例

```java
// 获取链表的最后一个元素
String last = list.getLast();
System.out.println("链表的最后一个元素：" + last);
System.out.println("获取后链表不变：" + list);
```

### 运行结果

```
链表的最后一个元素：王五
获取后链表不变：[张三, 李四, 王五]
```

### 易错细节

- 和 `getFirst()` 一样，空链表调用会抛出 `NoSuchElementException`

------

## 5. `public E removeFirst()`

### 核心作用

删除链表的**第一个元素（头节点）**，并返回被删除的元素。

### 代码示例

```java
// 删除并获取第一个元素
String removedFirst = list.removeFirst();
System.out.println("被删除的第一个元素：" + removedFirst);
System.out.println("删除后链表：" + list);
```

### 运行结果

```
被删除的第一个元素：张三
删除后链表：[李四, 王五]
```

### 易错细节

- 空链表调用会抛出 `NoSuchElementException`
- 删除后头节点会自动后移，无需手动修改指针

------

## 6. `public E removeLast()`

### 核心作用

删除链表的**最后一个元素（尾节点）**，并返回被删除的元素。

### 代码示例

```java
// 删除并获取最后一个元素
String removedLast = list.removeLast();
System.out.println("被删除的最后一个元素：" + removedLast);
System.out.println("删除后链表：" + list);
```

### 运行结果

```
被删除的最后一个元素：王五
删除后链表：[李四]
```

### 易错细节

- 空链表调用会抛出 `NoSuchElementException`
- 删除后尾节点会自动前移