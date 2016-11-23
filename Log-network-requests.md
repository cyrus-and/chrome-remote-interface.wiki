Navigate to `https://github.com`, log all the requests made by the browser and exit when the page is fully loaded.

```js
const CDP = require('chrome-remote-interface');

CDP(function (client) {
    client.Network.requestWillBeSent(function (params) {
        console.log(params.request.url);
    });
    client.Page.loadEventFired(function () {
        client.close();
    });
    client.Network.enable();
    client.Page.enable();
    client.once('ready', function () {
        client.Page.navigate({'url': 'https://github.com'});
    });
}).on('error', function (err) {
    console.error('Cannot connect to remote endpoint:', err);
});
```