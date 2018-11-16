# 准备工作
## 创建用户
    useradd -m antiy -s /bin/bash
    passwd antiy

## 增加sudo权限
为了后续的操作便利，为其添加权限 
在root用户下，打开/etc/sudoers文件

    vim /etc/sudoers

并在"root ALL=(ALL) ALL"一行后添加如下内容并保存

    antiy ALL=(ALL) ALL
# Java
## 下载
选择稳定版Java，这里选择 [Orache Jave](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html), 解压到 /home/hadoop/java

## 配置
在/etc/profile末行处添加如下java环境变量

    export JAVA_HOME=/home/antiy/java
    export JRE_HOME=$JAVA_HOME/jre
    export CLASSPATH=.:$CLASSPATH:$JAVA_HOME/lib:$JRE_HOME/lib
    export PATH=$PATH:$JAVA_HOME/bin:$JRE_HOME/bin

使变量配置立即生效

    source /etc/profile

考虑到后续的hadoop启动，额外在~/.bashrc中首行处添加如下环境变量

    source /etc/profile

立即生效

    source ~/.bashrc

测试java安装配置是否成功

    java -version

## java进程管理工具

    jps

# hadoop
## 下载
选择兼容性好的稳定版[hadoop-2.7.7](http://mirror.bit.edu.cn/apache/hadoop/common/hadoop-2.7.7/hadoop-2.7.7.tar.gz), 解压释放到 **/home/antiy/hadoop**

## 伪分布式模式
### 配置

etc/hadoop/core-site.xml:

    <configuration>
        <property>
            <name>fs.defaultFS</name>
            <value>hdfs://localhost:9000</value>
        </property>
    </configuration>

etc/hadoop/hdfs-site.xml:

    <configuration>
        <property>
            <name>dfs.replication</name>
            <value>1</value>
        </property>
    </configuration>

### ssh免密登录

    ssh localhost

如果ssh不能免密登录，请执行如下命令:

    ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
    cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
    chmod 0600 ~/.ssh/authorized_keys

### 启动
1. 初始化文件系统

    bin/hdfs namenode -format

2. 开启NameNode和DataNode的进程

    sbin/start-dfs.sh

hadoop进程日志输出到$HADOOP_LOG_DIR(默认输出$HADOOP_HOME/logs).

3. 浏览NameNode web访问接口查看状态，默认的访问地址:

    NameNode - http://localhost:50070/

4. 在HDFS系统上执行命令例子

    bin/hdfs dfs -mkdir <远程目录>
    bin/hdfs dfs -put <本地> <远程>
    bin/hdfs dfs -get <远程> <本地>
    bin/hdfs dfs -cat <远程>

5. 关闭

    sbin/stop-dfs.sh

## 完整集群模式
### 配置
[官网配置指南](http://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/ClusterSetup.html)

1. 基础配置

所有服务器设置 /etc/hosts

* 10.0.0.1    master
* 10.0.0.2    slave1
* 10.0.0.3    slave2

设置master对全部slave进行免密登录，设置所有slave对master免密登录。

slave:

    ssh-copy-id -i ~/.ssh/id_rsa antiy@master

master:

    ssh-copy-id -i ~/.ssh/id_rsa antiy@slave1
    ssh-copy-id -i ~/.ssh/id_rsa antiy@slave2

打开 /etc/profile, 进行如下配置:

    #HADOOP
    export HADOOP_HOME=/home/antiy/hadoop
    export PATH=$PATH:$HADOOP_HOME/bin
    export PATH=$PATH:$HADOOP_HOME/sbin
    export HADOOP_MAPRED_HOME=$HADOOP_HOME
    export HADOOP_COMMON_HOME=$HADOOP_HOME
    export HADOOP_HDFS_HOME=$HADOOP_HOME
    export YARN_HOME=$HADOOP_HOME
    export HADOOP_ROOT_LOGGER=INFO,console
    export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
    export HADOOP_OPTS="-Djava.library.path=$HADOOP_HOME/lib/native"
    export HADOOP_PID_DIR=/home/antiy/data/pid
    export HADOOP_LOG_DIR=/home/antiy/data/logs

2. 环境配置

打开etc/hadoop/hadoop-env.sh

配置 | 默认值 | 说明
--- | --- | ---
JAVA_HOME | $JAVA_HOME | JDK环境变量
HADOOP_PID_DIR | $HADOOP_PID_DIR | hadoop进程ID
HADOOP_LOG_DIR | $HADOOP_HOME/logs | hadoop日志目录
HADOOP_HEAPSIZE | 1000M | hadoop使用内存
YARN_HEAPSIZE | 1000M | yarn使用内存

3. 进程配置

打开 etc/hadoop/core-site.xml 

配置 | 默认值 | 说明
--- | --- | ---
fs.defaultFS | hdfs://localhost:9000 | NameNode URI
io.file.buffer.size | 131072 | IO缓存
hadoop.tmp.dir | N/A | 临时文件目录

打开 etc/hadoop/hdfs-site.xml

*配置NameNode*

配置 | 默认值 | 说明
--- | --- | ---
dfs.namenode.name.dir | N/A | NameNode节点存储位置，支持逗号分隔的路径
dfs.hosts / dfs.hosts.exclude | N/A | DataNode 节点列表(排除列表)
dfs.blocksize | 268435456 | HDFS磁盘块大小
dfs.namenode.handler.count | 100 | NameNode的线程数量处理DataNode 的请求
dfs.replication | 1 | 默认副本数量
dfs.namenode.secondary.http-address | master:50090 |第2个NameNode节点HTTP地址 

*配置DataNode*

配置 | 默认值 | 说明
--- | --- | ---
dfs.datanode.data.dir | N/A | DataNode节点存储位置，支持逗号分隔的路径

打开 etc/hadoop/mapred-site.xml

    cp mapred-site.xml.template mapred-site.xml

*配置MapReduce*

配置 | 默认值 | 说明
--- | --- | ---
mapreduce.framework.name | yarn	 | 执行框架设置为Hadoop YARN
mapreduce.jobhistory.address | master:10020 | MapReduce JobHistory Server
mapreduce.jobhistory.webapp.address | master:19888 | MapReduce JobHistory Server Web UI 

打开 etc/hadoop/yarn-site.xml

*配置YARN*

配置 | 默认值 | 说明
--- | --- | ---
yarn.nodemanager.aux-services | mapreduce_shuffle | 需要为Map Reduce应用程序设置的Shuffle服务。
yarn.resourcemanager.address | master:8032 | 客户端提交任务
yarn.resourcemanager.scheduler.address | master:8030 | 获取资源服务
yarn.resourcemanager.resource-tracker.address | master:8031 | 节点管理服务
yarn.resourcemanager.admin.address | master:8033 | 管理命令服务
yarn.resourcemanager.webapp.address | master:8088 | WEB UI

4. 设置slave

打开 etc/hadoop/slaves,设置如下：

    slave1
    slave2

在所有slave同步hadoop代码，并设置好相应的环境变量

### 启动集群

1. master上格式化NameNode

    hadoop namenode -format

2. 启动集群

    start-all.sh

3. 关闭集群

    stop-all.sh

# ZooKeeper

ZooKeeper集群最少创建3个节点，且必须为奇数节点，建议最多不要超过7个节点，因为写入成本要高于读取成本。

参考链接：
    
    https://www.w3cschool.cn/zookeeper/zookeeper_overview.html
    http://zookeeper.apache.org/doc/current/zookeeperStarted.html

## 下载

    wget http://mirror.bit.edu.cn/apache/zookeeper/stable/zookeeper-3.4.12.tar.gz

解压到/home/antiy/zookeeper目录。

## 配置

    cp conf/zoo_sample.cfg conf/zoo.cfg
    vi conf/zoo.cfg

    tickTime = 2000
    dataDir = /home/antiy/data/storge/zookeeper
    clientPort = 2181
    initLimit = 10
    syncLimit = 5

## 启动server
    
    bin/zkServer.sh start
    
## 启动CLI

    bin/zkCli.sh

## 关闭server

    bin/zkServer.sh stop

## 复制模式

生产环境需要配置为复制模式，修改每个节点配置文件 conf/zoo.cfg

    tickTime = 2000
    dataDir = /home/antiy/data/storge/zookeeper
    clientPort = 2181
    initLimit = 10
    syncLimit = 5
    server.1=master:2888:3888
    server.2=slave1:2888:3888
    server.3=slave2:2888:3888

在dataDir目录下创建myid, 内容为server.X中的X值

    echo "X" > /home/antiy/data/storge/zookeeper/myid

分别在每个节点上创建修改这个配置文件，并启动服务。


## 相关问题

* 网卡非本机IP需要配置

    quorumListenOnAllIPs=true





