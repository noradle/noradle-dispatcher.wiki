Welcome to the noradle-dispatcher wiki!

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