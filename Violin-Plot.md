# `ViolinPlot` component

Similar to histogram chart, displays counts of values belonging to each bucket along the signal values. This chart can display mutliple signals simultaneously. Additionally, lines indicating median and quartiles can be displayed.

![Violin plot](./img/violin.png "Violin plot")

## Properties

- **`config`**: *Config* – chart configuration object describing the signals
  - *Config*:
    - `signalSets`: *SignalSet[]* – an array of signal set specifications
  - *SignalSet*:
    - `cid`: *string* – the identifier of the signal set
    - `sigCid`: *string* – the identifier of the signal, only numerical signals are valid
    - `tsSigCid`: *string* – the identifier of the timestamp signal, defaults to `"ts"`
    - `label`: *string* – signal label
    - `color`: *d3-color.color* – color of the drawn violin
    - `metric_type`: *string* – If specified, the bucket's value (width of the violin) is not the count of the records belonging to the bucket, but it is computed from the values of the `metric_sigCid` signal of the records belonging to the bucket. Possible values are `"sum"`, `"min"`, `"max"`, `"avg"`.
    - `metric_sigCid`: *string* – identifier of the signal for the `metric_type` property
    - `filter`: *object* – the filter will be added to each data query (see [Data access](Data-Access-from-Templates-(Queries)#filter))
- **`height`**: *number* – the height of the chart in pixels
- [**`margin`**: *Margin*](Common-properties#size-and-margins)
- **`minStep`**: *number* – the minimal size of the (histogram) bins, in the units of the data
- **`minBarHeight`**: *number* – the minimal distance between the values drawn for two bins, in pixels
- **`maxBucketCount`**: *integer* – the maximum number of (histogram) bins
- **`commonWidthScale`**: *boolean* – if set to `true`, all violins will be rendered using the same width scale (if the maximum bucket value in one violin is a half of the maximum bucket value of another violin, the first violin's width will be 2 time smaller); if set to `false` (default), each violin will have its own width scale (each violin's maximum width is the same)
- **`padding`**: *number* – empty space around each violin, allowed values are from range [0, 1]
- **`yMinValue`**: *number* – the lower limit of the y-axis
- **`yMaxValue`**: *number* – the upper limit of the y-axis
- **`curve`**: *function* – d3Shape curve to render the violin ([`d3-shape.curveCatmullRom`](https://github.com/d3/d3-shape#curveCatmullRom) is default, use `curveVerticalStep` from `'ivis'` to get a histogram look)
- **`xAxisLabel`**: *string*
- **`yAxisLabel`**: *number*
- **`yAxisTicksCount`**: *number* – the number of ticks (marks) along the y-axis
- **`yAxisTicksFormat`**: *function* – format function for the ticks (see [`d3-axis.tickFormat`](https://github.com/d3/d3-axis#axis_tickFormat))
- **`withCursor`**: *boolean* – adds extra visual clues to see where the cursor is, defaults to `true`
- **`withZoom`**: *boolean* – enables zoom along the y-axis, defaults to `true`
- **`zoomLevelMin`**: *number* – minimal allowed scaling factor, defaults to `1`
- **`zoomLevelMax`**: *number* – maximal allowed scaling factor, defaults to `4`
- **`withTransition`**: *boolean* – enables animations (smooth transitions) of zoom, movement, data update, etc., defaults to `true`
- **`withTooltip`**: *boolean* – enables a tooltip displaying signal values, defaults to `true`
- **`tooltipFormat`**: *function* – function to format the bucket value in the tooltip, defaults to ``bucket => `Count: ${bucket.count}`;``
- **`additionalLines`**: *Line[]* – add horizontal lines to the violin plot marking certain values. Note: these lines do not respect metric_sigCid and metric_type, they are always based on the percentiles (counts of values in the buckets)
  - *Line*:
    - `value`: *string* – type of line to display. Allowed values are `"min"`, `"max"`, `"avg"`, `"median"`, `"percentile"`
    - `percents`: *number* – only valid if `value` is `"percentile"`, allowed numbers are from 0 to 100. Sets the percentile to draw the line.
    - `props`: *object* – props of the SVG `<line>` element, if not specified, the `additionalLinesProps` property is used
- **`additionalLinesProps`**: *object* – props of the SVG `<line>` element
- [**`className`**: *string* – CSS class](Common-properties#css)
- [**`style`**: *object* – CSS style](Common-properties#css)
- **`filter`**: *object* – the filter will be added to each data query (see [Data access](Data-Access-from-Templates-(Queries)#filter))
- **`processBucket`**: *fucntion* – (see source code for reference) 
- **`processDataForAdditionalLines`**: *fucntion* – (see source code for reference) 
- **`prepareData`**: *fucntion* – (see source code for reference) 
- **`prepareDataForSignalSet`**: *fucntion* – (see source code for reference) 
- **`getData`**: *fucntion* – if specified, the returned value from this function is used instead of data query

## How to...

### ...set the bucket size

The three properties which determine the bucket (bin) size are `minStep`, `minBarHeight` and `maxBucketCount`. They all limit the maximum number of bins, e.g.  when `minBarHeight` is set, the chart will fetch the highest number of buckets that will fit the chart's height. All conditions set by these properties will hold simultaneously for the final number of buckets.
