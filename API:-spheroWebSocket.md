## spheroWebSocket(config)

```js
var spheroWebSocket = require("sphero-websocket");
var spheroWS = spheroWebSocket({
  // config
  // See https://github.com/comozilla/sphero-websocket/wiki/Config
});
```

戻り値 : Object
- [events](https://github.com/comozilla/sphero-websocket/wiki/API:-events) (EventEmitter)
- [spheroServer](https://github.com/comozilla/sphero-websocket/wiki/API:-spheroServer) : SpheroServer。orb、clientの追加＆削除が可能
