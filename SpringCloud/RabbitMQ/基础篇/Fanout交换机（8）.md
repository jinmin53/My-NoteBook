![](G:\SpringCloud\assets\Fanout交换机的介绍.png)

# Fanout 交换机详解

Fanout Exchange（扇出交换机）是 RabbitMQ 中最简单的交换机类型，核心是**广播模式**：交换机收到消息后，会将消息完整复制一份，路由到**所有和它绑定的队列**，完全忽略路由键（RoutingKey），实现一条消息、多队列同时接收。

## 核心原理

### 架构与路由规则

- 生产者（publisher）只把消息发送给 Fanout 交换机，**不需要指定路由规则。**
- 交换机收到消息后，**不做任何路由匹配**，直接把消息复制多份，原样转发给每一个和它**绑定**的队列。
- 每个队列独立接收完整消息，各自的消费者独立处理，互不干扰。



![](G:\SpringCloud\assets\Fanout交换机案例.png)

## 代码 API 说明

Spring AMQP 中发送消息的核心方法是 `rabbitTemplate.convertAndSend`，三个参数分别是：**交换机名称、路由键、消息内容**。

```java
@Test
public void testFanoutExchange() {
    // 交换机名称
    String exchangeName = "itcast.fanout";
    // 消息内容
    String message = "hello, everyone!";
    // 发送消息：Fanout模式下路由键传空字符串即可
    rabbitTemplate.convertAndSend(exchangeName, "", message);
}
```

### 关键注意点

Fanout 模式下，第二个参数**路由键写空字符串 `""` 或是`null`即可**。 因为 Fanout 交换机的机制是全量广播，根本不解析、不匹配路由键，写任何值都不会生效。

![](G:\SpringCloud\assets\Fanout交换机小结.png)