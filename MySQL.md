### debian安装mysql5.6
#### 安装
```
sudo apt-get update
sudo apt-get -y upgrade
sudo apt-get install libaio1
wget dev.mysql.com/get/Downloads/MySQL-5.6/mysql-server_5.6.37-1debian8_amd64.deb-bundle.tar
mkdir mysql5.6
cd mysql5.6
tar -xvf mysql-server_5.6.37-1debian8_amd64.deb-bundle.tar -C mysql5.6
sudo dpkg-preconfigure mysql-community-server_*.deb
sudo dpkg -i mysql-{common,community-client,client,community-server,server}_*.deb
cd -
```

#### 配置
```
# 查看root用户初始密码
sudo grep 'temporary password' /var/log/mysqld.log

# 进入MySQL命令行
mysql -u root -p

# 更改root用户密码
ALTER USER 'root'@'localhost' IDENTIFIED BY 'NewPass';



```


```
# 显示所有字符集
SHOW CHARACTER SET;

# 显示指定名字字符集
SHOW CHARACTER SET LIKE "%utf%";

# 显示所有校对规则
SHOW COLLATION

# 显示指定字符集的校订规则
SHOW COLLATION WHERE Charset = 'latin1';
```