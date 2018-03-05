1. [三种方法查看MySQL数据库的版本](http://www.cnblogs.com/kzwrcom/p/6014544.html). u can find the php version in the localhost/xampp/ page. 
2. xampp apache start failed may due to a blocked port, u can use the `Netstat` in the xampp control panel to check the port-using details. if one of the main port(80) or the ssl port(443) is used, u only need to [change the ports(80/443 to 8080/4430 or whatever) in the config files for apache](http://blog.csdn.net/qq_20916555/article/details/49538667), u can also kill the corresponding pid if it's not important. After change the port, u should use `http://localhost:8080/xampp` to visit the homepage, use `http://localhost:8080/phptest/a.php` to visit xampp\htdocs\phptest\a.php. 
3. [url格式](https://baike.baidu.com/item/URL%E6%A0%BC%E5%BC%8F/10056474?fr=aladdin#1)
4. 在搭建phpstorm+xampp+xdebug环境时，若php\ext下没有php_xdebug.dll，需要根据Php的版本到[xdebug官网](https://xdebug.org/download.php)去下载对应版本的xdebug，否则在phpstorm中配置时会显示failed loading the dll file。可以到[phpinfo](http://localhost/dashboard/phpinfo.php)中查看具体Php版本信息，然后把phpinfo全部(ctrl+A)复制粘贴到https://xdebug.org/wizard.php中, 会生成需要下载的xdebug版本。
5. 

