```text
http {
    server {
        listen       80;
        server_name  localhost;
    }
    server {
        server_name dispatcher.noradle.org;
        location / {
            proxy_pass   http://127.0.0.1:9009;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }
    }
```

see <http://nginx.org/en/docs/http/websocket.html>

"proxy_pass" set to the http listening address of noradle-dispatcher with protocol prefix,  
format like "protocol://ip:port"

WARN: proxy_read_timeout default to 60s, so noradle-dispatcher must be configured to send keep-alive ping frame less than it.