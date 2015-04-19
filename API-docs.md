Simple example:
```javascript
var ui = require('ui');
var app = ui.run({
    url: '/',
    server: { /* server config */ },
    window: { /* window config */ }
});
app.server.backend = function (req, res) { /*serve*/ }
```

API docs are being developed...