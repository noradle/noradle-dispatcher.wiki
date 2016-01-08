* 单 dispatcher 接收多个 db instance 的通道池支持
   - 这个对现有设计改动较大，主要是原先的数据接口都要类化
   - 设计数据库的唯一命名规范
   - client 请求 dispatcher 要增加连接哪个目标库Instance的参数
   - dispatcher 要根据client 要求的目标db绑定具体的 dbpool 实例
   - 设计要考虑同一个 db 采用 RAC, data-guard 时的情况
   - 设计要考虑使用 oracle 12c 多租户 db 的的情况

* 考虑子进程或者 web worker
  - 为每一个 db 或者 db instance 运行一个单独的进程，分担负载