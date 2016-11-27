It's possible to connect with several [options](https://github.com/jasonLaster/chrome-remote-interface#cdpoptions-callback). e.g. *host*, *port*



```js
const CDP = require('chrome-remote-interface');

/*
  - startup logic
  - resume node process if it's waiting on the debugger
  - log the new scripts
*/
function handleNodeConnection(client) {
  const {Runtime, Debugger} = client;

  Runtime.enable();
  Debugger.enable();
  Debugger.setPauseOnExceptions({'state': 'none'});
  Debugger.setAsyncCallStackDepth({'maxDepth': 0});
  Runtime.runIfWaitingForDebugger();

  Debugger.scriptParsed(resp => console.log(resp));
}


/*
  Connection with a couple of options
  1. set a port (same as default)
  2. override the chooseTab logic
*/
function connectionWithOptions() {
    CDP({
        port: 9222,
        chooseTab: () => 0
    })
      .then(handleConnection)
      .catch( e => console.error(e));
}
```