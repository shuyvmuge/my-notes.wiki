<h3>在Ubuntu 14.04服务器主机上搭建lamp环境（Apache2+PHP5+mysql）</h3>
<pre>

默认服务器主机已经安装了Apache，可先通过访问主机IP检测一下是否已经安装，如果安装，下面Apache的安装就可以省略了。

<b>安装Apache</b>

1.   sudo apt-get update
2.   sudo apt-get install apache2 （执行后需要选择Y/n，是否继续执行，记得选择Y回车）
3.   输入 apache2 -v 检测是否安装成功;
 

<b>安装php5</b>

4.   sudo apt-get install php5 （执行后需要选择Y/n，是否继续执行，记得选择Y回车）;
5.   输入 php5 -v 检测是否安装成功;
6.   输入 cat /etc/apache2/mods-enabled/php5.load 查看Apache是否已经加载了php模块;
 

<b>安装mysql</b>

7.   sudo apt-get install mysql-server （执行后需要选择Y/n，是否继续执行，记得选择Y回车）;
8.   接下来会要求你设置数据库的root密码，（需要确认再输入一次）设置的就是以后连接数据库数时的密码，请记好;
9.   输入 sudo apt-get install php5-mysql安装mysql扩展;
10.  输入 cat /etc/php5/mods-available/mysql.ini 检测php是否加载了mysql扩展; 
11.  输入 sudo service mysql restart 重启mysql;
12.  输入 sudo service apache2 restart 重启 Apache;


上面操作可以使用一条命令全搞定：sudo apt-get install apache2 php5 mysql-server php5-mysql
自此，安装结束，默认情况下已经可以从浏览器访问 /var/www/html下的项目了！


</pre>