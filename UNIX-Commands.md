### 网络相关
- [natstat]()

# 网络相关
### natstat
打印网络系统的状态信息

```
查看正在监听的网络端口
netstat -nlp | grep LISTEN 		# 适用于Linux
netstat -anp tcp | grep LISTEN	        # 适用于FreeBSD
```
