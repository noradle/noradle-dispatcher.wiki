直接在各种类型的 noradle client 中 require('dispatcher') 然后使用其 API 发送请求，接受响应。

```javascript
var dispatcher = require('noradle-dispatcher');

dispatcher.listen('监听oracle反向连接的TCP地址');

dispatcher.request( header, body, function(res) {
   res.headers;
   res.on('data'); ...
   res.on('end'); ...
});
```