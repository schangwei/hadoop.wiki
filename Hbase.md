# 下载

这里选择与Hadoop 2.7.X兼容性好的Hbase版本1.2.8,并解压缩到/home/antiy/hbase目录下

    wget http://mirror.bit.edu.cn/apache/hbase/hbase-1.2.8/hbase-1.2.8-bin.tar.gz

参考链接：

    http://hbase.apache.org/
    https://www.yiibai.com/hbase

# 单机模式

## 配置

配置HBASE

**hbase-env.sh**

配置JAVA_HOME环境变量，如果系统已经定义，可忽略
    
    export JAVA_HOME=/home/antiy/java

**hbase-site.xml**

配置HBASE和ZooKeeper存储位置

    <configuration>
        //设置HBASE数据存储位置，单机模式可以存储在本地文件系统
        <property>
            <name>hbase.rootdir</name>
            <value>file:/tmp/HFiles</value>
        </property>
        //设置zookeeper存储位置。
        <property>
            <name>hbase.zookeeper.property.dataDir</name>
            <value>/tmp/zookeeper</value>
        </property>
    </configuration>

## 启动服务

     bin/start-hbase.sh

## 关闭服务
    
    bin/stop-hbase.sh

# 伪分布式模式

# 完全分布式模式

HBase完全分布式模式需要依赖Hadoop，请先配置完成Hadoop完全分布式模式。HBASE 角色分为主节点、备份节点和若干从节点。

## 准备工作

1. 确保HBASE 主节点和备用节点对所有的数据从节点具备免密码登录

## 配置

**hbase-env.sh**

1. 设置Hbase不自己管理zookeeper, 默认是true, 当然如果你想让Hbase自己管理设置为true

    export HBASE_MANAGES_ZK=false

**hbase-site.xml**

    <configuration>
        //设置HBASE数据存储位置，分布式模式应该存储在HDFS
        <property>
            <name>hbase.rootdir</name>
            <value>hdfs://master:9000/hbase</value>
        </property>
        //设置为分布式模式
        <property>
          <name>hbase.cluster.distributed</name>
          <value>true</value>
        </property>
        //设置zookeeper节点
        <property>
            <name>hbase.zookeeper.quorum</name>
            <value>master,slave1,slave1</value>
        </property>
        //设置zookeeper使用的端口
        <property>
            <name>hbase.zookeeper.property.clientPort</name>
            <value>2181</value> 
        </property>
        // zookeeper保持信息的文件
        <property>
            <name>hbase.zookeeper.property.dataDir</name>
            <value>/home/antiy/data/storge/hbase/zookeeper</value>
        </property>
    </configuration>

**conf/regionservers**

配置从节点列表

**conf/backup-masters**

配置备份节点列表

将conf文件夹同步到全部节点

## 启动集群

    bin/start-hbase.sh

## 关闭集群

    bin/stop-hbase.sh

# web管理界面

增加hbase-site.xml 配置

    // hbase web管理界面
    <property>
        <name>hbase.master.info.port</name>
        <value>60010</value>
    </property>

# 异常处理

问题:

    Java HotSpot(TM) 64-Bit Server VM warning: ignoring option PermSize=128m; support was removed in 8.0

解决方案：conf/hbase-env.sh 注释如下：

    #export HBASE_MASTER_OPTS="$HBASE_MASTER_OPTS -XX:PermSize=128m -XX:MaxPermSize=128m -XX:ReservedCodeCacheSize=256m"
    #export HBASE_REGIONSERVER_OPTS="$HBASE_REGIONSERVER_OPTS -XX:PermSize=128m -XX:MaxPermSize=128m -XX:ReservedCodeCacheSize=256m"





