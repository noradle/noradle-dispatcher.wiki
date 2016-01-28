那么 noradle 拥抱 nginx 的意义何在呢？
-------------------------------------

首先看下三大 web 服务器(不包含基于node.js的）的比较 <http://www.blogjava.net/daniel-tu/archive/2008/12/29/248883.html>

<https://www.nginx.com/blog/building-great-app-just-beginning-deliver-scale/>

* nginx 比基于 node.js 的 http 服务效率更高
  - reverse proxy 可以支持灵活的 cache 配置
  - gzip
  - 解放 noradle-http 的 http 协议处理开销
  - 这样 oracle pl/sql servlet 只需要实现业务功能，省去压缩、缓存管理的负担
* nginx 作为统一的发布端口后台可以集成大量不同类型技术开发的后台服务
  - CGI/SCGI/FCGI/WCGI
  - reverse http proxy, support websocket
* 网站的静态文件部分可以直接使用 nginx 提供，并结合各种 cache/cdn 方案，达到性能最大化，可靠性更佳
* noradle 可以和其他技术(python,java,php...)一起挂接到 nginx 下，使用同一个域名、同一个端口服务
  - 产生一定的 mashup 效果，具体的，通过 ajax 相同域名调用其他技术开发的 url
  - 通过 fastcgi 协议，可以使用某种语言开发的 authorizer 控制用其他语言开发的 servlet 是否运行访问

nginx plus 收费的影响
--------------------

* 基本功能 nginx 就有，不需要 nginx
* advanced load balancing 因为是由 noradle-dispatcher 完成 load balancing ，而不是 nginx，所以无需 nginx-plus
* session persistence 
  - 通过配置 nginx 传递指定 cookie 名字的值给 noradle-http 来实现
  - 使用 signed-cookie 替代 session
* advanced cache control
  - noradle-http 自带
  - noradle-oracle-server 自带，在 db 内保存 cache
* 动态调整负载均衡
  - noradle-dispatcher 架构本来就可以更佳动态的按照 client 分配并发数资源

那么 Apache 呢？
---------------
* apache 从 2.2 开始才支持 event MPM，可以只用一个线程 hold 所有的 idle keep-alived connection，减少线程需求量，但是不保证线程安全，不保证稳定
* apache 从 2.4 开始才支持 mod-fastcgi