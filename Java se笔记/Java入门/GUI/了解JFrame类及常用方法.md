## Java GUI 核心：JFrame 类的常用成员方法

同学们，今天我们来学习 Java 中 GUI（图形用户界面）开发的核心 ——`JFrame`类。简单来说，`JFrame`就是 Swing 库中最基础的**顶层窗口容器**，相当于我们电脑上看到的一个个 “窗口”（比如记事本、浏览器窗口），所有的按钮、文本框等交互组件，都必须放在`JFrame`这个 “容器” 里才能显示。

### 一、JFrame 的基础认知

- `JFrame`属于`javax.swing`包，使用前需要导入：`import javax.swing.JFrame;`
- 它是一个独立的窗口，有标题栏、最小化 / 最大化 / 关闭按钮，是 GUI 程序的 “主框架”。
- 使用流程：创建 JFrame 对象 → 设置窗口属性（大小、标题、关闭行为等） → 添加组件 → 显示窗口。



### 二、常用的成员方法

**1、无参构造方法：`JFrame ()`**  

```java
// 创建一个无标题的JFrame窗口对象
JFrame frame = new JFrame();
```

作用：创建一个没有标题的空窗口，窗口此时只是在内存中创建了对象，还没有显示出来。



**2、带标题的构造方法：`JFrame (String title)`**

```java
// 创建标题为“我的第一个GUI窗口”的JFrame对象
JFrame frame = new JFrame("我的第一个GUI窗口");
```

作用：创建一个指定标题的空窗口，参数`title`就是窗口标题栏上显示的文字。



**3、`setTitle(String title)`**

```java
// 先创建窗口
JFrame frame = new JFrame();
// 给窗口设置标题
frame.setTitle("修改后的窗口标题");
```

作用：给窗口设置（或修改）标题，哪怕创建窗口时已经指定了标题，也能通过这个方法重新修改。该方法是`void`类型，没有返回值。



**4、`getTitle()`**

```java
JFrame frame = new JFrame("测试窗口");
// 获取并打印窗口标题
String currentTitle = frame.getTitle();
System.out.println("当前窗口标题：" + currentTitle); // 输出：当前窗口标题：测试窗口
```

作用：获取当前窗口的标题，返回值是`String`类型，能拿到标题栏显示的文字，常用于需要读取窗口标题的场景。



**5、窗口可见性控制：`setVisible (boolean b)`**

```java
JFrame frame = new JFrame("可见的窗口");
frame.setSize(500, 400);
frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
// 关键：设置窗口可见，否则窗口创建了也看不到，建议把setVisible写到代码的最后
frame.setVisible(true);
```

作用：设置窗口是否显示在屏幕上。`JFrame`创建后默认是隐藏的（参数传`false`），必须手动设为`true`才能看到窗口！该方法是`void`类型。



**6、`setAlwaysOnTop(boolean b)`**

作用：是**让当前 JFrame 窗口始终显示在屏幕所有窗口的最上层**，不会被其他任何窗口（比如浏览器、文件夹、记事本等）遮挡，传`true`：开启 “始终置顶” 模式，窗口永远在最上层；传`false`：关闭 “始终置顶”（默认值），窗口和普通窗口一样，会被其他窗口遮挡。



### 三、窗口大小相关方法

用来控制窗口的尺寸，是 GUI 开发中高频使用的方法：

1. **`setSize(int width, int height)`**

   作用：手动设置窗口的宽度和高度，参数`width`是宽度、`height`是高度，单位都是**像素**。该方法是`void`类型。

   ```java
   JFrame frame = new JFrame("固定大小的窗口");
   // 设置窗口宽度500像素，高度400像素
   frame.setSize(500, 400);
   ```

   

2. **`pack()`**

   作用：自动调整窗口大小，让窗口刚好能完整容纳内部所有组件（比如按钮、文本框），不用手动计算尺寸，比`setSize`更智能，实际开发中更推荐使用。该方法是`void`类型。

   ```java
   JFrame frame = new JFrame("自适应大小的窗口");
   JButton btn = new JButton("测试按钮");
   frame.add(btn); // 往窗口加一个按钮
   frame.pack(); // 窗口自动适配按钮的大小
   ```



### 四、窗口关闭行为（核心方法）：

### `setDefaultCloseOperation (int operation)`

这个方法决定点击窗口右上角 “×” 关闭按钮时，程序会执行什么操作，是`JFrame`最核心的方法之一。参数是`int`类型，我们**需要用`JFrame`类或者是使用 `WindowConstants` 接口中的静态常量来传值**，这里的 **`JFrame` 和 `WindowConstants` 之间是实现关系**，常用的静态常量有以下 4 种：

1. 传`JFrame.EXIT_ON_CLOSE`：点击关闭按钮时，直接退出整个 Java 程序（最常用，比如关闭记事本时程序直接退出）。

   

2. 传`JFrame.HIDE_ON_CLOSE`：点击关闭按钮仅隐藏窗口，窗口从屏幕上消失，但程序仍在后台运行，虚拟机不停止。（方法不进行设置默认就是`HIDE_ON_CLOSE`的值）

   

3. 传`JFrame.DISPOSE_ON_CLOSE`：当有多个界面时，需要把所有界面给关闭了，虚拟机才会停止运行。（前提是所有的窗口都是传递了`DISPOSE_ON_CLOSE`才能实现这个效果）。

   

4. 传`JFrame.DO_NOTHING_ON_CLOSE`：点击关闭按钮无任何反应（需要自己写代码处理关闭逻辑时用）。

**注意：上面的`setDefaultCloseOperation`方法可以直接传递整数0、1、2、3来代替上面的静态常量，但是不推荐，因为这在实际开发中可读性是极差的、易出错，不符合编码规范的。**



### 五、窗口位置相关方法

控制窗口在屏幕上的显示位置：

1. **`setLocation(int x, int y)`**

   作用：设置窗口左上角在屏幕上的坐标，`x`是横坐标（从屏幕左上角向右数），`y`是纵坐标（从屏幕左上角向下数），单位像素。

   示例：`frame.setLocation(200, 100); // 窗口左上角在屏幕(200,100)位置`

   

2. **`setLocationRelativeTo(null)`**

   作用：让窗口居中显示在屏幕上，参数传`null`就代表 “相对于屏幕居中”，是实际开发中最常用的居中方式。

   示例：`frame.setLocationRelativeTo(null);`