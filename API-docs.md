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

# ui

```javascript
var ui = require('ui'); // load the module
ui.version; // 3-part module version string, e.g. 0.0.1
ui.engine.name; // engine name; one of the following: 'msie', 'webkitgtk', 'webkit'
ui.engine.version; // engine version, 3 or 4 parts separated by dot, e.g. 6.0.2
ui.alert('message', ui.ALERT_INFO); // show simple alert message box
ui.getPerfStat(); // returns performance stats array; by default, this is printed to stdout on startup
```

# ui.Window

```javascript
var win = new ui.Window({
  // window title shown while page is loading
  title: 'Hello World',
  // in all sizes allowed values are: 600, '20%', 'center', 'auto'
  width: 600,
  height: 400, 
  left: '10%',
  top: '10%',
  // whether frame (title bar, close and move buttons) should be visible
  frame: true,
  // resizable by dragging frame corner
  resizable: true,
  // system-topmost
  topmost: false,
  // window opacity, 0..1
  opacity: 1,
  // STATE_NORMAL, STATE_FULLSCREEN, STATE_HIDDEN, WINDOW_STATE_MAXIMIZED, WINDOW_STATE_MINIMIZED
  state: ui.Window.STATE_NORMAL,
  // menu config (if menu is required)
  menu: [
    // some menus are predefined and will already have items in it:
    // File->Exit, Edit->Undo-Redo-Cut-Copy-Paste-Select, Help->About
    // don't add these items manually
    // here's how to include Edit menu:
    { title: '&Edit' },
    // any your custom menu
    { title: 'My &menu' }, // note '&' accelerator symbol
    {
      title: 'Another top menu',
      items: [
        { title: '&Item' }, // just a submenu item
        { title: 'Item2', id: 'my-menu-id' }, // menu with id, you will get it back in 'menu' event
        { type: ui.Window.MENU_TYPE_SEPARATOR }, // menu separator
        { title: 'Action', callback: function () { } } // menu with callback
      ]
    },
    // standard Help menu with search box on Mac OS X and About in Windows and Linux
    // under Mac OS X, About item will be in app menu instead on help
    { title: '&Help' },
  ]
});

// events
win.on('ready', function() { }); // window is ready to show
win.on('closing', function(e) { e.cancel = true; }); // window is closing; you can prevent it
win.on('closed', function() {  }); // window has closed
win.on('state', function(newState) {  }); // window state has changed
win.on('resize', function(width, height) {  }); // window has been resized
win.on('move', function(left, top) {  }); // window has been moved
win.on('documentComplete', function() {  }); // HTML document is complete
win.on('menu', function(id, title) {  }); // menu has been triggered
```