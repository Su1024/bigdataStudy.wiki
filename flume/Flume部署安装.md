### 1. 下载 安装

#### 1.1 下载安装包
[cdh安装包](http://archive.cloudera.com/cdh5/cdh/5/)

#### 1.2 解压 配置环境变量
**解压**
```shell
tar -zxvf flume-ng-1.6.0-cdh5.16.2.tar.gz -C ../apps
```
**创建软连接**
```shell
ln -s apache-flume-1.6.0-cdh5.16.2-bin/ flume
```

**修改环境变量 追加如下两行**
```shell
export FLUME_HOME=/Users/sugm/dev/apps/flume
export PATH=$FLUME_HOME/bin:$PATH
```


**刷新环境变量**


#### 2. 修改配置文件
 ```shell
 # 进入flume conf目录
cd $FLUME_HOME/conf

 # 拷贝模板配置文件 命名为 flume-env.sh
cp flume-env.sh.template  flume-env.sh
 ```

**修改 flume-env.sh 追加JAVA_HOME**
```shell
export JAVA_HOME=你的java path
```