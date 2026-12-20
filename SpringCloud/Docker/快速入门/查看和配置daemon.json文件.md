# 查看 /etc/docker/daemon.json

## 1、查看文件内容

```bash
cat /etc/docker/daemon.json
```

如果文件不存在，会提示`No such file or directory`，docker 默认不一定自带这个文件，需要手动创建。

## 2、分页查看（适合内容多的时候）

```bash
less /etc/docker/daemon.json
```

按`q`退出查看。

## 3、编辑这个文件

```bash
vi /etc/docker/daemon.json
# 或者
vim /etc/docker/daemon.json
```

- 按`i`进入编辑模式
- 修改完成，`Esc`，输入`:wq`保存退出
- 不想保存退出：`:q!`

## ✅ 修改 daemon.json 之后**必须重启 docker 生效**

```bash
# 重载配置
systemctl daemon-reload
# 重启docker
systemctl restart docker
# 查看docker状态验证
systemctl status docker
```

## 4、小提醒

- json 格式非常严格，**不能有多余逗号**，写错会导致 docker 启动失败
- 示例参考（镜像加速）

```bash
{
  "registry-mirrors": ["https://xxx.mirror.aliyuncs.com"]
}
```