<h1>阿里ubuntu 14.04配置二级域名</h1>

<pre>

1.在服务器上进入域名解析配置二级域名，主要填写两个字段：
  ①主机记录，即二级域名，例如给域名pls666.cn 配置一个二级域名为bbs.pls666.cn,主机记录填bbs
  ②记录值，即公网IP

2.配置Apache
  ①在在需要的目录下建立站点目录文件夹，例如：bbs
  ②在 /etc/apache2/sites-available 下建立二级域名要访问的站点可访问文件，
   例如000-bbs.conf, (默认访问为000-default.conf，可以将默认访问文件复制修改为000-bbs.conf)，
   在文件里添加ServerName 例如：bbs.pls666.cn，
   修改DocumentRoot 例如：/var/www/bbs/(①中建立的目路径)
  ③进入 /etc/apache2/sites-enabled 建立连接以启用服务
   例如：sudo ln -s ../sites-available/000-bbs.conf
  ④重启Apache

3.成功！

</pre>