# JButton 与三大监听（详细笔记版）

## 一、JButton 类（按钮组件）

### 1. 核心定义

**JButton** 是 Swing 中用于**接收用户点击操作**的交互式组件。

- 区别于 JLabel（只能显示，不能点）
- 区别于 JMenuItem（菜单内的项）

### 2. 常用构造方法

|               写法                |         说明          |
| :-------------------------------: | :-------------------: |
|            `JButton()`            | 创建一个无文字的按钮  |
|      `JButton(String text)`       | 创建一个带文字的按钮  |
|       `JButton(Icon icon)`        | 创建一个带图片的按钮  |
| `JButton(String text, Icon icon)` | 创建文字 + 图片的按钮 |

### 3. 常用设置方法

- `setText(String text)` 设置按钮文字
- `setIcon(Icon icon)` 设置按钮图标
- `setBounds(int x, int y, int w, int h)` 手动定位（需配合 `setLayout(null)`）
- `setEnabled(boolean)` 启用 / 禁用按钮 **（视觉效果上看是灰色，且无法点击、所有监听全部失效）**

### 4. 最小完整示例（显示按钮）

```java
JFrame frame = new JFrame("按钮示例");
frame.setSize(400, 300);
frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
frame.setLayout(null); // 手动布局

// 创建按钮
JButton btn = new JButton("点击我");
btn.setBounds(100, 100, 120, 30); // 位置和大小

// 添加到窗口
frame.add(btn);

frame.setVisible(true);
```



## 二、动作监听（ActionListener）—— 最常用

### 1. 作用

**监听按钮是否被点击**（只能监听鼠标点击和空格）。

### 2. 使用步骤

1. 实现接口 `ActionListener`
2. 重写方法 `actionPerformed(ActionEvent e)` 同时还可以使用`e.getSource()`方法来获取当前被操作的那个组件对象。
3. 给按钮绑定监听 `addActionListener(this)`

### 3. 代码示例

```java
import javax.swing.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

//实现ActionListener接口
public class ButtonDemo implements ActionListener {
    JButton btn;

    public static void main(String[] args) {
        new ButtonDemo().init();
    }

    void init() {
        JFrame frame = new JFrame("动作监听");
        frame.setSize(400, 300);
        //设置窗口的关闭方式
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        //取消隐藏容器的默认方式
        frame.setLayout(null);

        btn = new JButton("点我触发事件");
        //设置按钮的位置
        btn.setBounds(50, 50, 200, 30);
        //将按钮添加到隐藏容器中
        frame.add(btn);

        // 绑定监听 
        //因为addActionListener方法需要传递ActionListener接口的实现类，this就代表传递本类作为实现类，执行的是本类重写actionPerformed的方法体。
        btn.addActionListener(this);

        frame.setVisible(true);
    }

    // 重写：按钮点击后会执行这里
    @Override
    public void actionPerformed(ActionEvent e) {
        // 写点击后要做的事
        System.out.Println("按钮被点击了！");
    }
}
```

### 4. 适用场景

- 点击按钮执行功能
- 提交、确认、取消、退出等交互



## 三、鼠标监听（MouseListener）—— 监控鼠标细节

### 1. 作用

监听鼠标在组件上的所有动作（进入、离开、按下、松开、点击）。

### 2. 必须实现的 5 个方法

|             方法              |        触发时机        |
| :---------------------------: | :--------------------: |
| `mouseClicked(MouseEvent e)`  | 鼠标点击（按下并松开） |
| `mousePressed(MouseEvent e)`  |        鼠标按下        |
| `mouseReleased(MouseEvent e)` |        鼠标松开        |
| `mouseEntered(MouseEvent e)`  |    鼠标进入组件区域    |
|  `mouseExited(MouseEvent e)`  |    鼠标离开组件区域    |

### 3. 代码示例

```java
// 类名后加 implements MouseListener
public class MouseDemo implements MouseListener {
    JButton btn;

    void init() {
        JFrame frame = new JFrame("鼠标监听");
        frame.setSize(400, 300);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setLayout(null);

        btn = new JButton("鼠标移上来试试");
        btn.setBounds(50, 50, 200, 30);
        frame.add(btn);

        // 绑定鼠标监听
        btn.addMouseListener(this);

        frame.setVisible(true);
    }

    // 5个方法必须全部实现（即使不用也要空着）
    @Override
    public void mouseClicked(MouseEvent e) {
        System.out.println("鼠标点击了按钮");
    }

    @Override
    public void mousePressed(MouseEvent e) {
        btn.setText("按下中");
    }

    @Override
    public void mouseReleased(MouseEvent e) {
        btn.setText("松开了");
    }

    @Override
    public void mouseEntered(MouseEvent e) {
        btn.setText("鼠标进来了");
    }

    @Override
    public void mouseExited(MouseEvent e) {
        btn.setText("鼠标离开了");
    }
}
```

### 4. 适用场景

- 鼠标悬停效果（按钮变色、换图）
- 鼠标按下执行特殊逻辑
- 拖拽操作（需配合 MouseMotionListener）



## 四、键盘监听（KeyListener）—— 监控键盘输入

### 1. 作用

监听用户在键盘上的按键操作。

### 2. 必须实现的 3 个方法

|           方法            |          触发时机           |
| :-----------------------: | :-------------------------: |
|  `keyTyped(KeyEvent e)`   | 输入一个字符（按下 + 松开） |
| `keyPressed(KeyEvent e)`  |        键盘按键按下         |
| `keyReleased(KeyEvent e)` |        键盘按键松开         |

**`keyPressed` 和 `keyReleased`**

✅ **两个方法都拥有**：`e.getKeyCode()` 和 `e.getKeyChar()`

**`keyTyped`**

❌ **没有**`e.getKeyCode()`

✅ 只有 `e.getKeyChar()`

只有让键盘监听绑定到窗口，才能执行上面的方法中的方法体，想要键盘监听（KeyListener）绑定到`Jrame`窗口直接使用`JFrame.addKeyListener()`，那为什么不用`JFrame.getContentPane().addKeyListener()`这种写法？

答：因为键盘监听真正的生效位置是 ContentPane，但它**默认关了焦点**，所以必须手动开启。而 `JFrame.addKeyListener()` 是 Swing 自动帮你做了：

1. 转发给 ContentPane

2. 自动处理焦点

   

   → 所以你直接写就生效。

要是一定要用`JFrame.getContentPane().addKeyListener()`这种标准写法，可以通过下面的方法让容器获取并强制拿到焦点。

```java
// 2. 【关键】设置容器可以获取焦点 
容器.setFocusable(true);   

// 3. 【关键】强制让容器拿到焦点 
容器.requestFocus();

//4 . 再次执行键盘监听绑定
JFrame.getContentPane().addKeyListener(需传递实现类)
```



### 3. 获取按下的具体按键

```java
// 在 keyPressed 或 keyTyped 中
char c = e.getKeyChar(); // 获取字符
int code = e.getKeyCode(); // 获取键码（如 VK_ENTER）
```

### 4. 代码示例

```java
public class KeyDemo implements KeyListener {
    JTextField tf;

    void init() {
        JFrame frame = new JFrame("键盘监听");
        frame.setSize(400, 300);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setLayout(null);

        tf = new JTextField();
        tf.setBounds(50, 50, 200, 30);
        frame.add(tf);

        // 绑定键盘监听
        tf.addKeyListener(this);

        frame.setVisible(true);
    }

    @Override
    public void keyTyped(KeyEvent e) {
        // 输入字符时触发
        System.out.println("输入了字符: " + e.getKeyChar());
    }

    @Override
    public void keyPressed(KeyEvent e) {
        // 按下任意键时触发
        if (e.getKeyCode() == KeyEvent.VK_ENTER) {
            System.out.println("按下了回车");
        }
    }

    @Override
    public void keyReleased(KeyEvent e) {
        // 松开键时触发
    }
}
```



**键盘监听的注意点：**键盘监听不同于鼠标监听和动作监听是和按钮之类的进行绑定监听，键盘监听是同整个JFrame窗口进行监听，说准确点应该是通过getContentPane()方法得到的那个隐藏容器，对这个隐藏容器进行监听。

##### 为什么必须绑定「隐藏容器」？

1. 隐藏容器（ContentPane）**铺满整个 JFrame 窗口**，是窗口最大的底层容器；
2. 绑定它 = 监听**整个窗口**的键盘操作（无论鼠标点哪里，按键盘都触发）；
3. 如果绑定按钮 / 文本框：只有**选中该组件**时，键盘监听才生效（局限性极大）。



#### 补充：`keyTyped` 是键盘监听三个方法中**最鸡肋、实际开发几乎不用**的方法，原因非常明确，全是核心考点：

## 一、先分清三个方法的**本质区别**（必记）

1. keyPressed：监听物理按键按下

   所有按键都能触发（字母、数字、回车、空格、方向键、Ctrl、Shift、F1~F12）

2. **keyReleased**：监听**物理按键松开**

3. keyTyped：监听字符输入

   仅触发能打出文字的按键（a-z、0-9、标点符号）

------

## 二、keyTyped 被淘汰的 3 个核心原因

### 1. 识别范围极小（最大缺陷）

**不识别任何功能键**：

回车、空格、方向键、Ctrl、Shift、Alt、F 功能键 → **keyTyped 完全不响应**

而开发中 90% 的需求（回车提交、方向键控制、快捷键）都需要这些按键！

### 2. 无法获取按键码

- `keyPressed` 可以用 `e.getKeyCode()` 获取按键编码（`VK_ENTER`/`VK_UP`），精准判断按键；
- `keyTyped` **只有 `getKeyChar()`**，只能拿字符，**无法判断功能键**，灵活性极差。

### 3. 实际需求完全可替代

监听用户输入文字 → 直接用 `JTextField` 获取文本，**根本不需要用键盘监听**；

需要监听按键操作 → 直接用 `keyPressed`，全覆盖、更精准。