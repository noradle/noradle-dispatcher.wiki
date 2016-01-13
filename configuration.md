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

todo:
* 实现默认连接验证只看客户端IP，如果ip实在同一个局域网，则通过
* 如滚配置 -a --auth 
  - 可以是目录、js文件、JSON文件  
    it can be a directory, js file, JSON file
  - 只要require完，.auth 是一个函数，就是用函数验证  
    if require(path).auth is function, it must implement function(role,name,pass,cip,secure)
  - 如果 require 完, .auth 得到是一个 object，就是标准格式的权限配置文件，通常放到 pm2.json 中  
    if require(path).auth is object, it must be a static authentication configuration file, normally in pm2.json