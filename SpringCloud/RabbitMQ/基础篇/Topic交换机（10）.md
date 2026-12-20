![](G:\SpringCloud\assets\Topic交换机.png)

# Topic 交换机详解

Topic Exchange（主题交换机）是 RabbitMQ 中最灵活的路由交换机，在 RoutingKey 路由的基础上，引入了**点分隔的多级单词结构 + 通配符模糊匹配**能力，可以实现更灵活的消息分类订阅，是业务复杂场景下最常用的交换机类型。

------

## 核心路由规则与通配符

### 基础格式约定

Topic 模式下，消息的 RoutingKey 和队列的 BindingKey 都采用**「多个单词 + 点号分隔」**的层级结构，比如 `china.news`、`japan.weather`，一般格式为「业务域。事件类型」，可以无限分级。

### 两个通配符规则

绑定队列时，BindingKey 可以使用通配符来模糊匹配一类路由键，这是 Topic 模式的核心：

- `*`（星号）：**严格匹配 1 个单词**，位置固定，多一个、少一个单词都无法匹配。

- `#`（井号）：**匹配 0 个或多个单词**，不限长度，通常用来匹配前缀或后缀。

- 举个具体投递例子：发送一条 RoutingKey = `china.news` 的消息

  - queue1（`china.#`）匹配 ✅
  - queue2（`japan.#`）不匹配 ❌
  - queue3（`#.weather`）不匹配 ❌
  - queue4（`#.news`）匹配 ✅

  最终这条消息会同时投递给 queue1 和 queue4，两个消费者各自处理。

![](G:\SpringCloud\assets\Topic交换机案例.png)

![](G:\SpringCloud\assets\Topic交换机小结.png)