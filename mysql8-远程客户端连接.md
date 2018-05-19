1. `update user set host='%' where user='root';` //root用户可以通过所以主机地址访问
2. `GRANT ALL ON mydb.* TO 'root'@'%';` //设置数据库操作权限
3. `GRANT USAGE ON *.* TO 'root'@'%' WITH GRANT OPTION;` //设置用户操作权限
4. `ALTER USER 'root'@'%' IDENTIFIED BY 'pls001459' PASSWORD EXPIRE NEVER;` //更改密码加密方式
5. `ALTER USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY 'pls001459';` //更改用户密码
6. `FLUSH PRIVILEGES;` //刷新权限
7. `alter user 'root'@'%' identified by 'pls001459';` //再次重置用户密码