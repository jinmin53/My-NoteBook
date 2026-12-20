![](G:\苍穹外卖\assets\Apache POI的Maven坐标.png)



将内存中的`Excel`表格写出到本地磁盘中的代码示例：

```java
//定义写出excel表格到硬盘的方法
    public static void writeExcelInDisk() throws IOException {
        //创建Excel文件
        XSSFWorkbook excel = new XSSFWorkbook();
        //创建页，并指定该页的名称为info
        XSSFSheet info = excel.createSheet("info");
        //在info页的基础上创建行（下标从0开始，0就代表第一行，1下标代表第二行）
        XSSFRow row = info.createRow(1);
        //在第二行的第二个位置创建单元格并插入数据
        row.createCell(1).setCellValue("姓名");
        row.createCell(2).setCellValue("小明");

        //创建第三行
        row = info.createRow(2);
        //在第三行的第二个位置创建单元格，并插入数据
        row.createCell(1).setCellValue("性别");
        row.createCell(2).setCellValue("男");

        //创建字节输出流，将内存中的Excel表格写出到硬盘中
        FileOutputStream fos = new FileOutputStream(new File("G:\\MyExcel.xlsx"));

        excel.write(fos);
        
        //释放资源
        fos.close();
        excel.close();

    }
```

![](G:\苍穹外卖\assets\将内存中的Excel表格写出到本地磁盘中的代码结果.png)



读取的代码示例：

```java
	//定义读Excel表格的方法
    public static void readExcel() throws IOException {

        //创建字节输入流（指定读取G盘下的MyExcel文件）
        FileInputStream in = new FileInputStream("G:\\MyExcel.xlsx");
        //创建Excel文件对象
        XSSFWorkbook excel = new XSSFWorkbook(in);

        //获取到info页
        XSSFSheet info = excel.getSheet("info");
        //获取到最后一行的行号（指定是最后一行且有数据的行号）
        int lastRowNum = info.getLastRowNum();

        //遍历（因为我们刚才指定了是从第2行开始添加数据，所以这里的i是从1开始）
        for (int i = 1; i <= lastRowNum; i++) {
            //获取都所有有数据的行
            XSSFRow row = info.getRow(i);
            //获取到第二个单元格中的数据
            String cellValue1 = row.getCell(1).getStringCellValue();
            String cellValue2 = row.getCell(2).getStringCellValue();
            System.out.println(cellValue1 + " " + cellValue2);
        }

        //释放资源
        excel.close();
        in.close();


    }
```

