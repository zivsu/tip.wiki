# 安装
### 在debian install redis3.2
```
# 向/etc/apt/sources.list添加下面两行
deb http://packages.dotdeb.org jessie all
deb-src http://packages.dotdeb.org jessie all

wget https://www.dotdeb.org/dotdeb.gpg
apt-key add dotdeb.gpg
apt-get update
apt-get install redis-server
```
### 使用密码登录
```
redis-cli -h 127.0.0.1 -a passwd
```

# 命令
### 查看redis最大连接数
```CONFIG GET maxclients```

### 获取客户端列表
```CLIENT LIST```

[对应的参数说明](http://www.redis.cn/commands/client-list.html)

### 杀死指定连接
```CLIENT KILL id 3```

### 服务器的各种信息和统计数值
```INFO  ``` 

[命令详情](http://redisdoc.com/server/info.html)   

# 开发设计规范
### key的一个格式约定
格式：`object-type:id:field`   

用":"分隔域，用"."作为单词间的连接，如"comment:12345:reply.to"

不推荐含义不清的key和特别长的key

- 第1段把表名转换为key前缀 如, tag: 
- 第2段放置用于区分区key的字段--对应mysql中的主键的列名,如userid 
- 第3段放置主键值,如2,3,4...., a , b ,c 
- 第4段写要存储的列名