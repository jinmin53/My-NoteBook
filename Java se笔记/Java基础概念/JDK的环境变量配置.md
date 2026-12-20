**前提：在安装JDK的某一个版本后，JDK会自动配置环境变量，例如最常用的javac和java、jshell、javaw但实际上还不止这些开发工具，只不过上述提到的四种用的最多，而其它工具被简化了并没有被配置，所以要想用更完整的开发工具一定要手动配置环境变量。**



第一步：删除系统变量中java为我们配置好的path路径。

第二步：在系统变量创建JAVA_HOME，变量名是你所想要使用JDK版本的路径，例如：E:\Development\JDK。

第三步：在path中创建 %JAVA_HOME%\bin。

第四步：在cmd中运行java -version和javac -version，没问题即环境变量配置成功。



注意：假设我现在使用的是JDK 17的版本，现在我想下调到 JDK 13，这个时候JAVA_HOME的路径就要修改成 JDK 13的路径了，同时path也可能要进行修改。