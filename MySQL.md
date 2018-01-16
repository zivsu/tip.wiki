## debian安装mysql5.6
### 安装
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

wget   http://dev.mysql.com/get/mysql-apt-config_0.3.6-1debian8_all.deb
dpkg -i  mysql-apt-config_0.3.6-1debian8_all.deb
sudo apt-get update
sudo apt-get install mysql-server-5.6
```

### 配置
```
# 查看root用户初始密码
sudo grep 'temporary password' /var/log/mysqld.log

# 进入MySQL命令行
mysql -u root -p

# 更改root用户密码
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY 'password';

# 创建新的用户
mysql> CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';

# 给所有客户端的用户newuser分配可对所有数据库的所有表进行所有操作的权限，并设定口令为password。
mysql>grant all privileges on *.* to 'newuser'@'%' identified by 'password′ with grant option;

```
**note**   
如果不想设置复杂密码，可以更改密码复杂度校验
```
# 显示密码复杂度校验等级
SHOW VARIABLES LIKE 'validate_password%'

# 更改密码复杂度
SET GLOBAL validate_password_policy=LOW;
```

## 相关操作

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
```
SHOW ENGINE INNODB STATUS;
SHOW FULL PROCESSLIST \G;
SELECT * FROM INNODB_TRX WHERE TRX_MYSQL_THREAD_ID=19343476 \G;
```