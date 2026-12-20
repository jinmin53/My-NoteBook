

![](G:\Java se笔记\assets\Collection接口中的方法.png)

# 课堂讲解：`Collection` 接口的 6 个通用方法

同学们，今天我们来学习**Collection 接口的 6 个通用方法**。Collection 是所有单列集合（`List`、`Set`）的 “祖宗接口”，它定义的这些方法，**所有 List、Set 的实现类（`ArrayList`、`HashSet`、`LinkedList`等）都能直接继承使用**！学会这 6 个方法，你就掌握了所有单列集合的通用操作，不用再为不同集合记不同的方法啦～

------

## 前置说明

我们用 **`Collection<String> coll = new ArrayList<>();`** 作为示例（多态写法，接口引用实现类，所有实现类都能替换），演示所有方法。

------

# 逐个精讲：PPT 中的 6 个方法

------

## 1. `public boolean add(E e)`

### 核心作用

把指定元素添加到当前集合中，返回**是否添加成功**。

### 语法格式

```
// E 是泛型，代表集合存储的元素类型
boolean add(E element);
```

### 代码示例

```java
import java.util.ArrayList;
import java.util.Collection;

public class CollectionDemo {
    public static void main(String[] args) {
        // 多态：Collection接口引用ArrayList实现类
        Collection<String> coll = new ArrayList<>();

        // 添加元素，接收返回值
        boolean success1 = coll.add("张三");
        boolean success2 = coll.add("李四");

        // 打印结果
        System.out.println("添加张三是否成功：" + success1);
        System.out.println("添加李四是否成功：" + success2);
        System.out.println("集合内容：" + coll);
    }
}
```

### 运行结果

```
添加张三是否成功：true
添加李四是否成功：true
集合内容：[张三, 李四]
```

### 易错细节（必背）

1. 返回值规则：

   - `List`集合（`ArrayList`/`LinkedList`）：`add()`永远返回`true`，因为允许重复元素，添加一定成功。

   - `Set`集合（`HashSet/TreeSet`）：如果添加的元素已存在，会返回`false`（`Set` 天生去重，重复元素添加失败）。

     例：`HashSet<String> set = new HashSet<>(); set.add("张三"); set.add("张三");`→ 第二次返`false`。

   

2. **不能添加基本类型**：集合只能存引用类型，添加基本类型会自动装箱为包装类（如`int`→`Integer`）。

------

## 2. `public void clear()`

### 核心作用

清空集合中所有元素，让集合变成空集合（无返回值）。

### 语法格式

```
void clear();
```

### 代码示例

```java
import java.util.ArrayList;
import java.util.Collection;

public class CollectionDemo {
    public static void main(String[] args) {
        Collection<String> coll = new ArrayList<>();
        coll.add("张三");
        coll.add("李四");
        System.out.println("清空前：" + coll + "，元素个数：" + coll.size());

        // 清空集合
        coll.clear();
        System.out.println("清空后：" + coll + "，元素个数：" + coll.size());
    }
}
```

### 运行结果

```
清空前：[张三, 李四]，元素个数：2
清空后：[]，元素个数：0
```

### 易错细节（必背）

- `clear()`只会清空集合内的元素，**不会把集合对象变成`null`**。清空后集合还是一个有效的对象，只是内部没有元素。
- 区分：`coll == null`（集合引用为空，对象不存在）和`coll.isEmpty()`（集合对象存在，但没有元素），两者完全不同。

------

## 3. `public boolean remove(E e)`

### 核心作用

删除集合中指定的元素，返回**是否删除成功**（元素存在则删除并返回`true`，不存在则返回`false`）。

### 语法格式

```
boolean remove(Object element);
```

### 代码示例

```java
import java.util.ArrayList;
import java.util.Collection;

public class CollectionDemo {
    public static void main(String[] args) {
        Collection<String> coll = new ArrayList<>();
        coll.add("张三");
        coll.add("李四");
        coll.add("王五");

        // 删除存在的元素
        boolean remove1 = coll.remove("张三");
        // 删除不存在的元素
        boolean remove2 = coll.remove("赵六");

        System.out.println("删除张三是否成功：" + remove1);
        System.out.println("删除赵六是否成功：" + remove2);
        System.out.println("集合内容：" + coll);
    }
}
```

### 运行结果

```
删除张三是否成功：true
删除赵六是否成功：false
集合内容：[李四, 王五]
```

### 易错细节（必背）

1. `List `的特殊重载坑：`List`接口有两个`remove`重载方法：

   - `remove(int index)`：按索引删除元素

   - `remove(Object o)`：按元素删除

     当`List`存储`Integer`类型时，调用`remove(10)`会优先调用`remove(int index)`，把10当成索引，导致索引越界！正确写法：`list.remove(Integer.valueOf(10))`，强制调用按元素删除的方法。

   

2. **重复元素的删除规则**：如果`List`中有多个相同元素，`remove()`只会删除**第一个出现**的元素，不会删除所有重复元素。

3. **自定义对象的删除**：`remove()`底层依赖`equals()`方法判断元素是否相等。自定义类（如`Student`）不重写`equals()`时，`remove(new Student("张三"))`会失败，因为默认用`==`比较地址，两个对象地址不同。

------

## 4. `public boolean contains(Object obj)`

### 核心作用

判断集合中是否包含指定元素，返回`true`表示包含，`false`表示不包含。

### 语法格式

```
boolean contains(Object element);
```

### 代码示例

```java
import java.util.ArrayList;
import java.util.Collection;

public class CollectionDemo {
    public static void main(String[] args) {
        Collection<String> coll = new ArrayList<>();
        coll.add("张三");
        coll.add("李四");

        System.out.println("是否包含张三：" + coll.contains("张三"));
        System.out.println("是否包含赵六：" + coll.contains("赵六"));
    }
}
```

### 运行结果

```
是否包含张三：true
是否包含赵六：false
```

### 易错细节（必背）

- 底层依赖`equals()`方法判断元素是否相等：

  - `String`、`Integer`等包装类已经重写了`equals()`，可以直接用`contains()`判断。

  - 自定义类（如`Student`）不重写`equals()`时，`contains(new Student("张三"))`会返回`false`，因为默认比较地址，两个对象地址不同。

  - 例：`Student s1 = new Student("张三"); coll.add(s1); coll.contains(new Student("张三"))`→ 不重写`equals`会返回`false`。

    

  

------

## 5. `public boolean isEmpty()`

### 核心作用

判断集合中是否没有元素，返回`true`表示集合为空（无元素），`false`表示集合有元素。

### 语法格式

```
boolean isEmpty();
```

### 代码示例

```java
import java.util.ArrayList;
import java.util.Collection;

public class CollectionDemo {
    public static void main(String[] args) {
        Collection<String> coll = new ArrayList<>();
        System.out.println("初始状态是否为空：" + coll.isEmpty());

        coll.add("张三");
        System.out.println("添加元素后是否为空：" + coll.isEmpty());

        coll.clear();
        System.out.println("清空后是否为空：" + coll.isEmpty());
    }
}
```

### 运行结果

```
初始状态是否为空：true
添加元素后是否为空：false
清空后是否为空：true
```

### 易错细节（必背）

- `isEmpty()`判断的是**集合内是否有元素**，不是集合对象是否为`null`。如果集合引用是`null`，调用`isEmpty()`会抛出`NullPointerException`。
- 正确的空集合判断方式：`if (coll != null && !coll.isEmpty())`，先判断集合对象是否存在，再判断是否为空。

------

## 6. `public int size()`

### 核心作用

返回集合中**实际存储的元素个数**（不是集合的底层容量）。

### 语法格式

```
int size();
```

### 代码示例

```java
import java.util.ArrayList;
import java.util.Collection;

public class CollectionDemo {
    public static void main(String[] args) {
        Collection<String> coll = new ArrayList<>();
        System.out.println("初始元素个数：" + coll.size());

        coll.add("张三");
        coll.add("李四");
        coll.add("王五");
        System.out.println("添加3个元素后：" + coll.size());

        coll.remove("张三");
        System.out.println("删除1个元素后：" + coll.size());
    }
}
```

### 运行结果

```
初始元素个数：0
添加3个元素后：3
删除1个元素后：2
```

### 易错细节（必背）

- 区分`size()`和 “集合容量”：`size()`是实际元素个数，`ArrayList`的底层数组长度（容量）和`size()`无关。比如`new ArrayList<>(10)`的容量是 10，但`size()`初始为 0，因为还没存元素。
- `Set`集合也可以用`size()`获取元素个数，因为`Set`没有索引，不能用普通`for`循环遍历，但可以用`size()`配合迭代器 / 增强`for`遍历。