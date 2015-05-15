## Intro
A metric is a function written in JavaScript (the programming language used on webpages, among other things). Metric is easy to use without extensions however, as we include some helper libraries.

### Finding Records
 - `Records.find(path).since('2 days ago').get()`

### Finding Metrics
 - `Metrics.find('/Path/To/Metric/', 'Metric name')`

### Statistics and manipulation
Gauss ([API](https://github.com/wayoutmind/gauss#api)) is a library enabling you to manipulate records and do statistics on them with ease. It has two helper types you can use:
 - `Collection`
 - `Vector`

The built-in JavaScript [Math](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math) API.