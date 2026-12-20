![](G:\SpringCloud\assets\基于Java代码实现es的排序和分页（8）.png)

如果排序字段有多个，可以继续链式编程调用：

```java
request.source().sort("price", SortOrder.ASC).sort("sold",SortOrder.DESC);
```

解释：按照字段`price`进行升序排序，如果`price`的值一样则按照`sold`字段进行降序排序。

![](G:\SpringCloud\assets\基于Java代码实现高亮显示.png)

![](G:\SpringCloud\assets\高亮结果的结果解析api.png)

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
    void testHighlightSearch() throws IOException {
        //创建请求对象
        SearchRequest request = new SearchRequest("items");
        //查询指定关键字
        request.source().query(QueryBuilders.matchQuery("name", "脱脂牛奶"));
        //让查询出来的关键字高亮显示
        request.source().highlighter(
                SearchSourceBuilder.highlight()
                        .field("name")
            			// 可以不指定标签 <em></em>高亮依旧生效，因为默认值就是<em></em>
                        //.preTags("<em>")
                        //.postTags("</em>")
        );

        //发起请求
      SearchResponse response = restHighLevelClient.search(request, RequestOptions.DEFAULT);

        //获取结果
        SearchHit[] hits = response.getHits().getHits();
        for (SearchHit hit : hits) {
            //拿到高亮的结果
            Map<String, HighlightField> map = hit.getHighlightFields();
            String highlightName = map.get("name").getFragments()[0].toString();
            System.out.println("highlightName = " + highlightName);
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