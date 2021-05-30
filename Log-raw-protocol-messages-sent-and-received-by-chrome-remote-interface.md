# Show protocol messages in the terminal.

To show the raw devtools protocol messages sent and received by the module.*(assuming you've installed `chrome-remote-interface` in your project)*

Just modify this file in your project `node_modules/chrome-remote-interface/lib/chrome.js` 

Add the following line after [`/lib/chrome.js#L247`](https://github.com/cyrus-and/chrome-remote-interface/blob/592274443dd441fca4a8251d5ab08e97202c0401/lib/chrome.js#L247)

```js
console.log('\x1b[36mreceive:\x1b[0m\n', message);
```

And the following line after [`/lib/chrome.js#L285`](https://github.com/cyrus-and/chrome-remote-interface/blob/592274443dd441fca4a8251d5ab08e97202c0401/lib/chrome.js#L285)

```js
console.log('\x1b[36msend:\x1b[0m\n', message);
```
You'll now see all the messages sent and received by your module.

The comment them out or remove them when you no longer need them.

# Show protocol messages in the `Debug Console` of VSCode

Alternatively, if you are using vscode you can use [logpoints](https://code.visualstudio.com/docs/editor/debugging#_logpoints) to display those messages:

The following assumes that you use vscode and have it configured for debugging your project. It also you **haven't** modified the `chrome.js` file like we did above.

Similar to the above. Open `node_modules/chrome-remote-interface/lib/chrome.js` from your `workspace`.

On Line [249](https://github.com/cyrus-and/chrome-remote-interface/blob/592274443dd441fca4a8251d5ab08e97202c0401/lib/chrome.js#L249)
* Right click on the `editor margin`
* and select `Add Logpoint...`
* type `RECV ◀ {message}`

On Line [286](https://github.com/cyrus-and/chrome-remote-interface/blob/592274443dd441fca4a8251d5ab08e97202c0401/lib/chrome.js#L286)
* Right click on the `editor margin`
* and select `Add Logpoint...`
* type `SEND ► {message}`

Then run your project via the vscode's debugger. You you'll see all the messages sent and received without editing the module.
In addition you can now expand messages.