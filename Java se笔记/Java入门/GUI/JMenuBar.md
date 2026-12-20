`JMenuBar`不能单独用，必须配合`JMenu`（菜单）和`JMenuItem`（菜单项），这里简单讲基础用法，让你能完整写出菜单栏：

- `JMenu`：代表菜单栏中的一个 “菜单”（比如 “文件”），构造方法**`JMenu(String text)`**（text 是菜单名称，比如 “文件 (F)”）；
- `JMenuItem`：代表菜单下的 “菜单项”（比如 “新建”“保存”），构造方法**`JMenuItem(String text)`**；
- `JMenu`也有`add(JMenuItem item)`方法，用来添加菜单项。

![](G:\Java se笔记\assets\JMenuBar示意图.png)

**用一句话概括这个层级（类似于搭积木）：**

`JMenuItem` → 放进 `JMenu` → 放进 `JMenuBar` → 通过`setJMenuBar()`绑定到 `JFrame`或者是`JFrame的子类`。

注意：**`JMenuItem → JMenu`和`JMenu → JMenuBar` 这两步是用`add()`方法添加；但 `JMenuBar → JFrame` / 子类 这一步不是用`add()`，而是用专属的`setJMenuBar()`方法**。

JMenuItem 默认已经有自己的鼠标监听器和事件处理机制。当你添加自定义的 MouseListener 时，它会与 Swing 内置的事件处理冲突，导致菜单项无法正常响应点击（无法执行MouseListener中的抽象方法）。**所以对于 JMenuItem 的点击事件，应该使用 ActionListener 而不是 MouseListener。这是 Swing 的标准做法。**

