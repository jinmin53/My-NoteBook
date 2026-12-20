# 课堂讲解：ListIterator 列表迭代器（List 专属、功能最强的迭代器）

同学们，我们之前学的普通 `Iterator` 迭代器有**两大局限**：

1. 只能**正向**遍历集合
2. 遍历过程中**只能删除元素**，不能添加、修改

而 **ListIterator（列表迭代器）** 是 Java 专门给 **List 集合** 提供的**增强版迭代器**，它是 `Iterator` 的子接口，完美解决了普通迭代器的缺点！

------

## 一、核心前提（必背）

1. **专属权限**：**只有 List 集合（ArrayList/LinkedList）有**，Set 集合没有！
2. **继承关系**：`ListIterator` 继承自 `Iterator`，拥有父接口所有功能
3. **核心优势**：**双向遍历** + **遍历中增 / 删 / 改元素**

------



## 二、获取列表迭代器（两种方式）

List 接口提供了专属方法获取迭代器对象：

```java
// 1. 默认获取：从集合 索引0 开始遍历
ListIterator<E> listIterator()

// 2. 指定起始索引：从集合的任意位置开始遍历
ListIterator<E> listIterator(int index)
```

------



## 三、核心方法（对比普通迭代器，新增功能标红）

|        方法         |            作用            | 普通 Iterator | ListIterator |
| :-----------------: | :------------------------: | :-----------: | :----------: |
|     `hasNext()`     | 判断**下一个**元素（正向） |     ✅ 有      |     ✅ 有     |
|      `next()`       | 获取**下一个**元素（正向） |     ✅ 有      |     ✅ 有     |
|     `remove()`      |        删除当前元素        |     ✅ 有      |     ✅ 有     |
| **`hasPrevious()`** | 判断**上一个**元素（反向） |     ❌ 无      |     ✅ 有     |
|  **`previous()`**   | 获取**上一个**元素（反向） |     ❌ 无      |     ✅ 有     |
|   **`add(E e)`**    |     遍历中**添加**元素     |     ❌ 无      |     ✅ 有     |
|   **`set(E e)`**    |     遍历中**修改**元素     |     ❌ 无      |     ✅ 有     |

------

## 四、代码实战（4 个场景，直接运行）

### 基础准备

```java
import java.util.ArrayList;
import java.util.List;
import java.util.ListIterator;

public class ListIteratorDemo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("张三");
        list.add("李四");
        list.add("王五");
    }
}
```

### 场景 1：正向遍历（和普通迭代器一致）

```java
// 获取迭代器（从0开始）
ListIterator<String> lit = list.listIterator();
// 正向遍历
while (lit.hasNext()) {
    String s = lit.next();
    System.out.println(s);
}
```

**运行结果**

```
张三
李四
王五
```

------

### 场景 2：反向遍历（ListIterator 独有！）

⚠️ **关键规则**：反向遍历前，必须先把指针移动到**集合末尾**

```java
// 方式：直接从集合末尾开始迭代
ListIterator<String> lit = list.listIterator(list.size());

// 反向遍历
while (lit.hasPrevious()) {
    String s = lit.previous();
    System.out.println(s);
}
```

**运行结果**

```
王五
李四
张三
```

------

### 场景 3：遍历中添加元素（独有功能）

普通迭代器添加会报错，列表迭代器可以直接添加！

```java
ListIterator<String> lit = list.listIterator();
while (lit.hasNext()) {
    String s = lit.next();
    // 找到李四，在后面添加赵六
    if ("李四".equals(s)) {
        //使用列表迭代器对象中的add进行添加，而不是使用集合的add方法进行添加
        lit.add("赵六"); 
    }
}
System.out.println("添加后：" + list);
```

**运行结果**

```
添加后：[张三, 李四, 赵六, 王五]
```

------

### 场景 4：遍历中修改元素（独有功能）

```java
ListIterator<String> lit = list.listIterator();
while (lit.hasNext()) {
    String s = lit.next();
    // 把王五修改为赵六
    if ("王五".equals(s)) {
        lit.set("赵六"); 
    }
}
System.out.println("修改后：" + list);
```

**运行结果**

```
修改后：[张三, 李四, 赵六]
```

------

## 五、终极对比：普通 Iterator vs ListIterator（考试必背）



|  对比维度  |        普通 Iterator        | ListIterator（列表迭代器） |
| :--------: | :-------------------------: | :------------------------: |
|  使用范围  | 所有 Collection（List+Set） |      **仅 List 集合**      |
|  遍历方向  |        只能**正向**         |    **正向 + 反向** 双向    |
| 遍历中操作 |        只能**删除**         |    **增、删、改** 全能     |
|  起始位置  |      固定从索引 0 开始      |   可指定**任意索引**开始   |

------

## 六、学生易错点（避坑指南）

1. **反向遍历必须先走到末尾**，否则没有上一个元素
2. 遍历中增删改，**必须用迭代器的方法**，不能用集合本身的方法（否则报并发修改异常）
3. **Set 集合没有列表迭代器**，这是 List 的专属功能
4. `add()` 方法是添加在**当前指针位置**，不是集合末尾

------

# 课堂一句话总结

**ListIterator 是 List 专属的超级迭代器**：

双向遍历随便走，增删修改全都有！