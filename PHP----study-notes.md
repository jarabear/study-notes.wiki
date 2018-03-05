1. [三种方法查看MySQL数据库的版本](http://www.cnblogs.com/kzwrcom/p/6014544.html). u can find the php version in the localhost/xampp/ page. 
2. xampp apache start failed may due to a blocked port, u can use the `Netstat` in the xampp control panel to check the port-using details. if one of the main port(80) or the ssl port(443) is used, u only need to [change the ports(80/443 to 8080/4430 or whatever) in the config files for apache](http://blog.csdn.net/qq_20916555/article/details/49538667), u can also kill the corresponding pid if it's not important. After change the port, u should use `http://localhost:8080/xampp` to visit the homepage, use `http://localhost:8080/phptest/a.php` to visit xampp\htdocs\phptest\a.php. 
3. [url格式](https://baike.baidu.com/item/URL%E6%A0%BC%E5%BC%8F/10056474?fr=aladdin#1)
4. 在搭建phpstorm+xampp+xdebug环境时，若php\ext下没有php_xdebug.dll，需要根据Php的版本到[xdebug官网](https://xdebug.org/download.php)去下载对应版本的xdebug。可以到[phpinfo](http://localhost/dashboard/phpinfo.php)中查看具体Php版本信息。如下图(ps:apache version:Apache/2.4.27 (Win32) OpenSSL/1.0.2l PHP/7.1.9）,所以要下载的版本为VC14 32bit，要NTS的版本，即不带TS的，之前配置时，下载TS版本的在phpstorm中显示failed load the xdebug.dll file。
![phpinfo](https://github.com/jarabear/study-notes/phpinfo.PNG)
Compiler	MSVC14 (Visual C++ 2015)
Architecture	x86
Zend Extension Build	API320160303,TS,VC14
PHP Extension Build	API20160303,TS,VC14
5. 

