### 1.Flume 基本概念介绍
![在这里插入图片描述](https://img-blog.csdnimg.cn/20200812112238920.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl80MDQyMDUyNQ==,size_16,color_FFFFFF,t_70#pic_center)

* Agent :每一个flume进程称作一个agent
* source : flume 进程中的入口组件 主要用于接收数据，可以从端口、文件等接收数据 常见的source 类别有 `avro` 、`exec`、`spooling`、`taildir`
* channel : flume进程中用于中间缓存数据的组件 接收source中的消息，存放在本地内存或磁盘中 常见的channal 类别有 `memory`、`file`
* sink: flume进程中出口组件，主要用户将最终的数据写到对应类别的目的端 常见的sink 类别有 `avro`、`hdfs`、`kafka`、`logger`
* event: flume 进程中消息的的基本单位，可以理解成一个消息就是一个event event主要包含两部分 `head`、`body` 


### 2.Flume初体验

#### 2.1 构建一个简单的案例

##### 2.1.1 配置文件

配置一个监听 netcat 4444 端口发送的数据到我们的 控制台打印输出
```shell
# example.conf: A single-node Flume configuration

# Name the components on this agent
a1.sources = r1
a1.sinks = k1
a1.channels = c1

# Describe/configure the source
a1.sources.r1.type = netcat
a1.sources.r1.bind = localhost
a1.sources.r1.port = 44444

# Describe the sink
a1.sinks.k1.type = logger

# Use a channel which buffers events in memory
a1.channels.c1.type = memory
a1.channels.c1.capacity = 1000
a1.channels.c1.transactionCapacity = 100

# Bind the source and sink to the channel
a1.sources.r1.channels = c1
a1.sinks.k1.channel = c1
```
此配置定义名为a1的单个代理。 a1具有侦听端口44444上的数据的源，在内存中缓冲事件数据的通道以及将事件数据记录到控制台的接收器。配置文件为各个组件命名，然后描述它们的类型和配置参数。给定的配置文件可能会定义几个命名的代理。当启动给定的Flume进程时，会传递一个标志，告诉它要显示哪个命名的代理。

##### 2.1.2 启动命令

```shell
$ bin/flume-ng agent --conf conf --conf-file example.conf --name a1 -Dflume.root.logger=INFO,console
```



##### 2.1.3 查看结果

**启动日志**

![image-20200812164908044](/Users/sugm/Library/Application Support/typora-user-images/image-20200812164908044.png)



**启动客户端**

生产消息

![image-20200812164847019](/Users/sugm/Library/Application Support/typora-user-images/image-20200812164847019.png)



**查看采集到日志信息**

![image-20200812164934009](/Users/sugm/Library/Application Support/typora-user-images/image-20200812164934009.png)