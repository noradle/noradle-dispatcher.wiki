参考
-------
* [CGI,FCGI,SCGI,WCGI比较](http://blog.csdn.net/qiaofeiw/article/details/9207359)
* http://python.ca/scgi/protocol.txt
* http://nginx.org/en/docs/http/ngx_http_scgi_module.html

SCGI 思路
---------
* 使用 unix domain socket 连接 nginx 和 noradle-dispatcher
* 使用 nginx scgi_param 配置
  - 指定连接到那个 db,
  - 指定连接到那个 dbu，
* oracle 可以直接读 SCGI 内容
  - noradle-dispatcher 对原始包前增加 noradle 协议内容，主要是 protocol=SCGI，而不是 HTTP/DATA/NDBC
  - 发送给 oracle 的 request header 需要解析，名称从大写改成小写，换行分隔符从“\0”改成“\r\n”
* 实现和 noradle-http 类似的 noradle-scgi 模块
  - 不解析 http 格式 request，解析 scgi 格式的 request，但是同样的对 url,query-string,cookie 进行解析后再发送到oracle
  - 实现 in-process, 直接调用 in-process dispatcher API 接口发送请求，接受响应
