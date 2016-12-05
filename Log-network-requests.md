Navigate to `https://github.com`, log all the requests made by the browser and exit when the page is fully loaded.

```js
const CDP = require('chrome-remote-interface');

CDP((client) => {
    // extract domains
    const {Network, Page} = client;
    // setup handlers
    Network.requestWillBeSent((params) => {
        console.log(params.request.url);
    });
    Page.loadEventFired(() => {
        client.close();
    });
    // enable events then start!
    Promise.all([
        Network.enable(),
        Page.enable()
    ]).then(() => {
        return Page.navigate({url: 'https://github.com'});
    }).catch((err) => {
        console.error(`ERROR: ${err.message}`);
        client.close();
    });
}).on('error', (err) => {
    console.error('Cannot connect to remote endpoint:', err);
});
```

- [Network.requestWillBeSent](https://chromedevtools.github.io/debugger-protocol-viewer/tot/Network/#event-requestWillBeSent)
- [Page.loadEventFired](https://chromedevtools.github.io/debugger-protocol-viewer/tot/Page/#event-loadEventFired)
- [Page.navigate](https://chromedevtools.github.io/debugger-protocol-viewer/tot/Page/#method-navigate)
