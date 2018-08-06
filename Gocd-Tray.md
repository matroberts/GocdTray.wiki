Windows System Tray application to show go.cd pipeline status

### Design Goals 

* Correct reporting of go.cd status - including multistage pipelines
* No need to add and remove pipelines - new pipelines added automatically, old pipelines removed automatically
* Better highlighting of broken builds
* Better notification to build breaker

### Feature List

* Alpha
  * [Done] Basic operation showing list of pipelines and their status
  * [Done] Tray showing overall status

* Beta
  * [InProgress] Dark theme
    * [ToDo] Dark theme on sort dropdown
    * [ToDo] Pipeline window dark theme on window title bar, with just a minimise button
    * [ToDo] Pipeline window should not appear task bar
    * [ToDo] Dark theme on about box
  * [Done] fontawesome glyphs
  * [Done] Sorting by Build Status and A-Z.  Default to by Build Status.
  * [ToDo] Opening position above tray (not centered).  Size height to fit pipelines?
  * [ToDo] Make tray icon be a font awesome glyph
  * [ToDo] Installer - needs to startup automatically on reboot
    * click once deploy? https://github.com/BlythMeister/Gallifrey/wiki/Click-Once-Deployment-In-GitHub
    * https://refactorsaurusrex.com/post/2015/how-to-host-a-clickonce-installer-on-github/
    * https://stackoverflow.com/questions/401816/how-can-i-make-a-click-once-deployed-app-run-at-startup
  * [ToDo] Build and test in appveyor
  * [ToDo] Auto detect new versions
  * [ToDo] Configure go.cd connection.  Secure storage of credentials
  * [ToDo] Crash report
  * [ToDO] Double click to open website in correct place

* Later
  * Show paused builds
  * Flash screen when you break build
  * Force build from the tray
  * Hide builds not interested in
  * Object style rows in tray, so can show more detailed information
  * Auto detect new versions available

### Theme
* Black background 40,44,49
* White text 250,250,250
* Green tick 0,128,0
* Red 149,66,29
* Yellow 255, 216, 0
* Grey 174,174,174