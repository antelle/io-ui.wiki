# Simple example

```javascript
var ui = require('ui');
var app = ui.run({
    url: '/',
    server: { /* server config */ },
    window: { /* window config */ }
});
app.server.backend = function (req, res) { /*serve*/ }
```

# ui module

```javascript
var ui = require('ui'); // load the module
ui.version; // 3-part module version string, e.g. 0.0.1
ui.engine.name; // engine name; one of the following: 'msie', 'webkitgtk', 'webkit'
ui.engine.version; // engine version, 3 or 4 parts separated by dot, e.g. 6.0.2
ui.alert('message', ui.ALERT_INFO); // show simple alert message box
ui.getPerfStat(); // returns performance stats array; by default, this is printed to stdout on startup
```