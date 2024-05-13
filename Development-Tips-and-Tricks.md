# Development Tips and Tricks

## Disable JS minifying in templates

In `server/services/builder.js`, in function `getWebpackConfig`, you can set the `mode` to `'development'` (instead of the default `'production'`). This will disable the minifying of JavaScript when compiling templates, which is quite useful for debugging.

## Logging Data Access Queries

### Client

In the `query` function of `DataAcess` class (`client/src/ivis/DataAccess.js`), the queries are formed and sent to the server. A good place for logging is right after the query is created (inside the loop). For example, the log can be added [here](https://github.com/smartarch/ivis-core/blob/66d61576a94a736d2b2cf398596d7279ddea9d09/client/src/ivis/DataAccess.js#L95) (link to a specific line at the time of writing this) by

```js
console.log("query", qry);
```

These queries conform to the format described in [Data Access from Templates (Queries)](Data-Access-from-Templates-(Queries)).

### Server - Elasticsearch

The Elasticsearch queries are executed in the `executeElsQry` function in `server/lib/indexers/elasticsearch-query.js`. The queries can be logged (in a human-readable format) by adding the following line to the beginning of the function:

```js
log.verbose("ES query", util.inspect(body, false, null, true));
```

and the following import:

```js
const util = require('util');
```

For query format reference, see [Elasticsearch Guide](https://www.elastic.co/guide/en/elasticsearch/reference/master/index.html).




