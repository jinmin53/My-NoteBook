![](G:\SpringCloud\assets\基于Java代码实现数据搜索.png)

![](G:\SpringCloud\assets\QueryBuilders构建DSL查询参数.png)

![](G:\SpringCloud\assets\基于Java代码解析DSL查询回来的结果.png)

![](G:\SpringCloud\assets\QueryBuilders构建精确查询和范围查询.png)

![QueryBuilders构建单字段和多字段查询](G:\SpringCloud\assets\QueryBuilders构建单字段和多字段查询.png)

![](G:\SpringCloud\assets\BoolQueryBuilder.png)

代码演示**（简单查询）**：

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
    void testMatchAll() throws IOException {
        //创建请求对象
        SearchRequest request = new SearchRequest("items");
        //指定查询类型是什么（如 matchAll、match 等）
        request.source().query(QueryBuilders.matchAllQuery());
        //发起请求
      SearchResponse response = restHighLevelClient.search(request, RequestOptions.DEFAULT);
		
        SearchHit[] hits = response.getHits().getHits();

        //转json格式并进行输出
        for (SearchHit hit : hits) {
            String source = hit.getSourceAsString();
            System.out.println("source = " + source);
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



**布尔查询：**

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
    void testBoolSearch() throws IOException {
        //创建请求对象
        SearchRequest request = new SearchRequest("items");
        //创建布尔查询
        BoolQueryBuilder boolQueryBuilder = new BoolQueryBuilder();
        //搜索关键字为脱脂牛奶
        boolQueryBuilder.must(
            	//参与打分，精确匹配
                QueryBuilders.matchQuery("name","脱脂牛奶")
        );

        //品牌必须是德亚
        boolQueryBuilder.filter(
            	//不参与打分，精确匹配
                QueryBuilders.termQuery("brand","德亚")
        );

        //价格必须低于300
        boolQueryBuilder.filter(
            	//不参与打分，范围匹配
                QueryBuilders.rangeQuery("price").lt(30000)
        );

        //组装DSL参数
        request.source().query(boolQueryBuilder);

        //发起请求
      SearchResponse response = restHighLevelClient.search(request, RequestOptions.DEFAULT);

        //获取结果
        SearchHit[] hits = response.getHits().getHits();
        for (SearchHit hit : hits) {
            String source = hit.getSourceAsString();
            System.out.println("source = " + source);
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

