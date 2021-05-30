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