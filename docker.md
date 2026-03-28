# 0. 安装docker

```shell
sudo apt install docker.io -y
```

启动：

```shell
sudo systemctl start docker
```

设置自启动：

```shell
sudo systemctl enable docker
```

默认情况下，只有root能操控`Docker`，我们可以给用户赋权:

```shell
sudo usermod -aG docker $USER
```



# 1. 打包和运行

## 1.1 打包

切换到`go-web-server`目录，创建`Dockerfile`文件

```shell
cd ~/go-web-server
touch Dockerfile
```

编辑`Dockerfile`

```shell
# 1. 选择地基：我们要在一个这就装好了 Go 语言环境的 Linux 上开始干活
# 官方提供的 Go 语言基础镜像，版本 1.23 (或者用 latest)
FROM golang:1.23

# 2. 设定工作目录：这就好比在容器里执行了 cd /app
WORKDIR /app

# 3. 搬运物资：把当前宿主机目录下的所有文件（.）拷贝到容器里的当前目录（.）
# 也就是把 main.go 和 go.mod 拷进去
COPY . .

# 4. 下载依赖（如果有的话）：虽然我们没用第三方库，但这是标准动作
RUN go mod download

# 5. 编译代码：在容器内部把 Go 代码编译成二进制可执行文件
# -o my-server 意思是把生成的文件命名为 my-server
RUN go build -o my-server main.go

# 6. 声明端口：告诉 Docker 这个程序会用 8080 端口
# 这只是一个声明，方便以后看，实际开端口在启动时还要指定
EXPOSE 8080

# 7. 启动命令：当集装箱跑起来的时候，默认执行什么命令？
# 这里就是运行刚才编译好的二进制文件
CMD ["./my-server"]
```

构建镜像(**文件夹内容修改后应重新从这开始**)：

```shell
sudo docker build -t go-web-demo .
```

出现`success build ...`即成功

## 1.2 下载超时

如遇下载超时问题：

```shell
sudo nano /etc/docker/daemon.json
```

写入内容：

```json
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://docker.nju.edu.cn",
    "https://mirror.baidubce.com"
  ]
}
```

`ctrl+o`+`enter`保存，`ctrl+x`退出

重启服务和配置文件：

```shell
sudo systemctl daemon-reload
sudo systemctl restart docker
```

## 1.3 运行容器

```shell
# -d: 后台运行 (Detach)，不要卡住我的终端
# -p 8080:8080: 端口映射。把宿主机的 8080 映射到容器里的 8080
# --name my-running-app: 给这个运行的容器起个名字
# go-web-demo: 用哪个镜像来启动
sudo docker run -d -p 8080:8080 --name my-running-app go-web-demo
```

检查活跃的容器的状态:

```shell
sudo docker ps
```

# 2. docker 的管理(手动)

**删除旧容器：**

```shell
sudo docker rm -f my-running-app
```

**查看日志：**

```shell
sudo docker logs -f my-running-app
#类似于tail的日志追踪
```

浏览器访问`http://192.168.158.199:8080/`会出现日志

**进入容器内部：**

```shell
# -it :交互模式(interactive+TTY)
# /bin/bash 我要在里面打开一个bash
sudo docker exec -it my-running-app /bin/bash
```

**停止容器：**

```shell
sudo docker stop my-running-app
```

**删除容器：**

```shell
sudo docker ps -a
#查看所有容器
sudo docker rm my-running-app
#删除
```

# 3. docker compose(自动管理)

## 3.1 自动安装

```shell
sudo curl -SL "https://github.com/docker/compose/releases/download/v2.23.3/docker-compose-linux-x86_64" -o /usr/local/bin/docker-compose
```

## 3.2 手动安装

下载好文件到当前目录后：

```shell
sudo mv docker-compose-linux-x86_64 /usr/local/bin/docker-compose
#移动到程序目录
sudo chmod +x /usr/local/bin/docker-compose
#赋予执行权限，告诉linux这是一个程序
```

验证安装：

```shell
docker-compose version
```

## 3.3 执行

创建可执行文件`.yml`

```shell
touch docker-compose.yml
```

写入：

```yaml
version: '3.8'  # 语法版本

services:  # 这里列出你要启动的所有服务

  # 服务 1: 你的 Go Web 程序
  my-go-app:
    build: .        # 告诉它：就在当前目录找 Dockerfile 现做
    ports:
      - "8080:8080" # 端口映射：外部8080 -> 内部8080
    container_name: go-web-container
    depends_on:     # 依赖关系：
      - my-redis    # 意思是：等 Redis 启动了，再启动我

  # 服务 2: Redis 数据库 (直接拉取官方镜像)
  my-redis:
    image: redis:alpine  # 使用轻量级的 alpine 版本
    container_name: redis-container
    ports:
      - "6379:6379"      # Redis 的默认端口
```

执行：

```shell
sudo docker-compose up -d
```

查看记录：

```shell
sudo docker compose ps
```

## 3.4 使用redis存储数据

**安装go的redis驱动：**

```shell
go env -w GOPROXY=https://goproxy.cn,direct
#切换下载源
go get github.com/redis/go-redis/v9
```

修改`main.go`文件

```go
package main

import (
	"context"
	"fmt"
	"net/http"
	"github.com/redis/go-redis/v9" // 引入 Redis 库
)

// 创建一个全局的 Redis 客户端变量
var rdb *redis.Client
var ctx = context.Background()

func initRedis() {
	// 初始化连接
	rdb = redis.NewClient(&redis.Options{
		// 🔥 重点！这里不要写 127.0.0.1，要写 docker-compose.yml 里的服务名
		Addr:     "my-redis:6379", 
		Password: "", // 没有设置密码
		DB:       0,  // 使用默认 DB
	})
}

func helloHandler(w http.ResponseWriter, r *http.Request) {
	// 1. 每次访问，让 Redis 里的 "visit_count" 加 1
	// Incr 是原子操作，并发安全
	count, err := rdb.Incr(ctx, "visit_count").Result()
	
	if err != nil {
		fmt.Fprintf(w, "Redis 连接失败: %v", err)
		return
	}

	// 2. 打印日志到后台
	fmt.Printf("收到请求: %s, 当前是第 %d 位访客\n", r.RemoteAddr, count)

	// 3. 返回给浏览器
	fmt.Fprintf(w, "Hello! You are visitor number: %d\n", count)
	fmt.Fprintf(w, "I am powered by Go + Redis in Docker!")
}

func main() {
	// 启动前先连 Redis
	initRedis()

	http.HandleFunc("/", helloHandler)
	fmt.Println("Server is starting on port 8080...")
	
	err := http.ListenAndServe(":8080", nil)
	if err != nil {
		fmt.Println("Error:", err)
	}
}
```

修改Dockerfile配置，加速构建(修改`Dockerfile`文档)：

```dockerfile
# ... (前面的 FROM 不变)

WORKDIR /app

# 🔥【新增这一行】在容器内部也开启国内加速
ENV GOPROXY=https://goproxy.cn,direct

COPY . .

RUN go mod download

# ... (后面的 RUN go build ... 不变)
```

执行：

```shell
# --build 意思是：启动前，检查一下代码有没有变，有变就重新构建镜像
sudo docker-compose up -d --build
```

浏览器打开：

```txt
http://localhost:8080/
```

发现每次计数器+2而不是+1，代表着发送了两次请求，浏览器会发送数据请求和图标请求，而我们函数中是对所有请求计数



