#### 网络相关
- [natstat](https://github.com/zivsu/tip/wiki/UNIX-Commands#%E7%BD%91%E7%BB%9C%E7%9B%B8%E5%85%B3-1)

# 网络相关
### natstat
打印网络系统的状态信息

```
查看正在监听的网络端口(sockets, TCP/UDP, IP)
netstat -nlp | grep LISTEN 		# 适用于Linux
netstat -anp tcp | grep LISTEN	        # 适用于FreeBSD
```
