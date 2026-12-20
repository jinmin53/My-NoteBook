`JDialog` 是 **Swing 提供的【对话框窗口类】**，属于**顶级容器**（可以直接放组件：JLabel、JButton、图片等）。

简单说：**它就是专门用来做「弹窗」的窗口**，比如游戏的关于弹窗、提示框、设置框、登录弹窗。

###  

### JDialog 常用核心方法清单

按功能分类，方便你开发弹窗时查阅：

#### A. 基础设置与显示

| 方法                              | 作用                                                         |
| --------------------------------- | ------------------------------------------------------------ |
| **`setModal(true)`**              | **设置模态**，不关闭弹窗无法进行别的窗口操作                 |
| **`setTitle("标题")`**            | 设置标题                                                     |
| **`setSize(int w, int h)`**       | 设置窗口大小                                                 |
| **`setLocationRelativeTo(null)`** | **居中显示**。该方法和`setVisible(boolean b)`一样，尽可能写到代码末尾才生效 |
| **`setVisible(true)`**            | **显示弹窗**                                                 |
| **`setAlwaysOnTop(true)`**        | 置顶显示                                                     |
| **`setResizable(false)`**         | 禁止拉伸                                                     |
| **`getContentPane().add(组件)`**  | 获取容器                                                     |



#### B. 布局与坐标（解决你的图片位置问题）

| 方法                                        | 作用         | 避坑指南                                                     |
| ------------------------------------------- | ------------ | ------------------------------------------------------------ |
| **`setLayout(null)`**                       | **禁用布局** | 和`JFrame`一样，因为 `JDialog` 默认用 `BorderLayout`布局。禁用默认布局后 `setBounds` 才生效。 |
| **`setBounds(int x, int y, int w, int h)`** | 设置组件位置 | 只有在布局为 null 时，给 JLabel 设置这个才能移动。           |



#### C. 关闭与释放

| 方法                         | 作用           | 区别                                                         |
| ---------------------------- | -------------- | ------------------------------------------------------------ |
| **`dispose()`**              | **销毁并关闭** | **推荐使用**。释放窗口资源，彻底关闭弹窗，不影响主程序。     |
| `setVisible(false)`          | 隐藏           | 只是藏起来，资源还在，下次还能显示（适合频繁切换）。         |
| `setDefaultCloseOperation()` | 关闭行为       | 决定窗口关闭时执行什么动作，DO_NOTHING_ON_CLOSE, HIDE_ON_CLOSE, or DISPOSE_ON_CLOSE，只能从这三个中选择。 |



**JDialog 和 JFrame 底层结构几乎一致**，都有隐藏的根容器（ContentPane），所有的组件实际上是添加到这个 ContentPane 上的。

```java
// 1. 获取内容面板 (ContentPane)
Container contentPane = jDialog.getContentPane();

// 2. 添加组件 (这是标准写法)
contentPane.add(jLabel);

// 💡 简化写法：你可以直接 add，底层会自动委托给 ContentPane
jDialog.add(jLabel); 
```

