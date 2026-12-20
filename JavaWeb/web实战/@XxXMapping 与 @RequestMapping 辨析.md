### `实际开发中我们不会写@RequestMapping(value = "/emps",method = RequestMethod.DELETE)`

### `而是直接写成@DeleteMapping("/emps")`

Spring 为所有 HTTP 方法都提供了对应的简写注解：

- `@GetMapping` → GET 查询
- `@PostMapping` → POST 新增
- `@PutMapping` → PUT 修改
- `@DeleteMapping` → DELETE 删除

### 可读性高，一眼识别请求方式

如看到 `@DeleteMapping`，不用往后找属性，**一眼就知道这个接口处理 DELETE 删除请求**。

如果写`@RequestMapping`，你需要阅读后面的`method`属性，才能知道请求类型，团队协作阅读代码效率低。