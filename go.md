# 1. go的配置

```shell
go mod init file	#file为当前总文件夹名称
#会配置一个go.mod文件
```

# 2. go语法

## 2.1 变量

**变量的声明：**

```go
//var x int
const a int = 10
var b = 10
```

**格式化字符串：**

```go
//Sprintf 根据格式化参数生成格式化的字符串并返回该字符串
//Printf 根据格式化参数生成格式化的字符串并写入标准输出
var target_url=fmt.Sprintf(url,stockcode,enddate)//不打印，只返回应该打印的
fmt.Println(target_url)//打印
fmt.Printf(url, stockcode, enddate)//打印
```

**类型：**

```go
complex64 //32位师叔和虚数
complex128 //64...
uintptr	//指针类型
```

**变量声明：**

```go
var a, b, c = 1, "a", 2e8
//若没有初始化，值默认为零值
//可用于函数的多返回值

val := 1	//只能在函数体中出现
//等同于
var val int
val = 1

// 这种因式分解关键字的写法一般用于声明全局变量
var (
    vname1 v_type1
    vname2 v_type2
)

//局部变量声明后必须使用，全局变量除外
```

**swap:**

```go
a, b = b, a

_, b = 5, 7
//_为空白标识符(只写变量)，使5被抛弃
```

## 2.2 **常量：**

```go
//可以是bool 数字、字符串
const a string = "abc"
const b = 10	//可以省略类型

//常量可以用len(), cap(), unsafe.Sizeof()函数计算表达式的值。常量表达式中，函数必须是内置函数
```

**iota:**

iota，特殊常量，可以认为是一个可以被编译器修改的常量。

iota 在 const关键字出现时将被重置为 0(const 内部的第一行之前)，const 中每新增一行常量声明将使 iota 计数一次(iota 可理解为 const 语句块中的行索引)。

```go
    const (
            a = iota   //0
            b          //1
            c          //2
            d = "ha"   //独立值，iota += 1
            e          //"ha"   iota += 1
            f = 100    //iota +=1
            g          //100  iota +=1
            h = iota   //7,恢复计数
            i          //8
    )
```

## 2.3 选择语句

**switch:**

```go
//两种方法
   var grade string = "B"
   var marks int = 90
   switch marks {
      case 90: grade = "A"
      case 80: grade = "B"
      case 50,60,70 : grade = "C"
      default: grade = "D"  
   }

   switch {
      case grade == "A" :
         fmt.Printf("优秀!\n" )    
      case grade == "B", grade == "C" :
         fmt.Printf("良好\n" )      
      case grade == "D" :
         fmt.Printf("及格\n" )      
      case grade == "F":
         fmt.Printf("不及格\n" )
      default:
         fmt.Printf("差\n" );
```

**type switch:**对类型进行switch

```go
switch x.(type){
    case type:
       statement(s);      
    case type:
       statement(s); 
    /* 你可以定义任意个数的case */
    default: /* 可选 */
       statement(s);
}
```

**fallthrough:**使用 fallthrough 会强制执行后面的 case 语句，fallthrough 不会判断下一条 case 的表达式结果是否为 true。

```go
    switch {
    case false:
            fmt.Println("1、case 条件语句为 false")
            fallthrough
    case true:
            fmt.Println("2、case 条件语句为 true")
            fallthrough
    case false:
            fmt.Println("3、case 条件语句为 false")
            fallthrough
    case true:
            fmt.Println("4、case 条件语句为 true")
    case false:
            fmt.Println("5、case 条件语句为 false")
            fallthrough
    default:
            fmt.Println("6、默认 case")
    }
/*
2、case 条件语句为 true
3、case 条件语句为 false
4、case 条件语句为 true
*/
```

**select语句：**作用于通道，在准备好的通道中随机选择执行

## 2.4 循环语句

**for:**

```go
for init; condition; post { }
```

**while:**

```go
for condition { }
```

**while(1):**

```go
for {}
```

**for-each range:**

```go
for i,j := range s {}
//i是索引，j是元素值
```

## 2.5 函数

**参数全部为形参**

```go
func max(num1, num2 int) int {
   /* 声明局部变量 */
   var result int

   if (num1 > num2) {
      result = num1
   } else {
      result = num2
   }
   return result
}
```

可以传指针作为实参：

```go
/* 定义交换值函数*/
func swap(x *int, y *int) {
   var temp int
   temp = *x    /* 保持 x 地址上的值 */
   *x = *y      /* 将 y 值赋给 x */
   *y = temp    /* 将 temp 值赋给 y */
}
```

以函数作为实参：

```go
func main(){
   getSquareRoot := func(x float64) float64 {
      return math.Sqrt(x)
   }

   fmt.Println(getSquareRoot(9))

}
```

# 3. 数组和切片

## 3.1 数组：

```go
// 声明一个长度为3的int数组
var a [3]int 
a[0] = 10
```

## 3.2 **切片：**

**(对数组的引用，没有固定长度)**

```go
// 方法1: 直接声明 (nil slice)
var s []int 

// 方法2: 使用 make 函数 (推荐)
// make([]Type, len, cap) -> 分配内存
//len为当前元素个数，cap为容量
s2 := make([]int, 3, 5) // 长度为3，容量为5

// 方法3: 字面量
s3 := []int{1, 2, 3}
```

**二维：**

```go
	//第一种
	var grid [][]int
	grid = make([][]int, 3)
	for i := 0; i < len(grid); i++ {
		grid[i] = make([]int, 4)
	}
	fmt.Print(grid)

	//第二种
	grid := [][]int{
		{1,2,3,4},
		{4},
		{65},
		{13},
	}
```



**append:**

```go
var numbers []int

numbers = append(numbers, 1) 
numbers = append(numbers, 2, 3, 4)

fmt.Printf("len=%d cap=%d slice=%v\n", len(numbers), cap(numbers), numbers)
// 输出: len=4 cap=4 slice=[1 2 3 4] (cap可能会根据系统策略变大，比如变成4或8)
```

**切片获取和内存分配：**

```go
arr := []int{0, 1, 2, 3, 4, 5}
s := arr[1:4] // 取索引 1 到 3 (左闭右开) -> [1, 2, 3]

arr[1] = 999 
// arr 变成 [0, 999, 2, 3, 4, 5]
```

# 4. Defer

(延迟执行语句)

**作用：**将紧跟在`defer`后的函数调用推迟到当前函数执行结束时才执行，有多个时，按照LIFPO(栈)的顺序执行

```go
	fmt.Println("1. 开始")

    defer fmt.Println("2. 我是第一个defer")
    defer fmt.Println("3. 我是第二个defer")

    fmt.Println("4. 结束")
	//1 4 3 2
```

**功能：**1.提前写`free()`和`f.close()`防止内存泄漏

​			2.互斥锁：

```go
func safeIncrement() {
    mu.Lock()
    defer mu.Unlock() // 哪怕中间函数崩溃了，锁也会解开，防止死锁
    
    count++
    // ...复杂逻辑...
}
```

易错点：(语句放在最后执行，但是参数提前捕获)

```go
	a := 10
    defer fmt.Println("Defer里的 a:", a) // 此时 a = 10，已经被捕捉了

    a = 20
    fmt.Println("Main里的 a:", a)
```

# 5. map

**初始化：**

```go
	//第一种
	mp := make(map[string]int)

	//第二种
	mp1 := map[int]string{
		1: "gfd",
		2: "sfg",
	}
	fmt.Println(mp)
	fmt.Println(mp1)
```

**增删改查：**

```go
	//插入/修改
	mp["name"] = "aaa"
	mp["age"] = "10"
	mp["name"] = "bbb"

	//获取
	fmt.Println(mp["name"])

	//删除
	delete(mp, "age")
```

**不存在返回零值与值为0：**

```go
	mp := make(map[string]string)

	mp["name"] = "afd"

	val, is_1 := mp["name"]
	//map取值会返回两个结果：值,是否存在
	if is_1 {
		fmt.Println(val)
	}

```

**map遍历不保证有序：(大数据)**

为防止程序依赖便利顺序，go中map设计为无序

# 6. 结构体

go没有类，但有更加强大的结构体

```go
//字段名首字母大写表示public,否则为private
//作用域为是否是同一个包
type Person struct {
	Name string
	age  int
	Tags []string
}

func main() {
	//初始化方式1
	p1 := Person{
		Name: "a",
		age:  1,
		Tags: []string{"peo", "ll"},
	}

	//方式2
	p2 := Person{"b", 10, []string{"Sgf", "sg"}}

	//方式3
	var p3 Person
	p3.Name = "agg"

	fmt.Println(p1, p2, p3)
}
```

**只有public成员在导出为JSON时会被读取！！！**

**结构体方法：**go不将方法写在结构体里面，而是通过接收者来绑定：

```go
// 这种写法是 "值接收者"：只读，修改 p 不会影响原对象
func (p Person) printInfo() {
	fmt.Printf("Name: %s, Age: %d\n", p.Name, p.age)
}

// (p *Person) 叫做 "指针接收者"：可读可写 (推荐默认用这个)
func (p *Person) birthday() {
	p.age++ // 修改生效
}
```

**构造函数：**go没有构造函数，使用的是普通函数，统一命名为`New~`

错误并利用多返回值返回：

```go
// 返回 (*Student, error)
func NewStudentSafe(id int, name string) (*Student, error) {
    if id < 0 {
        // 构造失败，返回 nil 和错误信息
        return nil, fmt.Errorf("非法ID: %d", id)
    }
    
    // 构造成功，error 返回 nil
    return &Student{ID: id, Name: name}, nil
}

func main() {
    // 使用逗号 ok 写法处理构造结果
    s, err := NewStudentSafe(-5, "Jack")
    if err != nil {
        fmt.Println("初始化失败:", err)
        return
    }
    
    fmt.Println("初始化成功:", s.Name)
}
```

**默认参数go实现(Functional Options Pattern)：**

第opts是不同位置的实现函数的数组

```go
type Student struct {
    ID   int
    Name string
}

//定义Option为参数为student指针的函数的指针
// 定义一个函数类型，它接受 *Student 指针
type Option func(*Student)

// 默认构造函数，只传必要参数
func NewStudent(name string, opts ...Option) *Student {
    // 1. 先设置默认值
    s := &Student{
        Name: name,
        ID:   100, // 默认 ID
    }

    // 2. 遍历用户传入的修改函数，依次执行
    for _, opt := range opts {
        opt(s) // 把 s 的指针传进去修改
    }

    return s
}


func WithID(id int) Option {
    // 返回一个闭包函数
    return func(s *Student) {
        s.ID = id
    }
}

func main() {
    // 用法 1: 使用默认 ID
    s1 := NewStudent("Alice") 
    
    s2 := NewStudent("Bob", WithID(999))
}
```

# 7.接口(interface)

在go中多态不需要说明，只需要声明一个接口:

```go
package main

import "fmt"

// 1. 定义接口
// 只要能 "Pay"，不管是啥，我都认
type Payer interface {
    Pay(amount int)
}

// ---------------------------

// 2. 定义支付宝
type Alipay struct {
    Uid string
}

// Alipay 实现了 Pay 方法
// 注意：没有写 "implements Payer"！完全解耦！
func (a *Alipay) Pay(amount int) {
    fmt.Printf("支付宝扣款: %d 元 (用户: %s)\n", amount, a.Uid)
}

// ---------------------------

// 3. 定义微信
type WeChatPay struct {
    OpenId string
}

// WeChatPay 也实现了 Pay 方法
func (w *WeChatPay) Pay(amount int) {
    fmt.Printf("微信扣款: %d 元 (ID: %s)\n", amount, w.OpenId)
}

// ---------------------------

// 4. 多态函数
// 参数是 Payer 接口类型，不是具体的结构体
func Checkout(p Payer, money int) {
    // 编译器会检查：传入的 p 是否有 Pay() 方法？
    p.Pay(money)
}

func main() {
    ali := &Alipay{Uid: "123"}
    wx := &WeChatPay{OpenId: "abc"}

    // 此时发生了隐式转换：*Alipay -> Payer
    Checkout(ali, 100) 
    
    // 此时发生了隐式转换：*WeChatPay -> Payer
    Checkout(wx, 200)
}
```

**空接口：**`any`

```go
func PrintAnything(v any) {
    fmt.Println(v)
}

func main() {
    PrintAnything(1)
    PrintAnything("hello")
    PrintAnything(&Alipay{})
}
```

**类型断言：**

```go
func Handle(v any) {
    // 语法: value, ok := 接口变量.(目标类型)
    
    // 尝试转回支付宝
    //v.(*Alipay)强制将v转化为Alipay,返回值与是否成功
    if ali, ok := v.(*Alipay); ok {
        fmt.Println("发现支付宝用户:", ali.Uid)
    } else if s, ok := v.(string); ok {
        fmt.Println("只是一个字符串:", s)
    } else {
        fmt.Println("未知类型")
    }
}
```

# 8. 并发/协程(goroutines)

各个协程都是同步进行，当其发生堵塞时才暂时停止

**sync.WaitGroup三板斧**

`Add(n)`计数器+n，有n个任务要跑,

`Done`()计数器-1,

`Wait`()若计数器不为0的阻塞当前协程,然后让协程工作

**作用为标记协程而不是标记任务！！**

```go
package main

import (
    "fmt"
    "sync" // 需要引入 sync 包
    "time"
)

func main() {
    // 定义一个等待组
    // 注意：Go 中的 Struct 声明后直接可用（零值可用），内部计数器默认为 0
    var wg sync.WaitGroup

    // 模拟启动 3 个协程
    for i := 0; i < 3; i++ {
        // 【关键点 1】: Add 必须在 go 关键字之前调用！
        
        wg.Add(1)//标记一个协程
        go func(id int) {
            // 【关键点 2】: 使用 defer 保证函数结束时一定调用 Done
            defer wg.Done()

            fmt.Printf("协程 %d 开始干活...\n", id)
            time.Sleep(time.Second) // 模拟耗时
            fmt.Printf("协程 %d 干完了\n", id)
        }(i)
    }

    fmt.Println("Main: 等待所有协程结束...")
    
    // 【关键点 3】: 阻塞在这里，直到计数器变为 0
    wg.Wait()
    
    fmt.Println("Main: 全部结束，退出")
}
//Main: 等待所有协程结束...
//协程 2 开始干活...
//协程 1 开始干活...
//协程 0 开始干活...
//协程 0 干完了
//协程 2 干完了
//协程 1 干完了
//Main: 全部结束，退出
```

# 9. 通道(channel)

>   "Don't communicate by sharing memory, share memory by communicating."

```go
// 声明并初始化一个传递 int 的通道
ch := make(chan int)

// 发送 (Send): 箭头指向 channel，表示数据流进去
ch <- 10 

// 接收 (Receive): 箭头从 channel 指出来，表示数据流出来
x := <- ch
```

## 9.1 **默认的channel**

没有缓冲区导致：

**发送方阻塞：**当我执行`ch <- 10`时，另一头没有执行`<- ch`我会卡在这一行

**接收方阻塞：**当我执行`x := <- ch`时，如果管子里是空的，我会一直卡在这一行



```go
package main

import "fmt"

func main() {
    // 1. 创建通道
    ch := make(chan int)

    // 2. 启动子协程 (发送方)
    go func() {
        fmt.Println("子协程: 开始计算...")
        // 模拟繁重工作
        result := 1 + 1 
        
        fmt.Println("子协程: 准备发送结果...")
        ch <- result // 【阻塞点】如果 main 还没运行到接收那一行，子协程会卡在这里
        fmt.Println("子协程: 发送完毕")
    }()

    fmt.Println("Main: 我先睡会儿...")
    // time.Sleep(time.Second) // 你可以试着解开这行注释，观察子协程是不是真的卡住了

    // 3. 主协程 (接收方)
    val := <-ch // 【阻塞点】如果子协程还没发，Main 会卡在这里等待
    fmt.Println("Main: 收到结果:", val)
}
```

在同一协程中使用通道会导致死锁：

```go
func main() {
    ch := make(chan int)
    
    // 这里的 main 协程试图往里塞数据，但是没有"别人"在另一头接
    // main 协程就把自己阻塞死了，程序崩溃
    ch <- 1 
    // fatal error: all goroutines are asleep - deadlock!
}
```

## 9.2 有缓冲区的

只要邮箱不满，就不会发生发射方堵塞；只要邮箱不空，就不会发生接收方堵塞

```go
// 创建一个容量为 3 的通道
ch := make(chan int, 3)

// 因为有缓冲，这几行代码不会阻塞，也不会报错
ch <- 1
ch <- 2
ch <- 3

// ch <- 4 // 这一行会阻塞！因为缓冲区满了 (3/3)

fmt.Println(<-ch) // 取出 1，缓冲区变成 (2/3)
```

## 9.3 遍历和关闭

```go
func main() {
    ch := make(chan int, 2)
    
    go func() {
        for i := 0; i < 5; i++ {
            ch <- i
        }
        // 重点：必须关闭！
        // 如果不关闭，下面的 range 循环读完 4 之后，会认为"可能还有"，
        // 然后就会一直阻塞等待新数据，导致死锁。
        close(ch) 
    }()

    // range 会一直从通道取数据，直到通道被显式 close
    for val := range ch {
        fmt.Println("接收:", val)
    }
    
    fmt.Println("通道已关闭，循环结束")
}
```

**close的时机：**

当只有一个人发送时且发送完成，就由发送方`close(chan_name)`

**步骤：**

1.接收方时用`for range`读取数据吗？是，**必须**close  否，->

2.我是唯一的发送方吗？是，**可以**close  否，**不能写**close

3.接收方需要知道结束信号吗？需要，close  不需要，不管

## 9.4 示例

开启 3 个 worker 协程（消费者），它们一直盯着一个 `jobs` 通道。

主协程（生产者）往 `jobs` 通道里发送 10 个任务（比如整数 1-10）。

worker 收到任务后，打印 `Worker [ID] started job [Num]`，然后假装 sleep 一下。

发送完任务后，主协程利用 `close` 和 `Wait` 优雅退出。

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

func main() {
    jobs := make(chan int)
    var wg sync.WaitGroup

    // 2. 启动 3 个长工 (Worker)
    for w := 1; w <= 3; w++ {
        
        wg.Add(1) // 招聘了一个工人
        go func(workerID int) {
            defer wg.Done() // 只有当 range 循环结束(通道关闭)时，工人才会下班
            
            // 【关键修改】使用 range 循环！
            // 只要 jobs 没被 close 且里面有数据，range 就会一直从里面取
            for job := range jobs {
                fmt.Printf("工人 %d: 接到了任务 %d\n", workerID, job)
                time.Sleep(time.Millisecond * 10) // 假装在干活
            }
            fmt.Printf("工人 %d: 没活了，下班！\n", workerID)
        }(w)
    }

    // 3. 主协程 (老板) 负责派活
    fmt.Println("老板: 开始派活...")
    for i := 0; i < 10; i++ {
        jobs <- i // 把任务塞进通道
    }

    // 4. 【关键步骤】必须关闭通道！
    // 否则工人的 range 循环永远不会结束，会导致死锁
    close(jobs)
    fmt.Println("老板: 活派完了，通知下班 (Close channel)")

    // 5. 等待所有工人打卡下班
    wg.Wait()
    fmt.Println("老板: 所有人已下班，公司关门")
}
```

## 9.5 select应用

### 9.5.1 **select核心逻辑：**

**如果一个好了：**执行它

**如果多个好了：**随机选择一个执行

**如果都没准备好：**有default就执行，否则堵塞

### 9.5.2 超时控制

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    // 1. 创建一个用来接收结果的通道
    resultChan := make(chan string)

    // 2. 启动一个子协程模拟耗时任务
    go func() {
        // 模拟 3 秒的耗时操作
        time.Sleep(3 * time.Second)
        resultChan <- "任务完成！这是结果"
    }()

    fmt.Println("开始等待结果...")

    // 3. 使用 select 同时监听两个通道
    select {
    case res := <-resultChan:
        // 如果 resultChan 先有数据，执行这里
        fmt.Println("成功收到:", res)
    
    case <-time.After(2 * time.Second):
        // time.After 返回一个通道，每隔2秒后它会有数据流出
        // 如果 2秒内 resultChan 没动静，这个 case 就会被触发
        fmt.Println("超时了！不再等待。")
    }
    
    // Select 执行完一个 case 后就会结束，代码继续往下走
    fmt.Println("流程结束")
}
```

### 9.5.3 退出信号

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    quit := make(chan bool)
    
    // 启动一个干活的协程
    go func() {
        for {
            select {
            case <-quit:
                // 收到退出信号
                fmt.Println("收到退出指令，清理资源，拜拜！")
                return
            
            default:
                // 如果没有退出信号，就正常干活
                fmt.Println("正在监控中...")
                time.Sleep(500 * time.Millisecond)
            }
        }
    }()

    // 主协程让它跑 2 秒
    time.Sleep(2 * time.Second)
    
    // 发送退出信号
    fmt.Println("主协程: 通知子协程退出")
    quit <- true
    
    // 等一会儿看日志
    time.Sleep(1 * time.Second)
}
```

### 9.5.4 示例

启动 3 个协程（选手 A, B, C），它们分别 `Sleep` 一个随机时间（模拟思考）。

思考完后，它们都向同一个通道 `answer` 发送自己的名字。

主协程只需要 **第一个** 发送过来的人（冠军），并打印 "冠军是: X"。

**关键点：** 如果 5 秒钟内没人回答，主协程打印 "无人抢答，比赛无效"。

```go
package main

import (
	"fmt"
	"math/rand"
	"sync"
	"time"
)

func main() {
	answer := make(chan int, 3)
	var wg sync.WaitGroup

	for i := 0; i < 3; i++ {

		wg.Add(1)
		go func(id int) {
			defer wg.Done()
			time.Sleep(time.Duration(rand.Intn(5)) * time.Second)
			answer <- id
		}(i)
	}

	select {
	case i := <-answer:
		fmt.Println(i, "完成了")
	case <-time.After(time.Second * 3):
		fmt.Println("超时，比赛无效")
	}

	wg.Wait()
}
```























