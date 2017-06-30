Trigger a synthetic keypress event

```js
const CDP = require('chrome-remote-interface');

CDP((client) => {
    // extract domains
    const {Network, Page} = client;
    // setup handlers
    Network.requestWillBeSent((params) => {
        console.log(params.request.url);
    });
    Page.loadEventFired(() => {
        client.close();
    });
    // enable events then start!
    Page.enable()
    .then(() => {
        return Page.navigate({url: 'https://www.w3schools.com/tags/tryit.asp?filename=tryhtml5_input_autofocus'});
    })
    .then(function () {
        return new Promise(function (approve,reject) {
            setTimeout(function () {
                console.log("Key event")


                var text= "a"
                var dec = text.charCodeAt(0);
                var hex = "U+00" + Number(dec).toString(16);

                setInterval(function () {
                    client.Input.dispatchKeyEvent({                                                   
                        "type": "rawKeyDown",
                        "windowsVirtualKeyCode": dec,
                        "keyIdentifier": hex                                                                               
                    }).
                    then(function () {
                        return client.Input.dispatchKeyEvent({                                                   
                            "type": "char",
                            "text": text[0],
                            "unmodifiedText": text[0]
                        })
                    })
                    .then(function () {
                        return client.Input.dispatchKeyEvent({                                                   
                            "type": "keyUp",
                            "windowsVirtualKeyCode": dec,
                            "keyIdentifier": hex
                        })
                    })
                },1000);

            },0);
        })
    })
    .catch((err) => {
        console.error(err);
        //client.close();
    });
}).on('error', (err) => {
    // cannot connect to the remote endpoint
    console.error(err);
});

```

- [Input.dispatchKeyEvent](https://chromedevtools.github.io/devtools-protocol/1-2/Input/)