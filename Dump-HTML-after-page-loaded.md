To dump the html of whole page after the whole page completely loaded. This is normally for a dynamic page rendered by JS at runtime, which data is loaded by AJAX.

```js
const CDP = require('chrome-remote-interface');

function dumpOuterHtml(runtime) {
  return runtime.evaluate({
    expression: 'document.documentElement.outerHTML'
  }).then((result) => {
    const html = result.result.value;
    return html;
  });
}

CDP(async(client) => {
  const { Network, Page, Runtime } = client;

  try {
    await Network.enable();
    await Page.enable();
    await Page.navigate({ url: 'https://github.com' });
    await Page.loadEventFired();

    const result = await dumpOuterHtml(Runtime)
    console.log(result)

  } catch (err) {
    console.error(err);
  } finally {
    client.close();
  }
}).on('error', (err) => {
  console.error(err);
});

```