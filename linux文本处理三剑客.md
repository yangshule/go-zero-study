# 1. grep

## 1.0 基础

`global regular expression print` 

**格式：**`grep [option] pattern file`

**选项:**`-i`忽略大小写

​		`-n`显示行号

​		`-v`输出不匹配的行，用于排除等

​		`-w`匹配整个单词，而不是一部分

:

​		`-A <行数>`显示匹配行及之后的x行内容，可用于跟踪日志某个错误后干了什么

​		`-B <行数x>`显示匹配行及之前x行的内容

​		`-C <行数>`显示匹配行及之前后x行的内容

:

​		`-E`启用**拓展**正则表达式

​		`-e`指定多个模式，如`grep -e "error" -e "warning" application.log`

​		`-f <文件名>`从一个指定的文件中读取要搜索的模式，可用于筛选敏感词

​		`-o`只输出匹配到的部分，如利用正则表达式匹配邮箱

​		`-c`只显示匹配的个数

​		`-q`静默模式，匹配成功返回1,否则返回0

​		`-s`抑制错误消息(如文件不存在，权限不足),常与-q搭配使用

​		`-F`将模式视为固定字符串，而不是正则表达式

## 1.1 高级用法

**找文件:**

`ls | grep '[0-9]$'`能找到以数字结尾的文件

# 2. 正则表达式

## 2.1 基础正则表达式(BRE)

### 2.1.1 ^和$

**^**：

**作用：**匹配行首，如`^abc`匹配以abc开头的



**$:**

**作用：**匹配行尾，...



`^$`可代表匹配空行

### 2.1.2 .和*

**.**：

**作用：**匹配任意单个字符(换行符除外)



**\***:

**作用：**匹配它前面的字符**任意次**，如`go*d`可匹配gd、god、good等

`.*`可以匹配任何字符

### 2.1.3 [ ]和[^]

**[ ]**:

**作用：**匹配方括号内任意**一个**字符，如`[abc]`、`[0-9]`、`[a-z]`、`[A-Z]`(括号内的当作字符)



**[^]**：

**作用：**匹配不在方括号内的任意**一个**字符，如`[^abc]`

## 2.2 扩展正则表达式(ERE)(需使用-E)

###  2.2.1 +和?和|

**+**：

**作用：**匹配前一个字符**一次或多次**



**?**:

**作用：**匹配前一个字符**0次或一次**



**|**：

**作用：**表示或，如`dog|cat`匹配含dog和cat的行

### 2.2.2 量词{ }

**作用：**用于精确匹配次数，如`{n}`表示恰好n次，`{n,}`表示至少n次，`{n,m}`表示n到m次

### 2.2.3 分组( )

**作用：**将多个字符当作一个整体进行处理，如`(abc)+`可以匹配一个或多个abc

## 2.3 实用与提升

### 2.3.1 单词边界\b

`grep "\bthe\b" file`只会匹配单词the，有`-w`的效果

### 2.3.2 实用场景

**过滤配置文件：**(去除注释和空行)

```shell
grep -Ev "^$|^#" file
```

**提取邮箱：**

```shell
grep -Eo "[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}" file
```

**查找IP:**

```shell
grep -Eo "([0-9]{1,3}\.){3}[0-9]{1,3}" file
```

# 3. sed

## 3.0 基础

`stream editor`利用脚本来处理文本

**格式：**`sed [option1] '[地址界定] command' file`

**选项：**`-i`直接编辑文件，建议使用`-i.bak`会在修改时创建备份为file.bak

​			`-n`静默模式，只打印匹配的行

​			`-e`同grep

​			`-f`同grep

​			`-r/-E`启用**扩展**正则表达式，`-r`为GNU扩展，`-E`为BSD/maxOS扩展

**地址界定**:

​		空地址：留空，表示作用于每一行

​		单行地址：表示作用于那一行$表示末行

​		行范围：两个逗号分隔的数字，表示由几行到几行

​		正则表达式地址：被/包围的正则表达式，表示被匹配的行

​		混合地址：从匹配一个模式的行到匹配另一个模式的行(行范围+正则表达式地址)

​		步进：如`'1~2p'`只打印奇数行

**command:**

​		`s`替换：

```shell
sed 's/old/new'		#将每行中第一个old换成new
sed 's/old/new/g'	#替换行内所有的old为new
sed 's/\/path\/to\/old/\/path\/to\/new/' #模式有需要转义的字符时
```

​		`d`删除：

```shell
sed '3d' file	#删除第三行
sed -E '/pattern/d' file	#删除匹配的行
```

​		`p`打印：

```shell
sed -En '/pattern/p' file	#打印匹配的行
```

​		`a`追加一行在行后：

```shell
sed '3a\追加文本' file	#在第三行后追加一行
```

​		`i`追加一行在行前

```shell
sed '3i\追加文本' file
```

​		`c`替换行

```shell
sed '/old/c\替换文本' file
```

​		`w`写入文件

```shell
sed -En '/error/w error.log' file	#将匹配的行写入error.log中
```

​		`r`读取文件

```shell
sed '/head/r tem.txt' file		#将tem.txt的内容插入每一行匹配行的后面
```

​		`=`打印行号

```shell
sed '/a/=' file			#打印匹配的行号
```

​		`!`取反

```shell
sed '/a/!' file		#匹配不包含a的行
```



## 3.1 **高级编辑命令**：

**模式空间与保持空间：**(两个缓冲区)

​	模式空间(**工作台**)：sed将文本内容逐行读入这里，进行修改
​	保持空间(**仓库**)：是独立的，可长期储存的仓库或剪切板

相当于两个队列

**组1：**(覆盖和追加)

```shell
h  #模式空间覆盖到保持空间
H  #模式空间追加到保持空间
g  #保持空间覆盖到模式空间
G  #保持空间追加到模式空间
```

**组2：**(交换)

```shell
x  #交换两个空间的内容
```

**组3：**(多行处理)(**注意file指针会更改**)

```shell
n  #读取下一行覆盖到模式空间
N  #读取下一行追加到模式空间
```

**组4：**(删除)

```shell
d  #删除模式空间中的行
D  #删除模式空间的第一行
```

**示例1：**倒序输出文本

`sed -n '1!G; h; $p' file`

意思为`if 1! G;`->`h`;->`if $ p;`

**示例2：**合并相邻行

`sed 'N; s/\n/ /' file`

**示例3：**打包特定模式及其下一行

`sed -n '/pattern/ {p; n; p}' file`或`sed -n '/pattern/ N; p' file`

​		**注意：**`{}`将高级语句绑定为代码块

**示例4：**(删除所有空行，只留一个)

`sed '/^$/{N; /^\n$/D}' file`



# 4. awk

## 4.0 基础

a、w、k是三个人名，awk是一种语言

```shell
awk [option] 'program' var=value file...
awk [option] -f programfile var=value file...
awk [option] 'BEGIN{ action;...} pattern{action;...} END{action;...}'file ...
```

**选项：**`-F fs`能将每一行文本分成多个字段，默认为空格或者制表符，-F让你定义分隔符，如:

```shell
awk -F: '{print $2}'file 	#可以输出冒号后的第一个单词
```



​			`-v var=value`允许从awk脚本外部传递一个变量值到内部，如

```shell
awk -v n=10 '$1 > n {print $1}' file		#输出分割后第一个数大于10的
```



​			`-f scriptfile`能将脚本文件读取并执行，如创建文件t.awk

```awk
# 这是一个简单的awk脚本
BEGIN { print "开始处理文件" }
/error/ { count++ }
END { print "总共找到", count, "个错误" }
```

```shell
awk -f t.awk file	#会统计error个数
```

## 4.1 awk变量

在开始前先明确**字段**和**记录**

`-v`可以从脚本外部传递变量到内部，awk定义了很多**内置变量**：

**1.字段分隔符变量:**awk会自动将每一行文字分割为多个**字段**，这些变量控制如何分割

​	`FS`能告诉awk在读取行时用什么字符来分割字段，默认是空白字符

```shell
awk -v FS=':' '{print $1}' /etc/passwd
awk 'BEGIN{FS=':'}{print $1}' /etc/passwd
awk -F: '{print $1}' /etc/passwd
```

​	`OFS`当使用`print $1, $2, $3`（注意有逗号）打印多个字段时，`awk`会用`OFS`的值来连接它们。默认是空格

```shell
awk -F: -v OFS='-->' '{print $1, $2, $3}' /etc/passwd
```

**2.记录分隔符变量**：awk默认将一行文本视为一条**记录**，这些变量能改变它

​	`RS`能告诉awk多行之间用什么分隔，默认是换行符

```shell
awk -v RS="\n \n" -v FS="\n" '{print $1, $2}' your_file
awk -v RS="" -v FS="\n" '{print $1, $2}' your_file
#按照空行来当作记录的分隔符，""会匹配多个空格
```

​	`ORS`print语句在输出完后会自动添加ORS，默认是换行符

**3.行与字段信息变量：**

​	`NF`代表当前**记录**拥有的**字段**总数，`$NF`表示最后一个字段的值，`$(NF-1)`倒数第二个

```shell
awk '{print NF}' file
awk '{print $NF}' file
awk 'NF>2' file		#打印字段大于2的行
```

​	`NR`代表当前处理的所有文件的总行号计数器

```shell
awk '{print NR,$0}' file1 file2
```

​	`FNR`当前处理文件的行号计数器

```shell
awk '{print FNR,$0}' file1 file2
```

**4.其它**

​	`FILENAME`代表当前文件名

​	`ARGC`代表参数个数和`ARGV`代表参数数组

```shell
awk ‘BEGIN {
    for (i = 0; i < ARGC; i++)
        print “ARGV[“ i “] = “ ARGV[i]
    print “ARGC = “ ARGC
}’ file1.txt file2.txt
```

## 4.2 printf命令

`printf 'FORMAT', item1, item2, ...`大多数和c一样

```shell
awk '{printf "Name: %s, Age: %d\n", $1, $2}' file.txt
```

## 4.3 操作符

**1.算数操作符：**

`+-*/`加减乘除，`-+`取负取正，若字符串不是数字，则初始化为0

**2.字符串操作符：**

```shell
awk 'BEGIN{a = "Hello"; b = "World"; print a ", " b "!"}'
# 输出：Hello, World!
```

**3.赋值操作符：**

`= += -= *= /= %= ^= ++ --`和c一样

**4.比较操作符：**

`== != > >= < <=`和c一样

**5.模式匹配符：**

​	`~`左边是否匹配右边的正则表达式

​	`!~`左边是否不匹配右边...

```shell
awk '$0 ~ /[0-9]{11}/' file #打印有连续11个数字的行
```

**6.逻辑操作符：**

​	`&& || !`和c一样

```shell
awk '$1 == "a"&& $2 >100' file
```

**7.三目运算符：**

和c一样

## 4.4 PATTERN

就是sed和grep中的pattern，特殊在awk第三种语法中：

`'BEGIN{action}END{action}'`模式默认执行，没有模式匹配

## 4.5 高阶用法

`if-else while do-while for break continue`和c完全一样

`next`能提前结束对本行的处理

`awk`数组，元素是k_v_p，用`for(i in arr)`遍历时i是key

`rand()`能返回0-1之间随机数,和c一样需要srand()种子

```shell
awk 'BEGIN{srand(); print rand()}' file
```

**字符串处理：**

`length([s])` 返回s的长度

`sub(r,s,[t])` 将t中第一个r替换为s

`gsub(r,s,[t])`将t中所有r替换为s

 `plit([s],array,r)`以r为分隔符，切割s,保存到array中

**自定义函数：**

```shell
# function.awk
function max(v1,v2)
{
	return v1<v2?v2:v1
}
BEGIN{print max(1,2)}
```

**awk中调用shell命令：**

```shell
awk 'BEGIN{a=10;system("echo hello " a)}' file
```

