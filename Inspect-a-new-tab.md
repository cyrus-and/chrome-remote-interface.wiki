Create a new tab, attach to it, load an URL wait for the load event and close it.

```js
const CDP = require('chrome-remote-interface');

async function navigateInANewTab(url, host, port) {
    const target = await CDP.New({host, port});
    const {Page} = await CDP({host, port, target});
    await Page.enable();
    await Page.navigate({url});
    await Page.loadEventFired();
    await CDP.Close({id: target.id});
}

navigateInANewTab('https://github.com'
                  /* optional host */
                  /* optional port */);
```