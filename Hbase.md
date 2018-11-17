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