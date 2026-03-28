# 1.基础语法

## 1.1 主要指令

以盖房子为例

1.**FORM**

作用：指定基础镜像。必须是第一条非注释指令

**选择地基**:`FROM ubuntu:22.04` 或 `FROM golang:1.22-alpine`

2.**WORKDIR**

作用：类似`cd`命令，若文件夹不存在则会创建

**切换工作目录**：`WORKDIR /app`,注意要使用绝对路径

3.**COPY**

作用：将主机的文件复制到容器中

语法：`COPY <本地路径> <绝对路径>`

4.**RUN**

作用：在镜像构建阶段(docker build)执行linux命令，会把结果固化在docker中

**盖房子要干的活**

如：`RUN apt-get update && apt-get install -y vim`或`RUN go build -o app`

5.**ENV**

作用：设置容器的系统环境变量

如：`ENV TZ=Asia/Shanghai`

6.**EXPOSE**

作用：仅为**声明**，告诉读此dockerfile文件的人此程序监听了某个端口

如：`EXPOSE 8888`

7.**CMD**

作用：容器启动(`docker run`)时默认执行的命令。若有多个，只有最后一个生效

**房子盖好后的第一件执行的事**

如：`CMD ["./greet-api", "-f", "etc/greet-api.yaml"]`

8.**ENTRYPOINT**

作用：和`CMD`类似，但是更强，不会被覆盖

## 1.2 任务

假设你现在是一个前端工程师，你写了一个简单的静态网页，目录结构如下：

Plaintext

```
my-website/
├── index.html     (网页文件)
└── styles.css     (样式文件)
```

**任务需求：** 请你使用 Nginx（一个非常流行的 Web 服务器）作为基础镜像，写一个 Dockerfile，把你的网页打包成一个镜像。

**提示 (Cheat Sheet)：**

1.  Nginx 的官方基础镜像叫 `nginx:alpine`。
2.  Nginx 默认存放网页的容器内路径是 `/usr/share/nginx/html`。
3.  Nginx 默认监听 80 端口。

答案：

```dockerfile
FROM nginx:alpine

WORKDIR /usr/share/nginx/html

#这里是一次性包含多个文件，不用一个一个的COPY
COPY ./ .

EXPOSE 80
```

若要真实构建，还需要执行：

```shell
# -t 表示 tag（给镜像起个名叫 my-website）
# 最后的 . 代表在当前目录寻找 Dockerfile
sudo docker build -t my-website .

# -d 后台运行
# -p 8080:80 把你电脑的 8080 端口，接通到容器的 80 端口
sudo docker run -d -p 8080:80 my-website
```

然后使用浏览器访问`http://localhost:8080`就可以(将localhost改为详细的ip)
