<h3>PHP SERVER 环境变量总结 </h3>
<pre>

$_SERVER: http://pls666.cn/test.php/test/foo?username=hbolive          //测试的url
(
    [HTTP_HOST] => pls666.cn                         //当前请求的 Host: 头部的内容

    [HTTP_REFERER]=> http://localhost/sensornet-ui/test1.php   //链接到当前页面的地址

    [SERVER_NAME] => pls666.cn                      //主机名

    [SERVER_ADDR] => 120.27.96.206                  //服务器端IP

    [SERVER_PORT] => 80

    [REMOTE_ADDR] => 116.19.167.245                 //当前请求页面的客户IP

    [DOCUMENT_ROOT] => /var/www/html/weshop/public_html/

    [REQUEST_SCHEME] => http

    [SCRIPT_FILENAME] => /var/www/html/weshop/public_html/test.php

    [SERVER_PROTOCOL] => HTTP/1.1                   //请求页面时通信协议的名称和版本

    [REQUEST_METHOD] => GET

    [QUERY_STRING] => username=hbolive              //参数部分

    [REQUEST_URI] => /test.php/test/foo?username=hbolive    //域名后部分

    [PHP_SELF] => /test.php/test/foo               //当前执行脚本的名称, 反映的是 PHP 程序本身

    [SCRIPT_NAME] => /test.php                     //反映的是程序文件本身（这在页面需要指向自己时非常有用）

    [PATH_INFO] => /test/foo

    [PATH_TRANSLATED] => redirect:/index.php/foo

    [PHP_SELF] => /test.php/test/foo              //当前执行脚本的名称, 反映的是 PHP 程序本身

    [REQUEST_TIME_FLOAT] => 1478136918.347        //脚本开始请求的时间，精度更高

    [REQUEST_TIME] => 1478136918                  //脚本开始请求的时间
)

</pre>