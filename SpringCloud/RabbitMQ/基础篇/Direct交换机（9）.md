![](G:\SpringCloud\assets\Direct交换机.png)

# Direct 交换机详解

Direct Exchange（直连交换机）是 RabbitMQ 中最常用的**定向路由**交换机，核心逻辑是**基于路由键的精确匹配投递**：消息只会投递到「绑定键（BindingKey）与消息路由键（RoutingKey）完全相等」的队列，实现精准的消息分发。

------

## 核心路由规则

Direct 交换机的工作遵循三个核心规则：

1. **队列绑定指定 BindingKey**：每一个队列和交换机绑定的时候，都要设置一个明确的 BindingKey（绑定键），相当于给队列贴一个 “接收标签”。 对应图中：queue1 的绑定键是 `blue`，queue2 的绑定键是 `yellow`。
2. **发送消息指定 RoutingKey**：生产者发消息时，必须指定消息的 RoutingKey（路由键），相当于给消息贴一个 “投递标签”。
3. **精确匹配投递**：交换机收到消息后，只会把消息路由给 **BindingKey 和 RoutingKey 完全一致** 的队列，不匹配的队列完全收不到。

对应图中的投递效果：

- 发送 RoutingKey = `blue` 的消息 → 只投递给 queue1，consumer1 处理
- 发送 RoutingKey = `yellow` 的消息 → 只投递给 queue2，consumer2 处理 二者互不干扰，实现精准的定向分发。

![](G:\SpringCloud\assets\Direct交换机案例.png)

### 对应代码写法

和 Fanout 模式不同，Direct 模式下 `convertAndSend` 的第二个参数必须传具体的路由键：

```java
@Test
public void testDirectExchange() {
    // 交换机名称
    String exchangeName = "hmall.direct";
    // 定向投递到 blue 对应的队列
	rabbitTemplate.convertAndSend(exchangeName, "blue", "这是blue的消息");
	// 投递 red，两个绑定了red的队列都会收到
	rabbitTemplate.convertAndSend(exchangeName, "red", "这是red的消息");
}
```

补充：队列和交换机之间可以绑定多个`RoutingKey`。（可以参考在线讲义）

![](G:\SpringCloud\assets\Direct交换机小结.png)