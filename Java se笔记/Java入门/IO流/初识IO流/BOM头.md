# BOM 头

BOM（Byte‑Order Mark）字节顺序标记，是写在文本文件最开头的一组特殊字节。

1. UTF‑16、UTF‑32：BOM 用来标识字节是大端 / 小端，是设计所需。
2. **UTF‑8 本身没有字节序问题，不需要 BOM**；但 Windows 记事本保存 UTF‑8 文件时，会默认追加 3 字节 BOM：`0xEF 0xBB 0xBF`。

## Java 字节输入流为什么要注意 BOM 头

1. `FileInputStream`是原始字节流，只会原样读取全部字节，**不会自动识别、丢弃 BOM 字节**。
2. 这 3 个 BOM 字节解码后生成肉眼不可见的特殊字符`\uFEFF`，会混入字符串。
3. 该隐形字符会造成：字符串`equals`比对失败、JSON/XML 解析异常、业务判断出错。

> 注意：Java 的`InputStreamReader`也**不会自动剔除 UTF‑8 的 BOM**，需要代码手动判断并跳过开头 3 个字节，或是将文件保存为不带有BOM的形式。