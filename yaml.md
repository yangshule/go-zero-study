# 0. 各种名词

Docker(Docker Engine):工业园区

Container(容器):园区里的厂房，如go、mysql...

docker-compose:园区招商局局长，只需要一份规划书(docker-compose.yaml)，然后`docker-compose up`，就能够将厂房建好、网线连好、环境变量配好

# 1. 基础语法

yaml是配置文件，此处暂只与docker-compose相关，关系的是ports(端口映射)、enviroment(环境变量)、depends_on(启动顺序)、networks(内部局域网)

## 1.1 端口映射

对于一种端口有两个数据，我们要知道哪些是主机的，哪些是容器的。遵循**左外右内**

```yaml
ports:
  - "8888:80"   # 左边 8888 是你的电脑，右边 80 是容器内部
  - "3306:3306" # 左右一样，纯粹是为了方便记忆
```

容器是一个黑盒，端口是盒上的洞，可以通过管子连接主机端口和容器端口(端口映射)

**提示：**在生产环境中，数据库通常不写ports，因为这样会暴露给外网。同一个docker-compose里，容器之间不需要端口映射就能相互访问

**只由前端和后端需要暴露端口**

## 1.2 内部局域网

当你敲下`docker-compose up`时，docker会创建一个虚拟局域网将此yaml文件中所有容器连接此局域网。

此网络自带解析，比如说我们需要访问mysql，不需要像`172.19.0.1`写地址，只要`mysql`就行

## 1.3 环境变量

```yaml
mysql:
  image: mysql:8.0
  environment:
    MYSQL_ROOT_PASSWORD: root  # 官方 MySQL 镜像特有的环境变量
    MYSQL_DATABASE: gozero     # 启动时自动建库
```

当容器启动时，mysql会检查环境里有没有叫`MYSQL_ROOT_PASSWORD`的变量，如果有，就使用它来初始化root账号的密码

root一般使用`${DB_PASSWORD}`代替

**我应该设置哪些环境变量？**

打开官方网站查询

1.打开Docker官方仓库[hub.docker.com](https://hub.docker.com/)

2.输入像使用的软件，如mysql

3.点击带有"guides"标志的结果

4.在页面中寻找**Enviroment Variable**章节，里面有必填和选填

## 1.4 启动顺序

```yaml
greet-api:
  build: .
  depends_on:
    - mysql
    - redis
#告诉docker compose启动顺序：mysql redis 此程序
```

**注意：**depends_on只保证启动顺序，不保证启动完成顺序，**容器启动需要内部初始化**

# 2. Volumes(数据卷/挂载)

在修改代码后重新构建需很多时间，使用`volumes`让它直接投影，无需重新构建

修改`docker-compose.yaml`:

```yaml
version: '3'

services:
  greet-api:
    build: .
    ports:
      - "8888:8888"
    depends_on:
      - mysql
      - redis
    # 👇 新增这块魔法代码 👇
    volumes:
      # 左边：你电脑上的相对路径 (zero-demo/greet/etc)
      # 右边：容器内部的绝对路径 (WORKDIR /app 下的 etc)
      # Docker，请帮我把宿主机的 ./greet/etc 目录，和容器里的 /app/etc 目录强行绑定
      - ./greet/etc:/app/etc
    restart: always

  # ... mysql 和 redis 保持不变 ...
```

构建项目(挂载volumes):

```shell
# 强制重新构建并启动，让 Volumes 挂载生效
sudo docker-compose up -d --build
```

在这之后，我们不需要执行`sudo docker-compose up --build`编译整个镜像，只需要重启此容器：

```shell
sudo docker restart greet-api
```

# 3. 日志排错

监听：

```shell
sudo docker-compose logs -f greet-api
```

