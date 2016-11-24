Create a new tab, attach to it (injecting some JavaScript code) and close it.

```js
const CDP = require('chrome-remote-interface');

CDP.New().then((tab) => {
    return CDP({chooseTab: tab});
}).then((client) => {
    return client.Runtime.evaluate({
        expression: 'alert("Closing this tab...")'
    }).then(() => {
        const tab = client.chooseTab;
        return CDP.Close({id: tab.id});
    });
}).catch((err) => {
    console.error(err);
});

```