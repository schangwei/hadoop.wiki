* hostname 不能包含"."

## Centos 7

    # 永久生效
    $ hostnamectl set-hostname 01-janusgraph-antiycloud-com
    $ exec bash

    # 临时生效
    $ hostname 01-janusgraph-antiycloud-com
    $ hostname

## centos 6
需要修改两处：一处是/etc/sysconfig/network，另一处是/etc/hosts，只修改任一处会导致系统启动异常。首先切换到root用户。

/etc/sysconfig/network 
打开该文件，里面有一行 `HOSTNAME=localhost.localdomain，修改 localhost.localdomain 为你的主机名。

/etc/hosts 
打开该文件，会有一行 127.0.0.1 localhost.localdomain localhost其中 127.0.0.1 是本地环路地址， localhost.localdomain 是主机名(hostname)，也就是你待修改的。

将上面两个文件修改完后，并不能立刻生效。如果要立刻生效的话，可以用 hostname your-hostname 作临时修改(或者修改完之后执行exec bash立即改变)，它只是临时地修改主机名，查看主机名uname -n系统重启后会恢复原样的。

但修改上面两个文件是永久的，重启系统会得到新的主机名。 
最后，重启后查看主机名 uname -n 。
