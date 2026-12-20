# `__dict__` 讲解

## 是什么

`__dict__` 是 Python 每个对象都自带的一个特殊属性，它的值是一个**字典**，用来存放这个对象自己的所有属性（键值对）。

------

## 代码演示

```python
class Car:
    def __init__(self, brand, price):
        self.brand = brand
        self.price = price

c1 = Car("BMW", 500000)

print(c1.__dict__)
```

输出：

```python
{'brand': 'BMW', 'price': 500000}
```

可以看到，你在 `__init__` 里写的 `self.brand = brand`、`self.price = price`，本质上就是往这个对象的 `__dict__` 字典里存了两条数据。

