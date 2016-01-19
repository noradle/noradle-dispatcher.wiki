参考
-------
* [CGI,FCGI,SCGI,WCGI比较](http://blog.csdn.net/qiaofeiw/article/details/9207359)
* http://python.ca/scgi/protocol.txt
* http://www.fastcgi.com/drupal/
* http://nginx.org/en/docs/http/ngx_http_scgi_module.html
* http://nginx.org/en/docs/http/ngx_http_fastcgi_module.html

SCGI 思路
---------

### connection graph

```text
                                       (parse scgi protocol stream data)
         (scgi)                           (scgi)      v
nginx  ----------> noradle-dispatcher  -----------> oracle
                           ^
         (just pipe connection to a free oracle connection)

```

### process cycle
* 使用 unix domain socket 连接 nginx 和 noradle-dispatcher
* 使用 nginx scgi_param 配置
  - 指定连接到那个 db,
  - 指定连接到那个 dbu，
  - 指定连接 noradle-dispatcher 的那个监听口 (代表了 oracle 实例和 dbu 的组合)
* noradle-dispatcher
* oracle 可以直接读 SCGI 内容
  - noradle-dispatcher 对原始包前增加 noradle 协议内容，主要是 protocol=SCGI，而不是 HTTP/DATA/NDBC
  - 发送给 oracle 的 request header 需要解析，名称从大写改成小写，换行分隔符从“\0”改成“\r\n”
* 实现和 noradle-http 类似的 noradle-scgi 模块
  - 不解析 http 格式 request，解析 scgi 格式的 request，但是同样的对 url,query-string,cookie 进行解析后再发送到oracle
  - 实现 in-process, 直接调用 in-process dispatcher API 接口发送请求，接受响应

### goodness
* nginx pipe to noradle-dispatcher then dispatch to oracle, noradle-dispatcher doesn't parse request/response content, just dispatch, lowest overhead, best performance
* only one noradle-dispatcher can hold all oracle reverse connections and dispatch all nginx SCGI request, configuration is minimal, just listen port/path to oracle db/dbu mapping is ok


FCGI
--------

### connection graph
```text
              (dispatch on connect and kept mapping)  (parse fcgi protocol stream data) 
         (FastCGI)              v                                v
nginx ===============> noradle-dispatcher <=========== oracle server processes
  (multiple connections kept)   ^
                    (just as a multi-path tunnel)
```

advantages of direct dispatch
------------------------------
* node.js do dispatch only, do no parse tunneled data
  - lowest overhead
  - one process is ok, no need for cluster, just simple
  - any version of node.js is ok, if only support stream that can pause/resume, do flow control
* a big nginx server and a group of oracle 12c cloud databases
  - all internet request go to nginx server and dispatch to oracle databases
  - one server deploy nginx in DMZ
  - all other servers deploy oracle12c
  - create pluggable databases on these oracle cloud database
  - the architecture is just clear and simple

``` text
              (with dispatcher)      (pluggable databases)     
  clients   |   nginx server   |  oracle cloud database servers
------------|------------------|--------------------------------
(internet)  |    (DMZ area)    |          (intranet)
           HTTP             SCGI/FCGI  
```