noradle 内部网络协议 web 化，和由此带来的设计优化，包括：

* client/oracle/console 连接 dispatcher 的认证方式统一，简化，可定制化
* dispatcher 直接提供json状态服务，不再需要通过额外 console 应用通过 dnode 协议访问间接提供
* dispatcher 删除了的 dnode 的依赖，增加对 basic-auth 第三方模块(解析http basic authentication)依赖* console 直接通过普通 http 请求访问 dispatcher 服务，获取系统状态
* console 直接 http 访问 dispatcher，不用再依赖 dnode module 和相应的私有协议
* 原有的 frame stream 协议得到简化，不再处理头信息和认证* client/oracle 都可以直接通过Http upgrade请求进行身份说明认证的握手过程，成功后直接socket通信
* oracle 通过 upgrade 握手包建立到 dispatcher的链接，其中提供了更全面的身份和标识信息
* 确认安全不考虑采用 http digest 挑战码（完全避免密码明码传输）
* 安全机制更为灵活，可以采用 https 接入

* 确定了认证功能自定义接口规范 check(role,name,pass,cip,secure)，根据访问dispatcher的角色(client/console/oracle)，用户名密码，客户端IP，是否通过加密通道链接5个参数才确定是否允许握手通过，可以支持各种灵活的策略，系统默认采用的内置策略是位于同一局域网下可以访问dispatcher。
* 确定启动新项目 noradle-auth，来支持标准化的基于静态配置文件的认证和配置获取功能
* 对 noradle-dispatcher 项目进行重构，将逻辑清晰的分布到三个字文件中，分别负责配置获取和全局设置、服务器启动和握手处理、具体的frame交换和服务。
* 测试 https 支持
  - dispatcher 支持 https 证书和监听端口配置，根据配置决定是否启动 https 服务
  - noradle-client 创建 dbpool 增加 secure 参数，控制是否使用 https 访问 dispatcher
  - oracle 学习尝试下通过 oracle wallet 来创建到 dispatcher 的 https 连接
  - 采用 https 接入 dispatcher 后，可以完整的提供认证和传输的安全性，直接利用ssl提供的各种安全机制，特别是以后可以基于身份证书进行接入者的认证，不再需要密码。
  - 该举措将使得 noradle 可以应用到对安全要求极为苛刻的应用场景，特别是在互联网公网上
* 测试是否可以将 noradle-dispatcher 部署到 proxy 后，反向代理访问
  - 测试通过 uniproxy(基于http-proxy模块，node.js 社区最流行的代理)
  - 测试通过 nginx 代理(性能最佳的传统模式的web服务器)
  - 该举措的意义在于可以将dispatcher部署到企业的统一对外web端口后，实现dispatcher的负载均衡，实现在各种云平台上部署服务
  - http/websocket 化协议改造，将大大提升 noradle 的通达性，穿透各种防火墙的阻断，增加其应用场景
  - 去除系统部署时对网管人员的依赖
