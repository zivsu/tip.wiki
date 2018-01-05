## 命令
### 移除退出的容器
docker rm $(docker ps -f "status=exited" -a -q)
### 移除无效的镜像
docker rmi $(docker images -f "dangling=true" -q)

## 减少镜像的大小－dockerfile
- 选择更小的基础镜像，例如debian
- 不要插入debug工具，例如vim/curl
- 最小化镜像的层，例如将多条RUN语句结合成一条
- apt-get install使用no-install-
- 通过[fromlatest.io](https://www.fromlatest.io)检查是否最优