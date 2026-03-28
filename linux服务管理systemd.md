# 1.Unit文件

Systemd可以管理所系统资源，不同的资源称为Unit(单位)，相应的文件通过**后缀**来区分

## **1.1.Systemd支持的Unit文件类型：**

```
.automount		#控制自动挂载文件系统
.device			#对于/dev下的设备，用于定义设备之间的依赖关系
.mount			#定义系统结构层次中地一个挂载点
.path			#用于监控指定目录或文件地变化，并触发其它Unit运行
.scope			#Systemd运行时产生，描述一些系统服务地分组信息
.service		#封装守护进程地启动、停止、重启和重载操作
.slice			#用于表示一个CGroup的树
.snapshot		#用于表示一个由systemctl snapshot命令创建的Systemd Units运行状态的复制
.socket			#监控来自于系统或网络的数据消息，用于实现基于数据自动触发服务启动
.swap			#定义一个用户做虚拟内存的交换分区
.target			#用于对Unit文件进行逻辑分组，引导其他Unit的执行
.timer			#用于配置在特定时间触发的任务
```

## **1.2.sysyemd目录：**

Unit文件被放到三个文件目录之一中:(若有同名，越往上优先级越高，更可能地被使用)

```shell
/etc/Systemd/system			#系统或用户自定义的配置文件
/run/Systemd/system			#软件运行时生成的配置文件
/usr/lib/Systemd/system		#系统或第三方软件安装时添加的配置文件
```

## **1.3.Unit文件结构：**

如`.service`文件

```shell
[Unit]
Description=hello
After=docker.service
[Service]		#这段是什么取决于什么文件
...
[Install]
```

**Unit段：**

```shell
Description		#文件的描述
Documentation	#参考文档的路径
Requires		#强依赖项，必须和目标服务同时启动，如果对方失败，这个服务也会失败
Wants			#软依赖项，希望和目标服务同时启动，如果对方失败，这个服务会继续启动
After			#指定这个服务在目标服务启动之后再启动
Before			#与After相反
Binds To		#强绑定，不仅要求和目标服务同时启动，如果对方崩溃或停止，其也会停止
Part Of			#表明此服务是另一服务的子服务
OnFailure		#如果当前服务启动失败，会启动目标服务
Conflicts		#指定和目标服务不能同时运行
```

**Install段：**

```shell
WantedBy		#指定在目标服务下被自动启用
RequiredBy		#被目标强依赖
Alias			#给服务起个别名
```

**service段(只有.service有)**：

```shell
Type			#告诉systemd如何判断服务是否成功启动
ExecStart		#启动此服务需要执行的具体命令的全路径(就是命令)
ExecReload		#当执行systemctl reload service_name时，会执行此命令
Restart			#当服务意外退出时，是否重启
User/Group		#服务是哪个用户/组运行的
```

## 1.4 Unit文件占位符和模板

**占位符：**

```shell
%n		#代指完整的Unit名称
%i		#代表@与.之间的字符
%t		#代指存放零食文件的目录
%u		#代指完整的用户名
```

**模板：**(服务名@*.service)

示例:

```shell
systemctl start a@1111.service
```

systemd在运行服务时，会先在既定文件夹中找`a@1111.service`文件，若没找到就找`a@.service`模板文件，然后匹配并实例化

# 2. Systemd的资源管理

## 2.1 systemctl命令

**基础:**

```shell
systemctl status <服务名>		#查看服务的详细运行状态
systemctl start/stop/restart/reload <服务名>	#启动、停止、重启服务
sudo systemctl darmon-reload	#修改配置文件(.service)后，运行此命令重新加载配置
systemctl enable/disable <服务名>	#启用/禁用服务的开机自启动
systemctl mask/unmask <服务名>		#彻底锁定/解锁服务，mask让服务不再能被启动
systemctl list-units --type=service		#列出系统中所有当前已加载的服务(.service)单元(Unit)及其状态
systemctl --failed		#快速查看所有启动失败的服务
systemctl is-active/is-enabled <服务名>		#检查服务的运行状态/开机启动状态
```

**依赖关系:**

```shell
systemctl list-dependencies <服务名>		#以树状图展示依赖项
```

**使用journalctl查看服务日志:**

```shell
sudo journalctl -u nginx.service -f		#查看最新日志
sudo journalctl -u nginx.service -b		#显示所有日志
```

## 2.2 systemd工具集

**systemdctl(虚拟机的结果)：**

```shell
sudo systemctl reboot		#重启
sudo systemctl poweroff		#切断电源并关机
sudo systemctl halt			#CPU停止工作(但是电源任然接通)
sudo systemctl suspend		#暂停系统(睡眠，数据保存在内存,相当于只是熄屏了)
sudo systemctl hibernate	#让系统进入冬眠状态(休眠，数据保存在硬盘)
sudo systemctl hybrid-sleep	#让系统进入交互式休眠状态，是上两种的结合
sudo systemctl rescue		#启动进入救援状态，需要重启恢复正常状态
```

**systemd-analyze:**

```shell
systemd-analyze		#查看系统启动耗时
systemd-analyze blame	#查看每个服务的具体耗时
systemd-analyze critical-chain	#显示瀑布状的启动过程流
systemd-analyze critical-chain a.service	#显示指定服务的启动流
```

**hostnamectl：**

```shell
hostnamectl		#显示主机信息
sudo hostnamectl set-hostname _name		#设置主机名称
```

**timedatectl:**

```shell
timedatectl		#查看当前时区设置
timedatectl list-timezones	#显示所有可用时区
sudo timedatectl set-timezone ...		#设置当前时区
sudo timedatectl set-time YYYY-MM-DD	#设置时间
sudo timedatectl set-time HH::MM::SS	#设置时间
```

**loginctl：**

```shell
loginctl list-sessions		#列出当前session
loginctl list-users		#列出当前登录的用户
loginctl show-user _usr_name		#列出指定用户的信息
```

**systemd-ask-password:**

```shell
PASSWORD=$(systemd-ask-password "Input Your Password:")
#systemd-ask-password能通过加密级方式获取用户的输入密码
#$(...)能捕获密码传给PASSWORD
```

**systemd-run:**（将一个脚本变为受systemd管理的服务）

**示例**：你有一个名为`a.sh`的脚本

```shell
systemd-run --unit=my-a ./a.sh	#--unit是给服务取名
```

之后我们就可以如:

```shell
systemctl status my-a.service
systemctl stop my-a.service
...#管理

journalctl -u my-a.service -f
...#查看日志

...
```







