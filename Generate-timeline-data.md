Generate timeline data from the loading of an URL, the resulting JSON file can be opened from the [Performace] tab of DevTools or using [DevTools Timeline Viewer].

[Performace]: https://developers.google.com/web/tools/chrome-devtools/evaluate-performance/timeline-tool#save_and_load_recordings
[DevTools Timeline Viewer]: https://chromedevtools.github.io/timeline-viewer/

```js
const CDP = require('chrome-remote-interface');
const fs = require('fs');

CDP(async (client) => {
    try {
        const {Page, Tracing} = client;
        // enable Page domain events
        await Page.enable();
        // trace a page load
        const events = [];
        Tracing.dataCollected(({value}) => {
            events.push(...value);
        });
        await Tracing.start();
        await Page.navigate({url: 'https://github.com'});
        await Page.loadEventFired();
        await Tracing.end();
        await Tracing.tracingComplete();
        // save the tracing data
        fs.writeFileSync('/tmp/timeline.json', JSON.stringify(events));
    } catch (err) {
        console.error(err);
    } finally {
        await client.close();
    }
}).on('error', (err) => {
    console.error(err);
});
```

- [Tracing](https://chromedevtools.github.io/devtools-protocol/tot/Tracing/)
- [automated-chrome-profiling](https://github.com/paulirish/automated-chrome-profiling)