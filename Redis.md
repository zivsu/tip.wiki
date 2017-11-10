### 查看redis最大连接数
```CONFIG GET maxclients```

### 获取客户端列表
```CLIENT LIST```

[对应的参数说明](http://www.redis.cn/commands/client-list.html)

### 杀死指定连接
```CLIENT KILL id 3```