# Development Tips and Tricks

## Disable JS minifying in templates

In `server/services/builder.js`, in function `getWebpackConfig`, you can set the `mode` to `'development'` (instead of the default `'production'`). This will disable the minifying of JavaScript when compiling templates, which is quite useful for debugging.

