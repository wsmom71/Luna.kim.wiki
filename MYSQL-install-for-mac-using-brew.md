# Mysql install 

`$> brew update`

`$> brew install mysql`

`$> vi .profile`
`export MYSQL_HOME=/usr/local/Cellar/mysql/5.7.18_1`

`export PATH=${PATH}:$MYSQL_HOME/bin`


`$> source .profile`

`$> env`

# start Server

`$> brew services start mysql` or `$> mysql.server start`

`$> mysql -u root`

# database create 
`mysql> create database testdb;`

`mysql> show create database tested;`


# Local connect user
`mysql> grant all privileges on testdb.* to dev@localhost identified by 'testdb1234!';`

`$> mysql -u dev -p`
 `pwd :` 
 `mysql> show databases;`


# Remote connect user
 `mysql> grant all privileges on testdb.* to dev@'%' identified by 'testdb1234';`

# time setting

`$> mysql -uroot`

`mysql> select now();`


`$> ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime`

`$> ls -al | grep /etc/localtime`

# shutdown server
`$> brew services stop mysql` or `mysql.server stop`

# root ./mysql_secure_installation
`$> ./mysql_secure_installation`


# mysql workbanch install 

`https://dev.mysql.com/downloads/workbench/`