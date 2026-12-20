![](G:\SpringCloud\assets\es中的三种聚合.png)

# 聚合函数的使用示例：

![](G:\SpringCloud\assets\DSL聚合5.png)

![DSL聚合4](G:\SpringCloud\assets\DSL聚合4.png)

![DSL聚合3](G:\SpringCloud\assets\DSL聚合3.png)

------

![DSL聚合2](G:\SpringCloud\assets\DSL聚合2.png)

## 注意上面这种是聚合的嵌套，下面是详细解释：

```json
GET /items/_search
{
  // 1. 先筛选：只对“手机”分类的商品做聚合
  "query": {
    "term": {"category": "手机"}
  },
  // 2. size=0：不返回原始商品文档，只返回聚合结果，减少数据量
  "size": 0,
  // 3. 聚合的固定写法 aggs
  "aggs": {
    // 聚合名称：自己随便起，用来标识这个聚合，结果里会用这个名字返回
    "brand_agg": {
      // 聚合类型：terms = 按字段值分桶
      "terms": {
        // 聚合字段：按 brand 品牌字段分组
        "field": "brand"
      },
      // 子聚合：在每个品牌桶内部，再做价格统计
      "aggs": {
         // 聚合名称：price_stats
        "price_stats": {
          // 聚合类型：stats = 综合统计（最小、最大、平均、总和）
          "stats": {
            // 聚合字段：拿到每个品牌桶内部的文档中的price字段的值做统计
            "field": "price"
          }
        }
      }
    }
  }
}
```

![DSL聚合1](G:\SpringCloud\assets\DSL聚合1.png)