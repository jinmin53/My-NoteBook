![](G:\SpringCloud\assets\RestClient聚合示例.png)

![](G:\SpringCloud\assets\RestClient聚合结果解析.png)

```java
public class ESSearchTest {

    private RestHighLevelClient restHighLevelClient;

    //初始化，指定es的地址
    @BeforeEach
    public void init() {
        restHighLevelClient = new RestHighLevelClient(RestClient.builder(
                HttpHost.create("http://192.168.19.129:9200")
        ));
    }

    //测试连接
    @Test
    public void testConnect() {
        System.out.println(restHighLevelClient);
    }

    @Test
    void testAggregation() throws IOException {
        //创建请求对象
        SearchRequest request = new SearchRequest("items");
        //构建聚合参数和查询条件
        request.source().query(QueryBuilders.matchAllQuery());
        //不需要返回文档信息
        request.source().size(0);
        request.source().aggregation(
                AggregationBuilders
                        .terms("brand_aggs")
                        .field("brand")
                        .size(10)
        );

        //发起请求
      SearchResponse response = restHighLevelClient.search(request, RequestOptions.DEFAULT);
        //获取结果并解析
        Terms brand_aggs = response.getAggregations().get("brand_aggs");
        //获取到buckets
        List<? extends Terms.Bucket> buckets = brand_aggs.getBuckets();
        for (Terms.Bucket bucket : buckets) {
            //获取其文档数量
            long docCount = bucket.getDocCount();
            //获取其分组字段
            String key = bucket.getKeyAsString();
            System.out.println("key = " + key);
            System.out.println("docCount = " + docCount);
        }

    }

    //释放资源
    @AfterEach
    public void release() throws IOException {
        if (restHighLevelClient != null) {
            restHighLevelClient.close();
        }
    }
}
```

![](G:\SpringCloud\assets\RestClient聚合代码运行结果.png)

