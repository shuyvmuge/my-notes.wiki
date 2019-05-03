1.设置开启event scheduler

SET GLOBAL event_scheduler=1;

2.验证event_scheduler是否已经开启

show variables like '%event%';  #值为 ON 表明已开启

SHOW VARIABLES LIKE 'event_scheduler';

3.创建event

DROP EVENT IF EXISTS e_delete_upvote;
 CREATE  EVENT e_delete_upvote   
 ON SCHEDULE EVERY 1 day STARTS date_add(concat(current_date(), ' 00:00:00'), interval 0 second)
 ON COMPLETION PRESERVE ENABLE
 DO
 TRUNCATE TABLE dreamland.upvote;
 
#说明：
 ON SCHEDULE EVERY 1 day 指定循环间隔为每天执行
 STARTS date_add(concat(current_date(), ' 23:59:00'), interval 0 second) 指定运行时间为23:59:00
 ON COMPLETION PRESERVE ENABLE 指定创建完成后即启用，否则需手动启动

4.手动关闭事件

ALTER EVENT e_delete_upvote DISABLE;

5.手动该事件为可用

ALTER EVENT e_delete_upvote ENABLE;

6.查看已有的定时事件任务

SHOW EVENTS;

7.删除事件

DROP EVENT e_delete_upvote;

注意：真实的开发环境中，会遇到mysql服务重启或者断电的情况，此时则会出现事件调度器被关闭的情况，所有事件都不在起作用，要想解决这个办法，则需要在mysql.ini文件中加入event_scheduler = ON; 的语句
--------------------- 
作者：坏菠萝 
来源：CSDN 
原文：https://blog.csdn.net/abcwanglinyong/article/details/79986023 
版权声明：本文为博主原创文章，转载请附上博文链接！