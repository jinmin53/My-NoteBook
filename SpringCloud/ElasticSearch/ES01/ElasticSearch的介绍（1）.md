![Lucene](G:\SpringCloud\assets\Lucene.png)

![](G:\SpringCloud\assets\Elasticsearch的介绍.png)

## Elasticsearch 是什么

Elasticsearch（简称 ES）是一款**分布式全文搜索引擎与数据分析引擎**，底层基于 Apache Lucene 构建。它把 Lucene 复杂的底层搜索能力封装起来，对外提供简单易用的 RESTful 接口，核心能力是海量数据的全文检索、结构化查询和实时聚合分析。

简单理解：它是专门用来做「搜索」和「数据分析」的**存储引擎**，和 MySQL 这类关系型数据库互补 ——MySQL 擅长事务型精准存储，ES 擅长模糊搜索、全文检索、海量数据的统计分析。

### 发展历史

- 2004 年，开发者 Shay Banon 基于 Lucene 开发了早期的搜索框架 Compass。
- 2010 年，Shay Banon 彻底重写了 Compass，将其命名为 Elasticsearch，定位为**分布式搜索引擎**。
- 发展至今，它已经成为全球最主流的搜索与分析引擎，广泛应用在互联网、运维、大数据等领域。

### 核心优势

1. **分布式架构，水平扩展**：支持集群部署，数据分片存储，节点可以横向扩容，轻松承载 PB 级海量数据。
2. **RESTful 接口，跨语言通用**：所有操作都通过 HTTP 接口完成，任何编程语言都能调用，学习和接入成本低。
3. **近实时搜索**：数据写入后秒级即可被检索到，适合实时性要求高的场景。
4. **能力全面**：同时支持全文检索、结构化查询、聚合统计、地理位置搜索、向量搜索等多种能力。

![](G:\SpringCloud\assets\ELK.png)