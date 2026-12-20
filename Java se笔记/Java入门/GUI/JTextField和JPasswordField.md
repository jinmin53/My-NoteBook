# JTextField 完整详细笔记

## 一、类基础信息

### 1. 全类名

```
javax.swing.JTextField
```

### 2. 继承体系

```
java.lang.Object
    ↳ java.awt.Component
        ↳ java.awt.Container
            ↳ javax.swing.JComponent
                ↳ javax.swing.text.JTextComponent
                    ↳ javax.swing.JTextField
```

属于**Swing 单行文本输入组件**，是文本输入体系的基础组件。

### 3. 核心定义

用于**接收用户单行文本输入**的交互式 Swing 组件，仅支持**单行输入**（不支持换行），是 GUI 中最常用的输入组件之一。

------

## 二、常用构造方法

|                       构造方法                       |                      功能说明                      |
| :--------------------------------------------------: | :------------------------------------------------: |
|                    `JTextField()`                    |      创建一个**空内容、默认宽度**的单行文本框      |
|              `JTextField(String text)`               |             创建**带初始文本**的文本框             |
|              `JTextField(int columns)`               | 创建**指定列数宽度**的空文本框（列数决定视觉宽度） |
|        `JTextField(String text, int columns)`        |       创建**带初始文本 + 指定列数**的文本框        |
| `JTextField(Document doc, String text, int columns)` |      基于自定义文档模型创建文本框（进阶用法）      |

------

## 三、核心常用方法（必背，按功能分类）

### 1. 文本操作方法（最核心）

|                  方法                   |                       作用                        |
| :-------------------------------------: | :-----------------------------------------------: |
|           `String getText()`            |   **获取用户输入的所有文本内容**（开发最常用）    |
|       `void setText(String text)`       |         设置文本框显示内容（赋值 / 清空）         |
|      `void setEditable(boolean b)`      | 设置是否可编辑：`true`可输入（默认），`false`只读 |
|         `boolean isEditable()`          |               判断文本框是否可编辑                |
|           `void selectAll()`            |                全选文本框内的内容                 |
| `void replaceSelection(String content)` |                  替换选中的文本                   |

### 2. 尺寸与布局方法

|                   方法                    |                      作用                       |
| :---------------------------------------: | :---------------------------------------------: |
|      `void setColumns(int columns)`       |        设置文本框的列数（控制默认宽度）         |
|            `int getColumns()`             |                 获取文本框列数                  |
| `void setBounds(int x,int y,int w,int h)` | 手动设置位置和宽高（需父容器`setLayout(null)`） |
|      `Dimension getPreferredSize()`       |                获取组件最佳尺寸                 |

### 3. 状态控制方法

|              方法               |                       作用                       |
| :-----------------------------: | :----------------------------------------------: |
|  `void setEnabled(boolean b)`   | 启用 / 禁用组件：`false`变灰，不可输入、不可交互 |
|      `boolean isEnabled()`      |                 判断组件是否可用                 |
|  `void setVisible(boolean b)`   |                显示 / 隐藏文本框                 |
| `void setBorder(Border border)` |        给文本框设置边框（同 JLabel 用法）        |



问：`JTextField(int columns)`中的参数`columns`指定的是文本框的长度还是指该文本框中最多能输入多少个字符？

答：**`columns` 只控制文本框的【视觉显示宽度】，绝对不是限制最多输入的字符数！**

## 参数 `columns` 的真正含义

1. **定义**：列数，根据组件字体的**平均字符宽度**，计算文本框在界面上的显示长度

2. 效果

   - `new JTextField(10)` → 界面上**能显示约 10 个字符的宽度**
   - 输入超过 10 个字符时，**内容不会被截断**，会自动横向滚动显示

   

3. **本质**：纯**UI 视觉属性**，和输入限制没有任何关系

------



# JPasswordField 完整详细笔记（密码输入框，继承自 JTextField）

这是**专门用于密码 / 敏感信息输入**的 Swing 组件，**完全继承 JTextField**，核心区别是**隐藏输入明文**，是登录界面必用组件，笔记覆盖所有考点、用法、核心区别。

------

## 一、基础信息

1. 全类名

   `javax.swing.JPasswordField`

2. 继承关系

   `JTextField` → `JTextComponent` → `JComponent`

   ✨ 本质：带密码隐藏功能的 JTextField

3. 核心定义

   单行密码输入框，输入内容不显示明文（默认显示圆点 ●），用于保护用户隐私（密码、验证码等敏感信息）。

------

## 二、核心特点（必背）

1. 继承 JTextField 所有功能（单行输入、监听、尺寸设置、焦点等）；
2. **自动隐藏输入内容**，默认回显字符：`●`；
3. **安全优化**：官方**废弃了 `getText()`**，提供更安全的 `getPassword()`；
4. 可**自定义回显字符**（如 `*`、`#`）；
5. 仅支持单行输入，不可换行。

------

## 三、常用构造方法

（和 JTextField 几乎完全一致）

|                  构造方法                  |         功能说明         |
| :----------------------------------------: | :----------------------: |
|             `JPasswordField()`             |       创建空密码框       |
|       `JPasswordField(int columns)`        | 创建**指定宽度**的密码框 |
|       `JPasswordField(String text)`        |  创建带默认内容的密码框  |
| `JPasswordField(String text, int columns)` |   默认内容 + 指定宽度    |

示例：

```
// 创建宽度为20列的密码框
JPasswordField pwdField = new JPasswordField(20);
```

------

## 四、核心方法（分 独有方法 + 继承方法）

### 1. 独有方法（⭐ 最核心，考试 / 开发必用）

|            方法            |                     作用                     |
| :------------------------: | :------------------------------------------: |
|   `char[] getPassword()`   | **获取密码**（返回字符数组，安全，官方推荐） |
| `void setEchoChar(char c)` |      **自定义回显字符**（替换默认的 ●）      |
|    `char getEchoChar()`    |            获取当前使用的回显字符            |
|   `boolean echoIsSet()`    |            判断是否开启了密码隐藏            |
|  `setEchoChar((char) 0)`   |         **显示明文**（取消隐藏字符）         |
|     `setEchoChar('•')`     |         **恢复密文**（默认圆点隐藏）         |

### 2. 继承自 JTextField 的方法（直接用）

|          方法          |          作用           |
| :--------------------: | :---------------------: |
| `setText(String text)` | 设置密码内容 / 清空密码 |
| `setEditable(boolean)` |     设置是否可编辑      |
| `setEnabled(boolean)`  |   启用 / 禁用（变灰）   |
|  `setBounds(x,y,w,h)`  |    手动设置位置大小     |
|    `requestFocus()`    |    自动获取光标焦点     |
|     `setBorder()`      |        设置边框         |