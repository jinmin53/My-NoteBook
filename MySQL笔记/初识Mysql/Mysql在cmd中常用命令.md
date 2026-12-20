### 1. 退出 MySQL 命令行

```
exit;  -- 或 quit;
```

### 2. Windows MySQL 服务操作（CMD 管理员执行）

```
-- 启动服务
net start mysql

-- 停止服务
net stop mysql

-- 查看服务状态
sc query mysql

-- 查看当前版本
mysql --version
```

### 3. MySQL 8.0 修改密码（官方推荐）

```
ALTER USER 'root'@'localhost' IDENTIFIED BY '123456';
flush privileges;
```

### 4. 刷新权限（改密码 / 权限后必执行）

```
flush privileges;
```



![](G:\MySQL笔记\assets\Mysql连接指令.jpg)

注：`[]`内为可选参数，当不指定`-h`时默认是本机`localhost`,`-p`默认指定是3306。