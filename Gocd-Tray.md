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
    * [Done] Pipeline window dark theme on window title bar, with just a minimise button
    * [Done] Pipeline window should not appear task bar
    * [Done] Dark theme on about box
    * [ToDo] Dark theme on sort dropdown
    * [ToDo] Dark theme on checkbox
    * [ToDo] Style the grid better, and get style into resources
  * [Done] fontawesome glyphs
  * [Done] Sorting by Build Status and A-Z.  Default to by Build Status.
  * [Done] Build and test in appveyor
  * [Done] Click Once Deploy
  * [Done] Configure go.cd connection.  
  * [ToDo] More Click Once
    * [Done] is the version number really being set properly, or does the main build itself need the ApplicationVersion setting?
    * [Done] can i set the dll versions in appveyor too?
    * [Done] does auto update work
    * [Done] Icon in start menu, and not have folder
    * [Done] autostart on reboot
    * [ToDo] pfx file - currently not signed.  would a test cert be better?
    * [ToDo] bootstrapper package seems to be the wrong version
    * [ToDo] does tooltip text make keeping it in the gutter difficult
  * [ToDo] Secure storage of credentials - is it actually necessary https://weblogs.asp.net/jongalloway/encrypting-passwords-in-a-net-app-config-file
  * [ToDo] Password field for password
  * [ToDo] Test connection button
  * [ToDo] Show connection errors somewhere
  * [ToDo] Opening position above tray (not centered).  Size height to fit pipelines?
  * [ToDo] Make tray icon be a font awesome glyph
  * [ToDO] Double click to open website in correct place

* Later
  * Show paused builds
  * Flash screen when you break build
  * Force build from the tray
  * Hide builds not interested in
  * Object style rows in tray, so can show more detailed information
  * Auto detect new versions available
  * Crash report

### Theme
* Black background 40,44,49
* White text 250,250,250
* Green tick 0,128,0
* Red 149,66,29
* Yellow 255, 216, 0
* Grey 174,174,174

### Resources
* System Tray Application using WPF https://www.codeproject.com/Articles/1173686/A-Csharp-System-Tray-Application-using-WPF-Forms
* WPF Command Pattern with MVVM https://www.codeproject.com/Tips/813345/Basic-MVVM-and-ICommand-Usage-Example
* WPF Styling https://docs.microsoft.com/en-us/dotnet/framework/wpf/controls/styling-and-templating
* WPF Window Chrome https://stackoverflow.com/questions/6792275/how-to-create-custom-window-chrome-in-wpf/27845491#27845491
* Click Once Deploy
  * https://dustinoprea.com/2016/05/09/creating-a-clickonce-application-in-visual-studio-2015/
  * https://refactorsaurusrex.com/post/2015/how-to-host-a-clickonce-installer-on-github/
  * https://www.jdibble.co.uk/blog/building-and-deploying-clickonce-applications-with-appveyor/
* Three types of WPF styling
  * https://michaelscodingspot.com/2016/12/24/explicit-implicit-and-default-styles-in-wpf/
* Datagrid styling
  * https://www.codeproject.com/Articles/586132/WPF-DataGrid-Custommization-using-Style-and-Templa
