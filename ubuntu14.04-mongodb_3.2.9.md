<h3>在ubuntu 14.04服务器主机上安装mongodb_3.2.9，并添加php mongodb扩展</h3>

<pre>

我已我安装在/home/ubuntu/usr/local目录下为例;

<b>安装mongodb</b>
1.  可以去官网下载https://www.mongodb.com/download-center?jmp=nav ，下载的时候一定要选择Linux对应的版本;

2.  将下载的压缩包解压至想要安装的目录，我解压到：/home/ubuntu/usr/local 目录不存在可以自己建，解压后mongodb的

    文件夹也是可以重命名的，我最终目录：/home/ubuntu/usr/local/mongodb_64-3.2.9/ 在该目录下建立一个logs目录用来存放日志文件;

3.  输入 sudo mkdir -p  /data/db 在系统根目录建立数据库目录用来存放数据库文件，如果创建在其他目录的话，每次启动都

    会报找不到 data/db 目录的错误;

4.  启动mongodb服务需要执行这一条命令  

    sudo /home/ubuntu/usr/local/mongodb_64-3.2.9/bin/mongod  --dbpath=/data/db 
    --logpath=/home/ubuntu/usr/local/mongodb_64-3.2.9/logs/log.txt; 

5.  启动成功后，另起一个终端执行 sudo /home/ubuntu/usr/local/mongodb_64-3.2.9/bin/mongo 就能打开mongodb自带的终端工具;

6.  通过4和5 每次启动服务和终端都要带上长长的路径非常不方便，这时我们可以配置环境变量解决这个问题，执行

         sudo vim /etc/environment

    打开后environment文件,在PATH字符串“中”以冒号分割加上mongodb_64-3.2.9下bin目录的绝对路径,在终端执行

         source /etc/environment 

    使其立即生效或者重启服务器即可。现在就可以在任何目录下直接通过mongod启动服务,mongo打开终端工具;



<b>为php添加mongodb扩展</b>
7.  执行 sudo pecl install mongo  如果有报错误, 那就要先执行 sudo apt-get install php-pear php5-dev 安装pecl，然后再执行 

    sudo pecl install mongo 进行安装。

8.  打开php配置文件 sudo vim /etc/php5/apache2/php.ini 在文件中添加如下代码：

             extension=mongo.so

             extension=/usr/lib/php5/20121212/mongo.so

9.	在网根目录下创建一个php文件echo 输出phpinfo(); 查看mongodb扩展有没有添加成功;
</pre>