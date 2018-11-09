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
# Jave
## 下载
选择稳定版Jave，这里选择 [Orache Jave](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html), 解压到 /home/hadoop/java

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



