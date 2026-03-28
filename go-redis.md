# 1. 初始化项目

```shell
# 1. 创建目录
mkdir learn-redis-go
cd learn-redis-go

# 2. 初始化 Go module
go mod init learn-redis-go

# 3. 下载驱动 (这是目前最新的 v9 版本)
go get github.com/redis/go-redis/v9

#创建执行文件
touch main.go
```

# 2. go中使用数据库

在`main.go`里写入：

```go
package main

import (
	"context"
	"fmt"
	"time"

	"github.com/redis/go-redis/v9"
)

// 创建一个全局的 context，用于控制超时等
var ctx = context.Background()

func main() {
	// 1. Redis DataBase创建rdb为go与redis的连接员
	rdb := redis.NewClient(&redis.Options{
		Addr:     "localhost:6379", // 地址
		Password: "",               // 密码 (没有就留空)
		DB:       0,                // 数据库 (默认是0)
	})

	// 2. 测试连接 (PING),
	pong, err := rdb.Ping(ctx).Result()
	if err != nil {
		fmt.Println("连接失败:", err)
		return
	}
	fmt.Println("连接成功:", pong) // 应该输出 PONG

	// ------------------------------------------------
	// 实战 1: String 操作 (模拟设置一个缓存)
	// ------------------------------------------------
	// Set(ctx, key, value, expiration)
	// 这里的 10*time.Second 就是我们之前学的 EX 10
	err = rdb.Set(ctx, "my_go_key", "Hello Redis from Go!", 10*time.Second).Err()
	if err != nil {
        //退出程序
		panic(err)
	}
	fmt.Println("设置 key 成功")

	// Get(ctx, key)，数据库redis的操作，只要首字母大写，返回对象，Result为结果
	val, err := rdb.Get(ctx, "my_go_key").Result()
	if err != nil {
		panic(err)
	}
	fmt.Println("读取 key 成功:", val)

	// ------------------------------------------------
	// 实战 2: Counter 操作 (模拟文章点赞)
	// ------------------------------------------------
	// Incr(ctx, key)
	// 注意：Incr 返回的是 Int64 类型的值
	newCount, err := rdb.Incr(ctx, "article:99:likes").Result()
	if err != nil {
		panic(err)
	}
	fmt.Printf("文章当前点赞数: %d\n", newCount)
}
```

执行文件：

```shell
go run main.go
```

# 3. 数据自动持久化

redis有两种机制自动持久化：

**RDB(Redis Database)--照相机模式：**

此模式下每个一段时间自动给储存在内存中的数据自动生成复制二进制文件(通常叫dump.rdb)

优点：文件小

缺点：会丢失数据(间隔时间内输入的数据会丢失)

**AOF(Append Only File--记日记模式：**

此模式将用户执行的每一条命令记入文件中(通常是appendonly.aof)

优点：安全(1s一次)

缺点：当命令过多重启速度很慢

## 3.1找到备份文件

```shell
#查看redis配置文件中的数据目录在哪里
redis-cli CONFIG GET dir
```

```shell
#切换管理员
su -
```

```shell
cd 路径
ls -lh
#输出上面两个文件中的一或二个
```

```shell
#退出管理员
exit
```



## 3.2 开启AOF备份

```shell
redis-cli CONFIG SET appendonly yes
```

# 4. 性能优化(pipeline(管道))

加入我们要向`redis`中插入1000条数据：

**普通做法：**调用1000次`Set`

​		问题：会产生1000次RTT(网络通信)：你发送一次传输一条数据请求，redis回复一次，插入一条数据

**pipline做法：**你发送一次传输1000条数据请求，redis回复一次，插入1000条数据

```go
//在main.go主函数中添加

//普通模式
	start := time.Now()
	for i := 0; i < 100; i++ {
		key := fmt.Sprintf("user:%d", i)
		err = rdb.Set(ctx, key, "0", 0).Err()
		if err != nil {
			panic(err)
		}
	}
	fmt.Println("普通耗时：", time.Since(start))

//管道优化
	start = time.Now()
	pipe := rdb.Pipeline()
	for i := 0; i < 100; i++ {
		key := fmt.Sprintf("pipe_user:%d", i)
		pipe.Set(ctx, key, "0", 0)
	}
	_, err = pipe.Exec(ctx)
	if err != nil {
		panic(err)
	}
	fmt.Println("Pipeline 模式耗时:", time.Since(start))
```

```shell
#运行代码
go run main.go
#我们能够观察到明显的差异
```

# 5. 分布式锁(distributed lock)

和死锁同理，当两个线程来抢一个数据库资源时，会出现一些问题：当库存为一，两个线程同时调取，导致库存变为-1的错误，使用`SETNX`观察对数据库资源的抢占情况：

SETNX(Set if Not Exists):

```go
success, err := rdb.SetNX(ctx, "my_lock", "locking", 10*time.Second).Result()
```

某个线程抢到了创建任务就会创建，另一个线程发现此键值对已创建就会失败

```go
//main函数中添加

	//添加线程计数器，防止主线程已完成子线程还未执行的情况
	var wg sync.WaitGroup
	for i := 0; i < 2; i++ {
		wg.Add(1)
		go func(id int) {
			defer wg.Done()
			success, err := rdb.SetNX(ctx, "my_key", "my_val", 10*time.Second).Result()
			if err != nil {
				panic(err)
			}
			if success {
				time.Sleep(2 * time.Second)
				fmt.Println(id,"抢到了")
				rdb.Del(ctx, "my_key")
			} else {
				fmt.Println("没抢到")
			}
		}(i)
	}
	wg.Wait()
```

