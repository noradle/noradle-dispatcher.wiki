noradle-dispatcher 的协议受到了 websocket/fastcgi 两个协议的启发。

* client/server 点对点通信采用单TCP/stream链路，不会为各个请求单独创建连接
* 基于 frame 的多路复用，通过 frame 中的 req id 或者 slot id 来区分并发的请求响应 frame
* frame 分为应用类和管理类，id 分别为大于0，和等于0
* 应用类别的frame: 一个请求或响应都是一个 frame 流，由 head,body/end/exception 等等不同类别的 frame 组成一个完成的请求和响应
* 管理类别的frame：往往一个frame单独就是一个完整的请求或者响应，不用流
* 管理frame有 ping/pong frame 机制，实现端到端 keep-alive 和心跳检测
* 管理frame有 quit frame 机制，实现端到端的安全退出

但是 noradle-dispatcher 没有使用一些 websocket/fastcgi 的特性和机制，目的是为了简化设计，降低处理负载(而不是轻微的降低网络负载)。

* 长度指示变长机制
* frame 分片和组装