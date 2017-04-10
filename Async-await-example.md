The main [example][1] but using the brand new `async`/`await` primitives (since Node.js 7.6.0).

[1]: https://github.com/cyrus-and/chrome-remote-interface/blob/master/README.md#sample-api-usage

```js
const CDP = require('chrome-remote-interface');

CDP(async (client) => {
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
    try {
        await Promise.all([Network.enable(), Page.enable()]);
        await Page.navigate({url: 'https://github.com'});
    } catch (err) {
        console.error(err);
        client.close();
    }
}).on('error', (err) => {
    // cannot connect to the remote endpoint
    console.error(err);
});
```