# 准备工作
## 创建用户
    useradd -m hadoop -s /bin/bash
    passwd hadoop
为了后续的操作便利，为其添加权限 
在root用户下，打开/etc/sudoers文件

    vim /etc/sudoers

并在"root ALL=(ALL) ALL"一行后添加如下内容并保存

    hadoop ALL=(ALL) ALL


