<h2>常用命令</h2>

<pre>

dpkg -l |grep ^rc|awk '{print $2}' |sudo xargs dpkg -P   清除残余的配置文件

apt-get –purge remove  卸载并清除配置文件

apt-get autoremove  卸载孤立软件

sudo apt-get upgrade  更新已安装的软件

adduser username    在home下生成用户目录并创建用户

usermod -g 用户组 + 用户名     修改用户所属组

</pre>