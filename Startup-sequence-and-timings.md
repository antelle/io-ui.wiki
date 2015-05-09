Here's app startup diagram:
![startup](https://raw.githubusercontent.com/antelle/io-ui/master/doc/start.png)

Reference timings (automatically printed at startup):  
`0,0,0,0,1,31,32,40,45,53,55,55,89,126,141,155,187,211,236,257,305`

Timings are in milliseconds; the order of this array is defined by [`UI_PERF_EVENT`](https://github.com/antelle/io-ui/blob/master/src/perf-trace/perf-trace.h) enum.  

These timings are provided for reference only, they have been collected on modern double-core computer with average performance. This is what you may expect. If your app timings are significantly slower even on subsequent startups, most probably this denotes a configuration trouble, your app startup own time or improper API usage.  