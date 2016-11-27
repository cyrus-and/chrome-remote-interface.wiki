All of the `CDP` methods have a [promise](https://github.com/cyrus-and/chrome-remote-interface/blob/master/lib/devtools.js#L120-L143) implementation in addition to callbacks.


##### Connecting
```js
const CDP = require('chrome-remote-interface');

CDP()
 .then(client => { ... })
 .catch(console.error);
```

##### List Connections
```js
const CDP = require('chrome-remote-interface');

CDP.List()
 .then(client => { ... })
 .catch(console.error);
```