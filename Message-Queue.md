### 指标
```
不断增加发送端的压力,直到系统吞吐量不再上升,而响应时间拉长。这时服务端已出现性能瓶颈,可以获得相应的系统最佳吞吐量
```
- 吞吐率（req/s）


### RabbitMQ
#### 消息两种状态
- `ready`　消息存在队列中，等待处理
- `unacked`　消息承认处理，未确认

当Consumer接收到消息、处理任务完成之后，会发送带有这个消息标示符的ack，来告诉server这个消息接收到并处理完成

### Command
- `rabbitmq-server -detached` 启动
- `rabbitmqctl stop` 停止RabbitMQ应用程序和Erlang节点
- `rabbitmqctl stop_app` 停止RabbitMQ应用程序
- `rabbitmqctl start_app` 启动RabbitMQ应用程序
- `rabbitmqctl add_user name pwd` 创建用户
- `rabbitmqctl delete_user name pwd` 删除用户
- `rabbitmqctl list_user name pwd` 列举用户
- `rabbitmqctl set_permissions -p <vhost> <name> ".*" ".*" ".*"` 设置权限，（配置｜写｜读）
- `rabbitmqctl clear_permissions -p <vhost> <name>` 清除权限
- `rabbitmqctl list_user_permissions <name>` 查看权限
- `rabbitmqctl list_queues -p <vhost> name messages consumers memory`

### debian8 install rabbitmq3.6
要求erlang版本在R16B03和18.3.x之间
```
# Add to your sources list.
echo "deb http://www.rabbitmq.com/debian/ testing main" | sudo tee -a /etc/apt/sources.list

# Add their key to prevent warning messages.
wget https://www.rabbitmq.com/rabbitmq-signing-key-public.asc
sudo apt-key add rabbitmq-signing-key-public.asc

sudo apt-get update
sudo apt-get install rabbitmq-server -y
```