# 0.概念

redis是一个巨大的map，所有的数据通过key-value存取，key永远是字符串，value则是四种数据结构

# 1. 安装

**SSH安装：**

```shell
sudo apt install openssh-server
```

**redis安装并启动：**

```shell
sudo apt install redis-server
sudo service redis-server start
```

# 2. cli

**进入交互环境：**

```shell
redis-cli
```

​	**1.查看交互信息：**

```shell
INFO server
```

​	**2.查看内存使用：**

```shell
INFO memory
```

​	**3.检查配置：**

```shell
CONFIG GET databases
```

# 3. 字符串

## 3.1 基础读写

进入cli模式后：

```shell
# 设置值 (SET key value)
SET user:1001:email "zhangsan@example.com"

# 获取值 (GET key)
GET user:1001:email

# 检查 key 是否存在 (EXISTS key) -> 返回 1 代表存在，0 代表不存在
EXISTS user:1001:email

# 删除 key (DEL key)
DEL user:1001:email
```

这里使用`:`来模拟层级，防止数据乱套(实际就是字符串，只是我们把它当作层级)

## 3.2 过期时间(TTL)

mySQL很难实现对数据寿命的处理，redis却很容易

```shell
# 设置一个只有 10 秒寿命的 key (SET key value EX seconds)
SET code:login "8848" EX 10

# 马上查看剩余寿命 (TTL = Time To Live)
TTL code:login
# (你应该会看到一个数字，比如 8 或 7)，表示剩余秒数
#如果过期，返回-2
#永不过期，返回-1

# ... 等待 10 秒后再执行 ...
GET code:login
# (你应该看到 (nil)，表示数据已经没了)
```

## 3.3 原子计数器

存进去的是字符串，若其可以转化为数字，则redis可以对其进行加减法：

```shell
# 先初始化浏览量
SET article:5:views 0

# 来了一个人阅读，增加 1 (INCR key)
INCR article:5:views

# 又来了 10 个人，直接增加 10 (INCRBY key increment)
INCRBY article:5:views 10

# 看看结果
GET article:5:views
```

# 4. list

## 4.1 插入数据

底层实现是双向链表(左右开口)

```shell
# L = Left (左边/头部), R = Right (右边/尾部)

# 从左边塞入一个任务 (LPUSH key value)
LPUSH todo_list "eat"
# (返回 1，表示列表长度为 1)

# 再从左边塞入一个
LPUSH todo_list "sleep"
# (现在列表是: "睡觉" -> "吃饭"，因为睡觉是后来的，插队到了最左边)

# 从右边（尾部）塞入一个
RPUSH todo_list "code"
# (现在列表是: "睡觉" -> "吃饭" -> "打代码")
```

## 4.2 查看数据

LRANGE(list range)

```shell
# 查看所有元素
# 0 代表第一个，-1 代表倒数第一个（这是一个很方便的黑魔法）
LRANGE todo_list 0 -1
```

## 4.3 弹出数据

```shell
LPOP todo_list
#从左边弹出数据
```

RPOP为从右边弹出数据

# 5. hash

你需要创建 3 个 key，比如 `user:1:name`, `user:1:age`, `user:1:balance`。这会导致 key 非常多，管理起来很乱。所以诞生了hash存法

## 5.1 存入对象

```shell
HSET user:100 name "GuaNiu" age "25" balance "100"
```

## 5.2 获取字段

```shell
HGET user:100 name
#获取name

HGETALL user:100
#获取全部信息
```

## 5.3 修改

```shell
# 只有年龄增加 1
HINCRBY user:100 age 1

# 只有名字改了
HSET user:100 name "SuperGuaNiu"

#删除age
HDEL user:100 age

#删除全体
DEL user:100

# 看看现在的样子
HGETALL user:100
```

# 6.集合

无序数组，会自己去重

## 6.1 添加

```shell
# SADD = Set Add (集合添加)
# 也是以 S 开头，代表 Set

# 往 "抽奖箱" 里放入用户
SADD lottery_box "User_A"
SADD lottery_box "User_B"
SADD lottery_box "User_A"  <-- 注意这里又加了一次 A

# 查看里面有谁 (SMEMBERS)
SMEMBERS lottery_box
```

## 6.2 求交集

```shell
# 1. 准备数据
SADD friends:me "User_A" "User_B" "User_C"
SADD friends:goddess "User_B" "User_C" "User_D"

# 2. 求交集 (SINTER = Set Intersection)
SINTER friends:me friends:goddess
```

# 7. ZSet

和set一样，元素不能重复，但是每个元素关联一个分数，redis会自动根据分数排序，默认从小到大

## 7.1 添加数据

```shell
# 语法: ZADD key score member [score member ...]
# 注意：先写分数，再写名字

ZADD languages 100 "Java"
ZADD languages 95 "Go"
ZADD languages 80 "Python"
```

## 7.2 遍历

```shell
# 查看所有 (0 -1)
ZRANGE languages 0 -1

# 给 Go 加上 10 分
ZINCRBY languages 10 "Go"

# 查看前三名 (0 2) 并且显示分数 (WITHSCORES)
ZREVRANGE languages 0 2 WITHSCORES
```

