# Cookie 与 Session 角色对比

|          |      Cookie      |     Session      |
| :------: | :--------------: | :--------------: |
| 存储位置 | 浏览器（客户端） | 服务器（服务端） |
|   角色   |       载体       |       仓库       |

- Cookie 是载体：它负责在浏览器和服务器之间传递数据，像一个小信封来回送
- Session 是仓库：数据存在服务器内存中，浏览器根本接触不到 Session 里的内容

它们俩是配合工作的：

1. 服务器创建 Session 后，会把 Session 的编号（如 JSESSIONID=abc123）通过 Cookie 发给浏览器
2. 浏览器后续请求时，通过 Cookie 把这个编号带回来
3. 服务器根据编号找到对应的 Session，取出里面的数据

所以更准确地说：Session 是存数据的地方，Cookie 是传递 Session 编号的载体。