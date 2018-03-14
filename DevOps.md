### 服务器指标

CPU空闲率: 30%-20%

内存空闲率: 不低于20%

Load Avarage: 系统负载是上升、平稳、下降的趋势，这个值应少于CPU个数

### 新建用户
```
addgroup www
useradd -g www -d /home/app -s /bin/bash -m app
passwd app
```
### Install sudo(适用于debian7 Wheezy 2013)
```
apt-get install sudo-ldap
chmod u+w /etc/sudoers
```
### Install sudo(适用于debian8 Jessie 2015)
```
apt-get update
apt-get install sudo
chmod u+w /etc/sudoers
```
### 为新建用户增加权限
```
vim /etc/sudoers
app     ALL=(ALL:ALL) ALL
```

### 修改主机名
```
vim /etc/hostname
vim /etc/hosts
reboot
```

### ubuntu插入elixir
```
sudo apt-get update 
sudo apt-get install erlang
git clone https://github.com/elixir-lang/elixir.git 
cd elixir/ 
git checkout v1.4 
make clean test 
sudo make install
```

### Linux下Http高并发参数优化之TCP参数
#### 文件句柄是限制
```
# 查看当前用户允许TCP打开的文件句柄最大数
ulimit -n

# 修改文件句柄
vim /etc/security/limits.conf
```
退出shell终端窗口，重新登录（不是重启服务器），即可查看到最新的结果

#### time_wait太多
```
vim /etc/sysctl.conf

添加
net.ipv4.tcp_tw_reuse = 1 ＃表示开启重用。允许将TIME-WAIT sockets重新用于新的TCP连接，默认为0，表示关闭；
net.ipv4.tcp_tw_recycle = 1 ＃表示开启TCP连接中TIME-WAIT sockets的快速回收，默认为0，表示关闭。

/sbin/sysctl -p　＃执行生效
```

#### Commands
```
top
netstat -n | awk '/^tcp/ {++S[$NF]} END {for(a in S) print a, S[a]}'
```
#### debian install mysql-client
```
sudo apt-get install mysql-client
```
