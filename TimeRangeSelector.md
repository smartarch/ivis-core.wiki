The `TimeRangeSelector` component draws an UI to select the time interval to filter the data. Place the `TimeRangeSelector` iside a `TimeContext` component together with the chart.

The `TimeRangeSelector` component doesn't have any properties.

## How to...
### ...set the initial time interval

Set the `initialIntervalSpec` property of the `TimeContext`. This property is of type `IntervalSpec` with constructor `new IntervalSpec(from, to, aggregationInterval, refreshInterval)`.
- `from` and `to` can be set to *string*s with exact date and time (`"1953-10-30"`, `"2010-12-31 23:59:59"`, ...) or with relative date and time (`"now"`, `"now-7d"`, "`now-1y`", ...)
- `aggregationInterval` – `null` means auto, `moment.duration(0, 's')` means no aggregation
- `refreshInterval` – `null` disables automatic refresh of the data