<pre>
一、
1 cd /etc/apache2/mods-enabled/ 
2 ln -s /etc/apache2/mods-available/ssl.conf ./
3 ln -s /etc/apache2/mods-available/ssl.load ./
4 ln -s /etc/apache2/mods-available/socache_shmcb.load ./

二、
apachectl configtest 

三、
sudo service apache2 restart

四、
导入文件

五、
1 cd /etc/apache2/mods-enabled/
2 sudo vim ssl.conf
    修改
    SSLProtocol all -SSLv2 -SSLv3

六、
1 cd /etc/apache2/sites-available/
2 sudo vim default-ssl.conf 
    修改
    SSLCertificateFile      /etc/apache2/ssl/213974406010850.pem 
    SSLCertificateKeyFile /etc/apache2/ssl/213974406010850.key 
    SSLCertificateChainFile /etc/apache2/ssl/chain.pem 

七、
 1 ln /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-enabled/ 

八、 
sudo service apache2 restart


重定向、
九、
1 cd /etc/apache2/sites-avaliable
2 cp 000-default.conf mydomian.rewrite.conf
3 vim mydomian.rewrite.conf
    修改
    RewriteEngine on
    ServerName mydomian.com
    ServerAlias www.mydomian.com
    RewriteRule (.*) https://%{SERVER_NAME}$1 [R]

十、
sudo service apache2 restart
</pre>