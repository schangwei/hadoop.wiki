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

1. 环境配置

打开etc/hadoop/hadoop-env.sh

配置 | 默认值 | 说明
--- | --- | ---
JAVA_HOME | $JAVA_HOME | JDK环境变量
HADOOP_PID_DIR | $HADOOP_PID_DIR | hadoop进程ID
HADOOP_LOG_DIR | $HADOOP_HOME/logs | hadoop日志目录
HADOOP_HEAPSIZE | 1000M | hadoop使用内存
YARN_HEAPSIZE | 1000M | yarn使用内存

2. 进程配置

打开 etc/hadoop/core-site.xml 

配置 | 默认值 | 说明
--- | --- | ---
fs.defaultFS | hdfs://localhost:9000 | NameNode URI
io.file.buffer.size | 131072 | IO缓存

打开 etc/hadoop/hdfs-site.xml

*配置NameNode*

配置 | 默认值 | 说明
--- | --- | ---
dfs.namenode.name.dir | N/A | NameNode节点存储位置，支持逗号分隔的路径
dfs.hosts / dfs.hosts.exclude | N/A | DataNode 节点列表(排除列表)
dfs.blocksize | 268435456 | HDFS磁盘块大小
dfs.namenode.handler.count | 100 | NameNode的线程数量处理DataNode 的请求
dfs.replication | 1 | 默认副本数量

*配置DataNode*
配置 | 默认值 | 说明
--- | --- | ---
dfs.datanode.data.dir | N/A | DataNode节点存储位置，支持逗号分隔的路径



