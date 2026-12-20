### 👩‍🏫 讲解：多态的 “小坑” + instanceof 的正确用法

我们先回顾下多态的核心优势 —— 提高代码扩展性，但凡事有两面，多态也有个 “小坑” 需要我们注意，今天就把这个坑讲透，再教大家用`instanceof`这个 “安全工具” 避坑。

------

#### ✅ 第一步：先暴露多态的 “小坑”—— 父类引用调不了子类独有方法

我们还是用熟悉的`Animal`和`Dog`举例，先看一段会报错的代码：

```java
// 父类
class Animal {
    public void show() {
        System.out.println("动物的通用行为");
    }
}

// 子类：新增了父类没有的独有方法bark()
class Dog extends Animal {
    @Override
    public void show() {
        System.out.println("狗狗的show方法");
    }
    // 子类独有方法：父类Animal里没有
    public void bark() {
        System.out.println("汪汪汪~");
    }
}

public class Test {
    public static void main(String[] args) {
        // 多态场景：父类引用指向子类对象
        Animal a = new Dog();
        a.show(); // 正常执行子类重写的方法（多态的优势）
        a.bark(); // 编译直接报错！❌
    }
}
```

#### 为什么报错？

核心原因就是我们之前讲的 “编译看左边”：

- 编译器只认`a`的声明类型（父类`Animal`），会去`Animal`类里找`bark()`方法；
- 但`Animal`里根本没有`bark()`，所以编译器直接爆红，哪怕`a`实际指向的是`Dog`对象。

这就是多态的第一个弊端：**父类引用只能调用父类中存在的方法，无法直接调用子类独有的方法**。



#### ✅ 第二步：想调用子类独有方法怎么办？—— 向下转型

有同学会说：“把父类引用转成子类类型不就行了？” 没错，这叫**向下转型**，比如：

```java
Animal a = new Dog();
// 向下转型：把Animal类型的a转成Dog类型
Dog d = (Dog) a;
d.bark(); // 能正常输出“汪汪汪~”
```

但这里有个**致命风险**：如果转型的类型和实际对象不符，会直接抛出`ClassCastException`（类型转换异常），比如：

```java
// 多态引用指向Cat对象（假设我们有Cat子类）
Animal a = new Cat();
// 错误转型：把指向Cat的a转成Dog
Dog d = (Dog) a; // 运行时直接报错！❌
```

这就像 “把一只猫硬说成是狗”，程序肯定会崩溃。



#### ✅ 第三步：安全转型的 “守护神”—— instanceof 关键字

为了避免转型异常，Java 给我们提供了`instanceof`这个工具，它的核心作用是：**判断一个对象是否是某个类（或其子类）的实例，返回布尔值（true/false）**。

##### 1. instanceof 的语法

```java
对象引用 instanceof 类名
```

比如：`a instanceof Dog` → 判断对象 `a` 是否是 `Dog` 类的直接实例，或者判断`a` 是否是 `Dog` 子类的实例。

##### 2.所以正确用法是：先判断，再转型

```java
public class Test {
    public static void main(String[] args) {
        Animal a = new Dog();
        
        // 第一步：用instanceof判断类型，避免转型错误
        if (a instanceof Dog) {
            // 第二步：判断为true，再向下转型
            Dog d = (Dog) a;
            d.bark(); // 安全调用子类独有方法
        } else {
            System.out.println("当前对象不是Dog类型，无法转型");
        }
    }
}
```

运行结果：

```java
汪汪汪~
```

如果`a`指向的是`Cat`对象，`a instanceof Dog`会返回`false`，代码会执行`else`分支，不会报错。

#### ✅ 第四步：instanceof 的核心注意点

1. 判断的是 “实际对象类型”，不是引用类型：

   - `Animal a = new Dog();` → `a instanceof Dog` → `true`（实际对象是 Dog）；
   - `Animal a = new Cat();` → `a instanceof Dog` → `false`（实际对象是 Cat）。

   

2. `instanceof` 返回 `true` 的情况：

   - 对象是该类的直接实例；

   - 对象是该类子类的实例。

     比如：`a instanceof Animal`→ 永远返回`true`（因为 `Dog` 是 `Animal` 的子类）。

     

3. **null 值判断**：任何`null`引用 `instanceof` 任何类，都返回`false`（比如`null instanceof Dog` → `false`）。

   

#### ✅ 第五步：课堂总结（核心口诀 + 注意点）

##### 1. 多态的 “小坑”+ 解决方案

> 父类引用调子类独有方法 → 先判断（instanceof），再转型（向下转型），不判断就转型 → 必踩坑！

##### 2. instanceof 的作用

- 做 “类型安检”，避免向下转型时出现`ClassCastException`；
- 语法简单，记住 “对象 instanceof 类名”，返回 true/false。

##### 3. 开发中的最佳实践

- 只要用到向下转型，必须先写`instanceof`判断；
- 不要过度使用向下转型 —— 如果频繁需要调子类独有方法，说明多态的使用场景可能不合适。