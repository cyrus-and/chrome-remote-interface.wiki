Take a PNG screenshot of the currently displayed page once the URL finished loading.

```js
const CDP = require('chrome-remote-interface');
const fs = require('fs');

CDP(async (client) => {
    const {Page} = client;
    try {
        await Page.enable();
        await Page.navigate({url: 'https://github.com'});
        await Page.loadEventFired();
        const {data} = await Page.captureScreenshot();
        fs.writeFileSync('scrot.png', Buffer.from(data, 'base64'));
    } catch (err) {
        console.error(err);
    }
    await client.close();
}).on('error', (err) => {
    console.error(err);
});
```

- [Page.captureScreenshot](https://chromedevtools.github.io/debugger-protocol-viewer/tot/Page/#method-captureScreenshot)
- [Page.printToPDF](https://chromedevtools.github.io/debugger-protocol-viewer/tot/Page/#method-printToPDF)


--------------------

Take a full page screenshot.

See writeup and code here: https://medium.com/@dschnr/using-headless-chrome-as-an-automated-screenshot-tool-4b07dffba79a?1