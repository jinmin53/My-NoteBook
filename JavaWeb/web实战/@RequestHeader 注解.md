@RequestHeader 注解**核心作用就是获取指定请求头的值**。

## 基本用法

写在 Controller 方法的参数上，指定要取哪个请求头：

```java
@GetMapping("/items")
public List<ItemDTO> queryItems(
        // 获取请求头Authorization 对应的值赋值给 token 参数
        @RequestHeader("Authorization") String token,
        // 获取请求头X-User-Id 对应的值赋值给 userId 参数
        @RequestHeader("X-User-Id") Long userId
) {
    // 直接用 token 和 userId 就行
}
```