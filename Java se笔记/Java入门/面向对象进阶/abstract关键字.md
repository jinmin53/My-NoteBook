# 👩‍🏫 课堂讲解：abstract 关键字的核心作用

`abstract` 翻译过来是 “抽象的”，它是 Java 里用来定义**模板**的关键字 —— 核心作用是「强制规范子类行为，同时封装父类的通用逻辑」，主要修饰**类**和**方法**，我们一步步拆解：

------

## 🎯 先记核心：abstract 的本质

`abstract` 是为了解决 “父类只知道子类要做什么，但不知道具体怎么做” 的问题：

- 父类定义 “必须做的事”（抽象方法），但不写具体实现；
- 子类必须把这些 “必须做的事” 补全（重写抽象方法），否则没法用。

------

## 🔹 1. 修饰类：抽象类（abstract class）

### ✅ 核心信息

- **定义**：用`abstract`修饰的类就是「抽象类」；
- **关键限制**：**不能直接 new 对象（实例化）**，只能作为父类被继承；
- **核心作用**：作为子类的 “通用模板”，封装子类的公共属性 / 方法，同时留 “空白” 让子类实现。

### 🧪 代码示例（抽象类不能实例化）

```java
// 抽象类：Animal
abstract class Animal {
    // 通用属性（所有动物都有名字）
    String name;

    // 通用方法（所有动物都要吃饭，但吃法不同）
    public abstract void eat(); // 抽象方法，只有签名，没有方法体

    // 普通方法（抽象类也可以有具体实现的方法）
    public void sleep() {
        System.out.println(name + "睡觉");
    }
}

// 测试：抽象类不能new对象
public class TestAbstract {
    public static void main(String[] args) {
        // Animal a = new Animal(); // 编译报错！抽象类不能实例化
    }
}
```

------

## 🔹 2. 修饰方法：抽象方法（abstract method）

### ✅ 核心信息

- **定义**：用`abstract`修饰的方法，只有方法签名（返回值 + 方法名 + 参数），**没有方法体（{}）**；

- 强制规则：

  1. **抽象方法必须放在抽象类里；**
  2. 子类继承抽象类时，**必须重写所有抽象方法**（除非子类也是抽象类）；

  

- **核心作用**：强制子类统一实现某个行为，避免子类 “漏写” 核心逻辑。

### 🧪 代码示例（子类必须重写抽象方法）

```java
// 抽象父类
abstract class Animal {
    String name;
    // 抽象方法：只规定“动物要吃饭”，不写怎么吃
    public abstract void eat();
}

// 子类Dog：必须重写eat()，否则编译报错
class Dog extends Animal {
    public Dog(String name) {
        this.name = name;
    }

    // 必须重写抽象方法，补全具体逻辑
    @Override
    public void eat() {
        System.out.println(name + "吃骨头");
    }
}

// 子类Cat：同理，必须重写eat()
class Cat extends Animal {
    public Cat(String name) {
        this.name = name;
    }

    @Override
    public void eat() {
        System.out.println(name + "吃鱼");
    }
}

// 测试
public class TestAbstract {
    public static void main(String[] args) {
        Animal dog = new Dog("旺财");
        Animal cat = new Cat("咪咪");
        dog.eat(); // 输出：旺财吃骨头
        cat.eat(); // 输出：咪咪吃鱼
        dog.sleep(); // 继承父类的普通方法，输出：旺财睡觉
    }
}
```

------

## 📌 关键注意事项（避坑点）

1. **抽象类 ≠ 只有抽象方法**：抽象类可以有普通方法、属性、构造方法（构造方法用来给子类初始化父类属性）；
2. **抽象方法 ≠ 可有可无**：子类必须重写所有抽象方法，除非子类也加`abstract`（变成抽象子类）；
3. 冲突修饰符：
   - 抽象类 / 方法不能用`final`修饰（final 禁止继承 / 重写，和 abstract 的 “必须继承 / 重写” 冲突）；
   - 抽象方法不能用`private`修饰（private 方法不能被添加到虚方法表中，因此无法被子类访问，无法重写）；



## 最后：核心总结

*抽象类和抽象方法的注意事项*：

     ●抽象类不能实例化（不能实例化也就是不能创建该抽象类的对象，但该类的多态还是可以使用的）
    
     ●抽象类中不一定有抽象方法，有抽象方法的类一定是抽象类
    
     ●可以有构造方法（虽然不能创建抽象类的对象，但子类还是需要通过调用父类的有参和无参构造进行成员变量的赋值）
    
     ●抽象类的子类：
          1、要么重写抽象类中的所有抽象方法
          2、要么是抽象类（如果继承该抽象类的子类也是个抽象类，那么这个子类也还是需要一个孙类去进行抽象类的重写）
    
     1. 抽象类的作用是什么样的？
    
       1、抽取共性时，无法确定方法体，就把方法定义为抽象的。
       2、强制让子类按照某种格式重写。
       3、抽象方法所在的类，必须为抽象类
    
     2. 抽象类和抽象方法的格式？
    
       public abstract class 类名{}	
    
       public abstract 返回值类型 方法名 （参数列表）

