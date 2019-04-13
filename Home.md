# Synopsis

This wiki is meant to collect the most common use cases and frequently asked questions in order to provide newcomers some boilerplate code to start with, hereafter called *recipes*. For a detailed API reference refer to the [README] instead.

All the available recipes will appear in the sidebar.

[README]: https://github.com/cyrus-and/chrome-remote-interface/blob/master/README.md

# Recipes format

Each recipe must be placed in a separate Markdown file identified by a meaningful title.

Code recipes must adhere to a common format:

<pre>
{description}

```js
const CDP = require('chrome-remote-interface');

{implementation}
```

- {optional external reference}...
</pre>

The code must be able to run as is, that is, it must provide any additional requires and must not rely on external files.