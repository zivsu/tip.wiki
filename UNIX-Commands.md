[[http://www.brendangregg.com/Perf/linux_observability_tools.png | width=600px]]

图片来源于[linux perf](http://www.brendangregg.com/linuxperf.html)

#### 网络相关
netstat,ifconfig,ifdown,ifup,route,nslookup

- [netstat](https://github.com/zivsu/tip/wiki/UNIX-Commands#netstat)
- [ssh](https://github.com/zivsu/tip/wiki/UNIX-Commands#ssh)
- [tcpdump](https://github.com/zivsu/tip/wiki/UNIX-Commands#tcpdump)

# 网络相关
### _netstat_
打印网络系统的状态信息

```
查看正在监听的网络端口(sockets, TCP/UDP, IP)
netstat -nlp | grep LISTEN 		# 适用于Linux
netstat -anp tcp | grep LISTEN	        # 适用于FreeBSD

查看ESTABLISHED状态的情况
netstat -an | grep ESTABLISHED
```

### _ssh_
Secure Shell的缩写, 连接客户端的工具   
```
ssh user@]host[:port]
```
#### 关于ssh config
配置文件可放置在`~/.ssh/` 和 `/etc/ssh/`文件夹下
```
config文件的格式：

注释以#开头
用Host指定特定的主机，*表示默认的
具体可以参考/etc/ssh/config样例

配置多个私钥文件，新增~/.ssh/config文件，并按照如下样例格式：

Host github.com
    HostName github.com
    PreferredAuthentications publickey
    IdentityFile ~/.ssh/github_rsa

Host *
    AddKeysToAgent yes
    UseKeychain yes
    IdentityFile ~/.ssh/id_rsa
```

### _tcpdump_
抓包工具
```
# 指定网卡 指定端口
tcpdump -i eth0 -nnX port 21

# 指定端口　指定协议
tcpdump udp port 25000
```

# 日志处理相关
```grep,sed,sort,awk```

### grep
```
# 在文件demo.log中查找所有包行INFO的行
grep 'INFO' demo.log
```

# 工具相关
### crontab

```
编辑crontab文件
crontab -e

显示crontab文件
crontab -l

# 15minutes between 6pm and 6am
0,15,30,45 18-06 * * * /bin/echo 'date' > /dev/console
```

#### 开启crontab日志

- sudo vim /etc/rsyslog.conf
- 去掉 cron.* /var/log/cron.log注释符
- sudo service rsyslog restart
