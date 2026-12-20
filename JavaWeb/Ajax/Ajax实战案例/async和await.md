通过` async 和 await `关键字可以让异步变为同步操作。

1. async 是用来**声明异步函数或是方法**的关键字

2. `await` 只能用在 `async` 修饰的函数里，它的作用是：**当后面的异步操作完成后，代码才能继续往下执行**，也就是**同步代码（指的是按照顺序执行的代码）**。

![](G:\JavaWeb\asset\async&await.png)

听不懂？那我们就对比：用 `then` 和用 `async/await` 的区别

#### 用 `then`（传统写法，异步感明显）：

```javascript
axios.get('https://...')
  .then(response => {
    // 等请求成功后，才执行这里
    this.employees = response.data.data;
  })
  .catch(error => {
    // 请求失败的处理
  });
// 注意：then 后面的代码会“先执行”，不等请求完成
console.log('这行代码会比 then 里的先执行！');
```

#### 用 `async/await`（像同步代码一样顺序执行）：

```javascript
//Vue应用实例中的methods方法
methods: {
  async search() {
  console.log('开始发送请求');
  let result = await axios.get('https://...'); // 等待请求完成
  console.log('请求完成，结果是：', result.data); // 这行一定在请求完成后执行
}
}
```

详细解释：首先 `async` 关键字表示声明当前的`search`是一个异步方法，使用`axios`的请求别名方式来向服务端的`url`地址发起异步请求操作，`await`则是等待`axios`函数的请求结果（从服务端返回的结果），当axios请求成功后会将结果赋值给 `result` 变量，然后才会继续执行下面的代码。