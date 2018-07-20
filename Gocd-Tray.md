Windows System Tray application to show go.cd pipeline status

### Design Goals 

* Correct reporting of go.cd status (cctray has bug that multistage pipelines do not report status correctly)
* No need to add and remove pipelines - new pipelines added automatically, old pipelines removed automatically
* Better highlighting of broken builds
* Better notification to build breaker

### Feature List

* Alpha
  * [Done] Basic operation showing list of pipelines and their status
  * [Done] Tray showing overall status

* Beta
  * [Done] Dark theme
  * [Done] fontawesome glyphs
  * [Done] Sorting by Build Status and A-Z.  Default to by Build Status.
  * [ToDo] Opening position above tray (not centered).  Size height to fit pipelines?
  * [ToDo] Make tray icon be a font awesome glyph
  * [ToDo] Installer - needs to startup automatically on reboot
  * [ToDo] Build and test in appveyor
  * [ToDo] Auto detect new versions
  * [ToDo] Configure go.cd connection.  Secure storage of credentials
  * [ToDo] Crash report
  * [ToDO] Double click to open website in correct place

* Later
  * Flash screen when you break build
  * Force build from the tray
  * Hide builds not interested in
  * Object style rows in tray, so can show more detailed information
  * Auto detect new versions available