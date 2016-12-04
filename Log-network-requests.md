Navigate to `https://github.com`, log all the requests made by the browser and exit when the page is fully loaded.

```js
const CDP = require('chrome-remote-interface');

CDP((client) => {
    client.Network.requestWillBeSent((params) => {
        console.log(params.request.url);
    });
    client.Page.loadEventFired(() => {
        client.close();
    });
    client.Network.enable();
    client.Page.enable();
    client.once('ready', () => {
        client.Page.navigate({url: 'https://github.com'});
    });
}).on('error', (err) => {
    console.error(err);
});
```

- [Network.requestWillBeSent](https://chromedevtools.github.io/debugger-protocol-viewer/tot/Network/#event-requestWillBeSent)
- [Page.loadEventFired](https://chromedevtools.github.io/debugger-protocol-viewer/tot/Page/#event-loadEventFired)
- [Page.navigate](https://chromedevtools.github.io/debugger-protocol-viewer/tot/Page/#method-navigate)
