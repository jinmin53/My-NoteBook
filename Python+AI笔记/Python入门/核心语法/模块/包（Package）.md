![](G:\Python+AI笔记\assets\包的介绍.png)

![](G:\Python+AI笔记\assets\包的导入方式.png)

![特殊变量all](G:\Python+AI笔记\assets\特殊变量all.png)

# Python 包（Package）讲解

## 一、什么是包

包本质就是一个**文件夹**，里面存放多个 `.py` 模块文件。 这个文件夹里必须有一个 `__init__.py` 文件，用来标识 "这是一个 Python 包，不是普通文件夹"。

包的作用：当模块文件越来越多的时候，用包来**归类管理**，避免文件名冲突。

举例结构：

```
utils/              ← 这就是一个包（文件夹名 = 包名）
├── __init__.py     ← 包的标识文件
├── my_fun.py       ← 模块1
├── my_var.py       ← 模块2
└── my_config.py   ← 模块3
```

------

## 二、核心规律：import 导入的是什么，调用时就写什么

这是最关键的一句话，记住这个规律，五种导入方式就都懂了：

> **import 后面写了几层路径，调用时就要写完整几层；from...import... 把后面的东西直接拿过来，调用时就省略前面的路径。**

下面用 `utils` 包里的 `my_fun.py`（里面有个函数叫 `log_separator1`）来逐一演示。

------

## 三、五种导入方式 + 调用方式

### 写法 1：`import 包名.模块名`

```python
import utils.my_fun
```

导入的是：**整个模块**，但它的 "全路径" 是 `utils.my_fun`。

调用时必须写完整路径：

```python
utils.my_fun.log_separator1()
```

> 原因：你只 import 了 `utils.my_fun` 这个模块对象，Python 不知道你想直接用 `my_fun` 这个名字，所以每次调用都得带上 `utils.` 前缀。

------

### 写法 2：`from 包名 import 模块名`

```python
from utils import my_fun
```

导入的是：**模块 `my_fun` 本身**，直接拿到当前作用域。

调用时就不用写 `utils.` 了：

```python
my_fun.log_separator1()
```

> 原因：from...import 的意思就是 "把 utils 里面的 my_fun 拿出来，让我直接用 my_fun 这个名字"。

------

### 写法 3：`from 包名 import *`

```python
from utils import *
```

导入的是：包里面 `__init__.py` 文件中 `__all__` 列表指定的所有模块。

比如 `__init__.py` 里写了：

```python
__all__ = ["my_fun", "my_var"]
```

那么 `*` 就代表把 `my_fun` 和 `my_var` 这两个模块都拿过来。

调用方式和写法 2 一样：

```python
my_fun.log_separator1()
my_var.xxx
```

> 注意：没有 `__all__` 的时候，`from 包名 import *` 默认只导入包本身定义的名字，不会自动把所有模块都拿出来。

### 写法 4：`from 包名.模块名 import 功能名`

```python
from utils.my_fun import log_separator1
```

导入的是：**模块里面的函数 / 变量本身**，直接拿到当前作用域。

调用时连模块名都不用写了，直接用函数名：

```python
log_separator1()
```

> 原因：from...import 的终点是 `log_separator1` 这个函数，Python 直接把这个函数拿给你，你不用再通过模块名去调用。

------

### 写法 5：`from 包名.模块名 import *`

```python
from utils.my_fun import *
```

导入的是：`my_fun` 模块里面所有的公开函数和变量。

调用时直接写函数名：

```python
log_separator1()
```

> 和写法 4 一样，只不过 `*` 代表把模块里所有功能都拿过来，不用逐个写名字。

![](G:\Python+AI笔记\assets\包的小结.png)