# Simple example

```javascript
var ui = require('ui');
var app = ui.run({ // returns an instance of ui.App (see below)
  url: '/',
  cef: { url: 'http://.../cef-release-{platform}-{arch}-{ver}.zip' }, // optional, see below
  server: { // server config, see below
    basePath: "app"
  },
  window: { // window config, see below
  },
  support: { // minimal supported browser engine versions
    msie: "6.0.2", webkit: "533.16", webkitgtk: "2.3"
  }
});
app.server.backend = function (req, res) { /*serve non-static content*/ };
app.window.onMessage = function(data) { /*handle message*/ };
```

# ui

```javascript
// load the module
var ui = require('ui');
// 3-part module version string, e.g. 0.0.1
ui.version;
// engine name; one of the following: 'msie', 'webkitgtk', 'webkit'
ui.engine.name;
// engine version, 3 or 4 parts separated by dot, e.g. 6.0.2
ui.engine.version;
// returns performance stats array; by default, this is printed to stdout on startup
ui.getPerfStat();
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
  // STATE_NORMAL, STATE_FULLSCREEN, STATE_HIDDEN, STATE_MAXIMIZED, STATE_MINIMIZED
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

// methods
win.show(); // show the window
win.close(); // close the window
win.move(left, top, width, height); // move and resize; only numbers are supported
win.navigate('relative-url'); // open a document from build-in server
win.navigate('http://example.com'); // go to absolute url
win.postMessage({ hello: 'world' }, function(result) { }); // post message to window (backend.onMessage) 
// show file selection dialog
win.selectFile({
  open: true, // true: 'open' dialog; false: 'save' dialog
  title: 'Dialog title',
  dirs: true, // select directories instead of files
  ext: ['js', 'md', '*'], // optional: extension filter; '*' denotes that the user is able to select all files
  multiple: true, // allow multiple selection
  complete: function(files) {
    // files is an array with user selection, or null if the dialog was cancelled 
  }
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

// properties
win.onMessage = function(data) {
  // message posted from browser with backend.postMessage
  // handle it and return result, don't throw errors here for now
  return { processed: true };
};

// static methods
// show simple alert message box
ui.Window.alert('hello', ui.Window.ALERT_INFO);
// show simple erro alert message box
ui.Window.alert('err', ui.Window.ALERT_ERROR);
```


# ui.Server

You don't have to create it manually because it's started in `ui.run`, however there's such possibility.
Default server is created by default app with `ui.Server.createDefault`, it's started on pseudo-random port and tries several ports until one is available.

```javascript
var srv = new ui.Server({
  basePath: '.', // document root
  index: 'index.html', // directory index page
  host: '127.0.0.1' // host to listen
});

// properties
srv.backend = function(req, res) {
 // serve request if no matching file has been found
};
```

# ui.App

Default app is created in `ui.run` also but as a server, it can be created manually.

```javascript
var app = new ui.App({
  url: '/', // default url
  // if you want to add your own CDN for faster download of CEF engine for windows.
  // by default, this will be used (speed and stability is not guaranteed though): https://dl.bintray.com/antelle/io-ui/
  // to completely disable, pass { cef: { url: null } }
  cef: { url: 'http://.../cef-release-{platform}-{arch}-{ver}.zip' },
  server: { /* server config, see above */},
  window: { /* window config, see above */ },
  support: { /* browser support, see above */ }
});
// start the app
app.run();
// convert relative url of the internal server to absolute one
app.resolveUrl('/path/to/file.html');

// properties
app.server; // internal server
app.window; // main window
```

# front-end

Browser scripts should use `backend` object for server communication. Sent messages are serialized to JSON and responses are deserialized back; for now, it's not possible to pass an object reference, callback function, promise, DOM element, etc... only plain data is supported.

```javascript
// post message to server
backend.postMessage({ some: 'data' }, function(response) {  });
// subscribe to server messages
backend.onMessage = function(data) { return someResponse; };
```