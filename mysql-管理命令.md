<h3>mysql 管理命令</h3>

<pre>

--- 创建用户并授予权限：
    grant select,insert,update,drop,delete,create on *.* to 'yuancheng'@'123.207.126.93'identified by     '123456';

--- root修改自身密码:mysqladmin -u username -h localhost -p password（未登录）

--- root修改其他用户密码:①grant usage on db.table to 'root'@'localhost' identified by '123456';
                        ②set password for user'@'host'= password('userpassword');

--- root及其他用户修改自身密码:set password = password('somepassword')（登陆后）


--- 忘记root密码以及重置密码:①停止MySQL服务 ②Windows下:执行mysqld --skip-grant-tables 启动服务即可使用root无密码登录 
    ③登陆后执行 update user set authentication_string=password('654321') where user='root'and Host = 'localhost'重置密码 
    ④执行flush privileges 加载权限表之后就可以使用新密码进行登录。

--- 授予用户权限:grant select on db.table to 'test'@'localhost'

--- 收回用户权限:revoke select on db.table from 'test'@'localhost'

--- 数据库备份:mysqldump -uroot -p dbname > D:/backup/backup.sql

--- 多个数据库备份:mysqldump -uroot -p --databases test xuanke > D:/backup/duoshujukubackup.sql

--- 备份所有数据库:mysqldump -uroot -p --all-databases > D:/backup/allbackup.sql

--- 数据表备份:mysqldump -uroot -p test photo > D:/backup/backuptb.sql

</pre>