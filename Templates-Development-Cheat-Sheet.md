# Parameters
Use the `withPanelConfig` mixin and `getPanelConfig` method to get the panel parameters.
```js
'use strict';
import React, { Component } from "react";
import { withPanelConfig } from "ivis";
 
@withPanelConfig
export default class Panel extends Component {
  render() {
    const config = this.getPanelConfig();
    return <pre>{ JSON.stringify(config, null, 2) }</pre>;
  }
}
```

# Styles
Import the `styles` object. The SCSS classes are the keys in this object.

SCSS:
```scss
.myClassName { /* ... */ }
```
JSX:
```js
'use strict';
import React, { Component } from "react";
import styles from'./styles.scss';
 
export default class Panel extends Component {
  render() {
    return <div className={ styles.myClassName }>Hello World!</div>;
  }
}
```

# Files
Upload the file using the *Files* tab and get the URL by passing its name to the `fileUrl` function.
```js
'use strict';
import React, { Component } from "react";
import { fileUrl } from "ivis";
 
export default class Panel extends Component {
  render() {
    return <img src={ fileUrl("image001.png") } >;
  }
}
```

# Snippets

## How to set default interval or aggregation?
In your template is a component `TimeContext`. You can pass it `initialIntervalSpec` prop:
```ecmascript 6
<TimeContext initialIntervalSpec={new IntervalSpec('now-5d', 'now',  moment.duration(1, 'h'), moment.duration(1, 'm'))}>
```

Parameters are from, to, Aggregation by, Refreshing every. Therefore, in the example we set interval for the last 5 days, aggregated by an hour, refreshed every minute. 

Don't forget to add imports:
```ecmascript 6
import {IntervalSpec} from "ivis";
import moment from 'moment';
```