```
const chromeLauncher = require('chrome-launcher');
const CDP = require('chrome-remote-interface');


let chromeFlags = [];
// is Headless Mode
let isHeadless = false;
isHeadless && chromeFlags.push('--headless');

let url = 'http://www.baidu.com';


time(async ()=>{
    await main(url);
});

// calc the elapsed time
async function time(fn){
    let d1 = Date.now();
    await fn();
    let d2 = Date.now();
    console.log('elapsed time:',d2-d1);
}

// main function to fetch what we need
async function main(url) {
    let chrome;
    let client;
    const option = {
        port: 9222,
        chromeFlags,
    };

    // launch chrome instance
    try {

        chrome = await chromeLauncher.launch(option);
        client = await CDP(option);
        let {
            Runtime,
            Network,
            Page,
            DOM,
        } = client;



        await Promise.all([Network.enable(), Page.enable(), ]);


        // open page
        await Page.navigate({
            url
        });
        await Page.loadEventFired();




        let src = await getAttribute({
            DOM,
            selector: '#lg img',
            attrName: 'src'
        });
        console.log(src);

    } catch (e) {
        console.log('err:', e);
    } finally {
        chrome.kill();
        client.close();
    }
}



async function getNodeId({
    nodeId,
    selector,
    DOM
}) {
    if(nodeId===undefined){
        let params =await DOM.getDocument();
        console.log(params);
        nodeId = params.root.nodeId;
    }
    let params;
    params = await DOM.querySelector({
        nodeId,
        selector
    });

    return params.nodeId;
}


async function getAttribute({
    selector,
    attrName,
    DOM
}) {
    let nodeId = await getNodeId({
        selector,
        DOM
    });
    let {attributes:list} = await DOM.getAttributes({
        nodeId,
    });
    console.log({list});

    let ret;
    list.some((n, i, ary) => {
        if (n === attrName) {
            ret = ary[i + 1];
            return true;
        }
    });
    return ret;
}
```