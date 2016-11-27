When you're connecting to node, there are two things to keep in mind:

1. the default port is `9229`. You'll see the port when you run `node --inspect`
2. if you run `node --inspect --debug-brk` to pause on the first line, you'll need to call `Runtime.runIfWaitingForDebugger` to resume the debugger when the connection is made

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
  Connect to node and list parsed scripts
*/
function connectToNode() {
  CDP({port: 9229}).then(handleNodeConnection);
}
```