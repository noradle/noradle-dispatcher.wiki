Welcome to the noradle-dispatcher wiki!

大纲
==========

核心功能
--------

* 

增强
--------

* 网络增强
  - 不直接通过 TCP 建立私有的握手过程，而是通过 http 协议握手，然后 upgrade connection
  - 支持 https 接入，提供通信安全性，端到端的相互认证
  - 可以通过 node.js/nginx 等常用代理来反向代理内部的 noradle-dispatcher
* 健壮性
  - 支持端到端 ping/pong 包，用于保持中间带状态网元(如防火墙NAT转换状态)、心跳检测
  - 支持端到端的 graceful quit 信号处理，确保在途请求处理完毕才最终退出

和 oracle 网络架构比较
=====================

noradle-dispatcher 更像是 oracle listener 而不是 oracle dispatcher
-----------------------------------------------------------------

每个 oracle db instance 启动后，会自动向 LOCAL_LISTENER 参数指定地址的 oracle listener 注册器服务，
这样当有客户端连接 listener，listen 就可以将TCP句柄转移给 oracle instance 中的服务进程。

noradle 启动 db server processes 后，各个进程也是向 noradle-dispatcher 注册自己。

区别在于，oracle 是数据库实例向 listener 注册，而 noradle 是每个对应组的服务进程向 noradle-dispatcher 注册。

1 serve 1, 1 vs n
-----------------------
* oracle dispatcher 只服务于一个 db instance，并且属于该 db instance
* noradle dispatcher 可以服务于多个 db instance，可以是一个 db 的(RAC/DG)，也可以是不同的

server process share 不同
* oracle 下，一个 dispatcher 接受的请求可以被所有的 share server process 处理
* noradle 下，一个 noradle-dispatcher 独占一组 noradle server process，之间不共享，用于不同应用不同业务负载的隔离切分


Roadmap 路线图
=========

* 日志提升
  - log ([debug](https://github.com/visionmedia/debug) based) log should classified more clear
  - 对于日志输出，分类要更加精细，容易从日志中看出系统运行过程。
  - 同时，日后可以将日志改成事件流，在 noradle-console 中实时查看。
* 支持 https
  - client can make security connection to noradle-dispatcher
  - prevent password leakage
  - encrypt transport data
  - prevent middle proxy to see the exchanged data between client and dispatcher, allow http tunnel only
* can serve behind proxy
  - can behind node.js based proxy, such as [http-proxy](https://github.com/nodejitsu/node-http-proxy#readme)
  - can behind [nginx](http://nginx.org/)
* keep-alive to sustain TCP(NAT) state
  - for oracle, client, console(realtime data)
* configuration
  - use oracle's configuration data
  - only config http/https ports
* support multiple db instances
  - all oracle connection from one db instance one cfg_id will incorporate into one pool
  - statistics should bring into pool, not global data
* 参考 [websocket](http://blog.csdn.net/stoneson/article/details/8073285) 协议，拿来器优点
  - 大的 frame 分片，防止传输被一个请求独占，不过 noradle 已经将上传文件留下不发往db，因此意义不是很大
  - Opcode:4位操作码，包括 text/binary/ping/pong/close，这个 noradle 已经引用 frame type，而且 slotID=0 代表管理包 ping/pong/quit
  - payload length 不定长，noradle 是定长4个字节，对于单个 frame 2G/4G 足够用了。