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