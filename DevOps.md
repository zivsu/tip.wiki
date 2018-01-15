### 服务器指标

CPU空闲率: 30%-20%

内存空闲率: 不低于20%

Load Avarage: 系统负载是上升、平稳、下降的趋势，这个值应少于CPU个数

### 新建用户
```
su app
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


#### Commands
```
top
```
