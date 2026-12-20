# 课堂讲解：Arrays 数组工具类（零基础易懂版）

同学们，今天我们学习 **Java 专门用来操作数组的工具类 —— Arrays**！

它在 `java.util.Arrays` 包下，**所有方法都是静态方法**，直接用 `Arrays.方法名()` 调用，超级方便，考试、开发必用！

------

## 一、Arrays 工具类核心特点

1. **专门操作数组**：打印、排序、查找、复制、填充、比较全都有
2. **全是静态方法**：不需要创建对象，直接 `类名.方法()`
3. **底层封装好算法**：比如排序用**快速排序**，查找用**二分查找**，不用自己写



## 二、最常用 7 个方法（课堂必掌握）

![](G:\Java se笔记\assets\Arrays数组工具类.png)



# 逐个精讲：PPT 里的 7 个核心方法

------

## 1. `public static String toString(数组)`

### 核心作用

把**一维数组**拼接成字符串，直接打印数组内容（不用自己写循环）。

### 代码示例

```java
import java.util.Arrays;

public class ArraysDemo {
    public static void main(String[] args) {
        int[] intArr = {1, 2, 3, 4, 5};
        String[] strArr = {"张三", "李四", "王五"};
        
        // 直接打印数组 → 输出的是地址（学生易错点）
        System.out.println("直接打印int数组：" + intArr);
        
        // Arrays.toString() → 输出数组内容
        System.out.println("Arrays.toString打印int数组：" + Arrays.toString(intArr));
        System.out.println("Arrays.toString打印String数组：" + Arrays.toString(strArr));
    }
}
```

### 运行结果

```
直接打印int数组：[I@15db9742
Arrays.toString打印int数组：[1, 2, 3, 4, 5]
Arrays.toString打印String数组：[张三, 李四, 王五]
```

### 易错细节

- 只能打印**一维数组**！二维数组要用 `Arrays.deepToString()`
- 基本类型数组、引用类型数组都支持
- 打印格式固定为 `[元素1, 元素2, 元素3]`，不是地址



## 2. `public static int binarySearch(数组, 查找的元素)`

### 核心作用

用**二分查找法**在数组中查找指定元素，返回元素的索引。

### 代码示例

```java
import java.util.Arrays;

public class ArraysDemo {
    public static void main(String[] args) {
        // 注意：数组必须先排序！
        int[] arr = {3, 1, 4, 2, 5};
        Arrays.sort(arr); // 先排序：[1, 2, 3, 4, 5]
        
        // 1. 查找存在的元素
        int index1 = Arrays.binarySearch(arr, 3);
        System.out.println("元素3的索引：" + index1);
        
        // 2. 查找不存在的元素
        int index2 = Arrays.binarySearch(arr, 6);
        System.out.println("元素6的返回值：" + index2);
    }
}
```

### 运行结果

```
元素3的索引：2
元素6的返回值：-6
```

### 易错细节（必考！）

1. **数组必须升序排序！** 未排序的数组用 `binarySearch` 会返回错误结果

2. 返回值规则：

   - 找到元素：返回元素的索引（≥0）

   - 未找到元素：返回 `-(插入点) - 1`

     例：`[1,2,3,4,5]` 找 `6`，插入点是 `5`，返回 `-(5)-1 = -6`

   

3. 只支持**升序数组**，降序数组不能直接用



## 3. `public static int[] copyOf(原数组, 新数组长度)`

### 核心作用

拷贝原数组，生成一个**指定长度的新数组**，支持扩容、缩容。

### 代码示例

```java
import java.util.Arrays;

public class ArraysDemo {
    public static void main(String[] args) {
        int[] oldArr = {1, 2, 3, 4, 5};
        
        // 1. 缩容：取前3个元素
        int[] newArr1 = Arrays.copyOf(oldArr, 3);
        System.out.println("缩容后的数组：" + Arrays.toString(newArr1));
        
        // 2. 扩容：长度为10，超出部分补默认值（int默认0）
        int[] newArr2 = Arrays.copyOf(oldArr, 10);
        System.out.println("扩容后的数组：" + Arrays.toString(newArr2));
    }
}
```

### 运行结果

```
缩容后的数组：[1, 2, 3]
扩容后的数组：[1, 2, 3, 4, 5, 0, 0, 0, 0, 0]
```

### 易错细节

- 底层调用 `System.arraycopy()` 实现，效率很高
- 是**浅拷贝**：如果是引用类型数组，拷贝的是对象的引用地址，不是对象本身
- 超出原数组长度的部分，会补默认值（int→0，String→null）

------

## 4. `public static int[] copyOfRange(原数组, 起始索引, 结束索引)`

### 核心作用

拷贝原数组的**指定范围**，生成新数组。

### 代码示例

```java
import java.util.Arrays;

public class ArraysDemo {
    public static void main(String[] args) {
        int[] oldArr = {1, 2, 3, 4, 5, 6, 7, 8};
        
        // 拷贝索引1~4（左闭右开：包含1，不包含4）
        int[] newArr = Arrays.copyOfRange(oldArr, 1, 4);
        System.out.println("指定范围拷贝结果：" + Arrays.toString(newArr));
        
        // 结束索引可以超过原数组长度（超出部分补0）
        int[] newArr2 = Arrays.copyOfRange(oldArr, 6, 10);
        System.out.println("结束索引超出长度的结果：" + Arrays.toString(newArr2));
    }
}
```

### 运行结果

```
指定范围拷贝结果：[2, 3, 4]
结束索引超出长度的结果：[7, 8, 0, 0]
```

### 易错细节

- **左闭右开区间**：`[起始索引, 结束索引)`，即包含起始，不包含结束
- 起始索引可以是 0，结束索引可以超过原数组长度（超出部分补默认值）
- 起始索引必须`≥`0，结束索引必须`≥`起始索引，否则会抛异常



## 5. `public static void fill(数组, 元素)`

### 核心作用

把数组的**所有元素**都设置成指定值（覆盖原数据）。

### 代码示例

```java
import java.util.Arrays;

public class ArraysDemo {
    public static void main(String[] args) {
        int[] arr = new int[5]; // 默认值[0,0,0,0,0]
        
        // 把所有元素填充为10
        Arrays.fill(arr, 10);
        System.out.println("填充后的数组：" + Arrays.toString(arr));
        
        // 补充：重载方法，填充指定范围（了解）
        Arrays.fill(arr, 1, 3, 20); // 索引1~2填充为20
        System.out.println("范围填充后的数组：" + Arrays.toString(arr));
    }
}
```

### 运行结果

```
填充后的数组：[10, 10, 10, 10, 10]
范围填充后的数组：[10, 20, 20, 10, 10]
```

### 易错细节

- 会**覆盖原数组的所有元素**，原数据会丢失（使用前注意备份）
- 支持所有数组类型，包括引用类型（比如 `String[]` 填充为 `"默认值"`）

------

## 6. `public static void sort(数组)`

### 核心作用

对数组进行**默认升序排序**。

### 代码示例

```java
import java.util.Arrays;

public class ArraysDemo {
    public static void main(String[] args) {
        int[] arr = {5, 3, 1, 4, 2};
        System.out.println("排序前：" + Arrays.toString(arr));
        
        // 默认升序排序
        Arrays.sort(arr);
        System.out.println("排序后：" + Arrays.toString(arr));
    }
}
```

### 运行结果

```
排序前：[5, 3, 1, 4, 2]
排序后：[1, 2, 3, 4, 5]
```

### 易错细节

- 基本类型数组（`int[]`/`char[]` 等）底层用**双轴快速排序**，效率很高
- 基本类型数组的 `sort()` 是**不稳定排序**，且只能升序，不能直接降序
- 会直接修改原数组，无返回值

------

## 7. `public static void sort(数组, 排序规则)`

### 核心作用

对**引用类型数组**按指定规则排序（比如降序、自定义排序）。

### 代码示例（降序排序）

```java
import java.util.Arrays;
import java.util.Comparator;

public class ArraysDemo {
    public static void main(String[] args) {
        // 注意：必须用引用类型数组（Integer[]，不能用int[]）
        Integer[] arr = {5, 3, 1, 4, 2};
        System.out.println("排序前：" + Arrays.toString(arr));
        
        // 1. 匿名内部类写法（老版本）
        Arrays.sort(arr, new Comparator<Integer>() {
            @Override
            public int compare(Integer a, Integer b) {
                return b - a; // a - b升序	b - a降序
            }
        });
        
        // 2. Lambda 写法（推荐，简化版）
        Arrays.sort(arr, (a, b) -> b - a);
        
        System.out.println("降序排序后：" + Arrays.toString(arr));
    }
}
```

### 运行结果

```
排序前：[5, 3, 1, 4, 2]
降序排序后：[5, 4, 3, 2, 1]
```

### 易错细节（必考！）

1. **只能用于引用类型数组**！`int[]` 等基本类型数组不能直接用这个重载，需要先转成 `Integer[]`

2. 比较器规则：`compare(a,b)`

   - 返回负数：`a` 在前，`b` 在后（升序：`a-b`）
   - 返回正数：`b` 在前，`a` 在后（降序：`b-a`）
   - 返回 0：不交换位置

   

3. 支持自定义排序规则（比如按字符串长度排序、按对象属性排序）