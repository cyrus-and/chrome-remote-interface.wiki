Create a new tab, attach to it (injecting some JavaScript code) and close it.

```js
const CDP = require('chrome-remote-interface');

CDP.New().then((target) => {
    return CDP({target});
}).then((client) => {
    return client.Runtime.evaluate({
        expression: 'alert("Closing this tab...")'
    }).then(() => {
        const id = client.target.id;
        return CDP.Close({id});
    });
}).catch((err) => {
    console.error(err);
});
```

Same example opening a specific URL and specifying host and port:

```js
const CDP = require('chrome-remote-interface');

const host = '10.10.10.10';
const port = 9955;

CDP.New({url: 'http://example.com', host, port}).then((target) => {
    return CDP({target});
}).then((client) => {
    return client.Runtime.evaluate({
        expression: 'alert("Closing this tab...")'
    }).then(() => {
        const id = client.target.id;
        return CDP.Close({id, host, port});
    });
}).catch((err) => {
    console.error(err);
});
```