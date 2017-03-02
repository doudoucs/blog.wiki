###TODO::nginx是什么

###nginx和php之间怎么通信?

php主要是使用php-fpm工作

php-fpm：PHP-FastCGI Process Manager,PHP 的FastCGI进程管理器

FastCGI：是一个常驻(long-live)型的CGI（公共网关接口）、FastCGI接口在Linux下是socket，FastCGI 子进程完成处理后将标准输出和错误信息从同一连接返回Web Server。当FastCGI子进程关闭连接时， 请求便告处理完成。FastCGI子进程接着等待并处理来自FastCGI进程管理器(运行在Web Server中)的下一个连接。

1. 通过nginx的server配置，来实现监听哪个ip+端口发的http请求
	```
	server {
    listen       80;
    server_name  xhprof.jy.com;
    ....
    }
    
    该server就是监听本机所有IP+80端口的。
    如果多个server的 listen IP 和端口号一模一样， Nginx 通过请求头中的 Host 与 server_name进行匹配，选择最合适的server来处理请求。
   server_name 支持通配符（*）、正则表达式等 
	
	```

2. 当选择好 server 之后，Nginx 会根据 URI 选择合适的 location 来决定代理请求或者返回文件

  location 指令接受两种类型的参数：
  
  1）正则表达式：
  ```
  匹配已.php结尾的URI
 
  location ~ \.php$ {
    try_files      $uri = 404;
    fastcgi_pass   127.0.0.1:9000;  //指定FastCGI服务器监听地址与端口
    fastcgi_index  index.php;
    fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
    include        fastcgi_params;
}

 . 要写成 \.
  以 ~ 开头表示大小写敏感
  以 ~* 开头表示大小写不敏感
  
  
  
  ```
  
  2）	前缀字符串（路径名称）
  ```
  location /some/path/ {
    ...
}

	URI 必须严格的以它开头。
	例如对于/some/path/参数，可以匹配/some/path/document.html ，但是不匹配 /my-site/some/path
  
  ```

3. server里的location配置fastcgi_pass会把PHP请求交给127.0.0.1：9000去处理。Php-fpm.conf 里配置了listen = 127.0.0.1:9000 ，这样一个请求，就通过nginx传达给了php。

###apache和php之间怎么通信?
最常用的是module模式：load module php5apache2_2.dll，php作为apache的一个模块运行，随apache一起启动，属于一个进程，之间的通信是内部通信。


###nginx和apache各自的优缺点
**nginx的优点**：抗并发，低资源、低消耗。nginx 处理请求是异步非阻塞的（多个连接（万级别）可以对应一个进程），而apache 则是阻塞型的（一个连接对应一个进程）

**apache的优点**：	比nginx 的rewrite 强大。少bug相对稳定


