Omit the callback to use the Promise API for the connection.

```js
const CDP = require('chrome-remote-interface');

CDP().then((client) => {
    console.log('Connected!');
    client.close();
}).catch((err) => {
    console.error(err);
});
```
