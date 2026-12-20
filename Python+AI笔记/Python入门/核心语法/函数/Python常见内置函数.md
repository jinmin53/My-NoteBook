# Python 常见内置函数（小白版，挑最常用的）

内置函数就是不需要 import，直接就能拿来用的函数。

## 1. 类型相关

- `type(对象)`：查看数据类型

```python
print(type(10))
print(type("abc"))
```

- `int(值)`：转整数
- `float(值)`：转浮点数
- `str(值)`：转字符串
- `list(可迭代对象)`：转列表
- `tuple(可迭代对象)`：转元组
- `set(可迭代对象)`：转集合

## 2. 数学计算

- `abs(x)`：求绝对值

```python
print(abs(-9)) # 9
```

- `max(序列)`：最大值
- `min(序列)`：最小值
- `sum(序列)`：求和
- `round(数字, 小数位数)`：四舍五入

```python
print(round(3.1415,2)) # 3.14
```

## 3. 序列相关

- `len(序列)`：获取长度（元素个数）

```python
len([1,2,3]) # 3
len("hello") # 5
```

- `range(起始,结束,步长)`：生成数字序列（之前学过）
- `sorted(序列)`：排序，**返回新序列，不会改原数据**

```python
lst = [5,1,3]
print(sorted(lst))
```

## 4. 输入输出

- `print()`：打印输出
- `input()`：接收用户输入，返回字符串

## 5. 布尔判断

- `bool(值)`：转为布尔 True / False

> 空字符串、0、空列表、空元组、空集合、None 都会得到 False

## 6. 其他高频

- `enumerate(序列)`：遍历的时候同时拿到索引和元素，for 循环很常用

```python
lst = ["a","b"]
for idx,val in enumerate(lst):
    print(idx, val)
```

- `zip(序列1,序列2)`：把多个序列的元素两两配对打包

```python
a = [1,2]
b = ["x","y"]
print(list(zip(a,b)))
```

- `id(对象)`：查看变量内存地址

------

简单总结： 内置函数不用导入，直接调用。 区分一个关键点：`sorted()`是内置函数；而列表`.sort()`是**列表的方法**，不是内置函数。