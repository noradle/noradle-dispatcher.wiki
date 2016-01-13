configuration of noradle-dispatcher have 3 parts
* listening address configurations, can listen to http,https,unix-pipe
* client/oracle/console authentication configuration
* client concurrent slots configuration

noradle-dispatcher have a minimised core.

如果
* 监听地址只通过命令行支持 http/https/pipe 三种方式，每种方式只允许监听一个地址
* oracle 给予各个 client 的虚拟并发数都在 oracle 配置并且给与到 dispatcher
* dispatcher 只配置各个终端是否允许访问，可以不设置配置文件或者实现验证接口的module

那么 noradle-dispatcher 可以说基本上就不用配置文件，只需要用命令行参数启动即可。