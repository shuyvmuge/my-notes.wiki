<h3>Ubuntu14.04下配置Apache 支持.htaccess 文件重写路由<h3>

<pre>

1.   sudo a2enmod rewrite

2.   打开 /etc/apache2/apache2.conf

3.   修改为
     &lt;Directory /var/www/&gt;
            Options Indexes FollowSymLinks
            AllowOverride All
            Require all granted
     &lt;/Directory&gt;

4.   sudo service apache2 restart

</pre>
