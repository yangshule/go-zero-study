# 1.git下载及配置

## 1.1 下载

```shell
sudo apt install git
```

## 1.2 配置

**配置身份：**

```shell
git config --global user.name "yangshule"
git config --global user.email "30776166675@qq.com"
```

**生成SSH:**(之后一路按回车)

```shell
ssh-keygen -t ed25519 -C "3076166675@qq.com"
```

**查看SSH:**(复制打印的内容)

```shell
cat ~/.ssh/id_ed25519.pub
```

**在github里配置：**

​		1.打开github
​		2.点击setting
​		3.找到`SSH and GPG keys`
​		4.添加密钥
​		5.保存

**检查连通性：**

```shell
ssh -T git@github.com
```

输入`yes`后弹出`Hi yangshule! You've successfully authenticated...`则成功

# 2. 添加仓库并上传

在github创建仓库

**终端执行推送命令：**

```shell
cd ~/go-web-server

# 1. 初始化 git 仓库
git init

# 2. 把所有文件加入暂存区
git add .

# 3. 提交第一个版本
git commit -m "first commit: go web server with redis"

# 4. 把分支重命名为 main (现在的标准)
git branch -M main

# 5. 关联远程仓库 (🔥注意：把下面的地址换成你刚才创建的仓库地址 SSH版)
# 格式通常是: git@github.com:你的用户名/go-web-demo.git
git remote add origin git@github.com:你的用户名/go-web-demo.git

# 6. 推送！
git push -u origin main
```

# 3. CI流水线

**创建流水线目录：**(这是机器人的工作目录)

```shell
cd ~/go-web-server
mkdir -p .github/workflows
```

**创建并编写脚本：**

```shell
cd .github/workflows
touch ci.vim
vim ci.vim
```

写入内容：

```shell
name: Go Web Server CI (持续集成)

# 1. 触发条件：当 main 分支收到 push (推送) 时触发
on:
  push:
    branches: [ "main" ]

jobs:
  # 2. 定义一个任务叫 build
  build-and-test:
    # 这个任务运行在 ubuntu 最新版虚拟机上 (GitHub 免费提供的)
    runs-on: ubuntu-latest

    steps:
    # 第一步：把你的代码从仓库里拉下来
    - name: Checkout code
      uses: actions/checkout@v4

    # 第二步：安装 Go 语言环境
    - name: Set up Go
      uses: actions/setup-go@v4
      with:
        go-version: '1.23'

    # 第三步：下载依赖 (由于是国外环境，不需要配 GOPROXY 加速，直接下很快)
    - name: Download dependencies
      run: go mod download

    # 第四步：尝试编译 Go 代码 (检查有没有语法错误)
    - name: Build Go Binary
      run: go build -v ./...

    # 第五步：尝试构建 Docker 镜像 (检查 Dockerfile 写得对不对)
    - name: Build Docker Image
      run: docker build . --file Dockerfile --tag my-go-app:latest
```

输入`:wq`保存并退出

**推送：**

```shell
# 1. 添加新文件
git add .

# 2. 提交
git commit -m "Add GitHub Actions CI workflow"

# 3. 推送 (这一步会瞬间唤醒 GitHub 的服务器)
git push
```













