This warning page is *modal* and requires user action which cannot happen in headless mode thus causing the page loading to hang. The following example shows how to override certificate errors.

```js
const CDP = require('chrome-remote-interface');

CDP(async (client) => {
    const {Page, Security} = client;
    // ignore all the certificate errors
    Security.certificateError(({eventId}) => {
        Security.handleCertificateError({
            eventId,
            action: 'continue'
        });
    });
    try {
        await Page.enable();
        await Security.enable();
        // enable the override
        await Security.setOverrideCertificateErrors({override: true});
        // load the URL as usual
        await Page.navigate({url: 'https://93.184.216.34'}); // example.com
        await Page.loadEventFired();
        console.log('Finished!');
    } catch (err) {
        console.error(err);
    } finally {
        await client.close();
    }
}).on('error', (err) => {
    console.error(err);
});
```

- [Security.setOverrideCertificateErrors](https://chromedevtools.github.io/devtools-protocol/tot/Security/#method-setOverrideCertificateErrors)