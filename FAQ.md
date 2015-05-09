##### What is total redistributable app size?

- Windows: 2.1 MB
- Mac: 3.1 MB
- Linux: 3.9 MB
- +size of your javascript app content zipped

##### Which browser engine will be used?
Latest version installed on user's computer:  

- Windows: [Internet Explorer](http://en.wikipedia.org/wiki/Internet_Explorer_versions#Windows)  
- Mac: [WebKit](http://en.wikipedia.org/wiki/Safari_version_history#Version_compatibility)
- Linux: WebKit-Gtk (I haven't found a compatibility table, if you get one, please let me know)

##### IE under Windows? not webkit/blink/gecko/...?
Webkit is >30MB compressed there's no way to make it smaller; if it's ok for you, node-webkit or other projects using webkit will be more suitable. 
Project author's opinion is that in modern operating systems built-in browsers are pretty good and does't require too much browser-specific hacks.  
On old Windows, if installed IE version is old (you specify minimal version in config), webkit (actually, Chrome Embedded Framework) will be downloaded automatically.  

##### What if the browser is too old?
On Windows, [Chrome Embedded Framework (CEF)](https://bitbucket.org/chromiumembedded/cef) will be downloaded. On other operating systems the user will see 'Unsupported' alert.
It's up to you, to configure what is ‘too old’ browser (`support` option).

##### Is it mandatory to maintain CDN for CEF download?
No, you can use default. However it's hosted on [Bintray](https://bintray.com) free open-source account which doesn't guarantee availability you may want to achieve.

##### What is app startup time?
It varies and starts from 200ms. First run could be slower because of browser engine initialization. Detailed time spendings are profiled and described on [performance](https://github.com/antelle/io-ui/wiki/Startup-sequence-and-timings) wiki page.

##### No x64 on Windows?
By our opinion, there's no point to have x64 javascript apps for this project. x86 is chosen because built executable is smaller. However it's possible to build for x64.

##### Where can I find output of console.log and console.error?
Run the app with stdout and stderr attached to somewhere, like:

- `app >stdout.txt 2>stderr.txt` 
- `app 2>&1 | grep .` (unix)
- `app 2>&1 | findstr .` (windows)

##### The app has crashed. What should I do?
1. review console output and app exit code
2. if it's still unclear, please collect the following information: 
  - OS version with service packs
  - installed system browser version
  - app version
  - console output and app exit code
  - actions which lead to failure  
  - working demo which crashes  
3. [check](https://github.com/antelle/io-ui/issues) if such issue already exists; if it does not, post a new one  

If providing this information is impossible, the issue will be rejected; in such cases, please contact project authors to investigate the issue with you. In case this failure is critical (or CRITICAL, or F*****G CRITICAL!11) to you, write me an email about paid priority bug fix.