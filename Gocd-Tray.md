Windows System Tray application to show go.cd pipeline status

### Design Goals 

* Correct reporting of go.cd status - including multistage pipelines
* No need to add and remove pipelines - new pipelines added automatically, old pipelines removed automatically
* Better highlighting of broken builds
* Better notification to build breaker

### Feature List

* Alpha
  * [x] Basic operation showing list of pipelines and their status
  * [x] Tray showing overall status

* Beta
  * [x] Sorting by Build Status and A-Z.  Default to by Build Status.
  * [x] Double click to open website in correct place
  * [x] Opening position above tray.
  * [x] Dark theme
  * [x] fontawesome glyphs
  * [x] Build and test in appveyor
  * [x] Click Once Deploy
  * [x] Auto detect new versions available
  * [x] autostart on reboot
  * [x] Configure go.cd connection.  
  * [x] Password field for password
  * [x] Test connection button and show connection errors.
  * [x] Crash report
  * [ ] More Click Once
    * [x] is the version number really being set properly, or does the main build itself need the ApplicationVersion setting?
    * [x] can i set the dll versions in appveyor too?
    * [x] does auto update work
    * [x] Icon in start menu, and not have folder
    * [ ] pfx file - currently not signed.  would a test cert be better?
    * [ ] bootstrapper package seems to be the wrong version
  * [ ] Secure storage of credentials - is it actually necessary https://weblogs.asp.net/jongalloway/encrypting-passwords-in-a-net-app-config-file


* Later
  * Show paused builds
  * Flash screen when you break build
  * Force build from the tray
  * Hide builds not interested in
  * Object style rows in tray, so can show more detailed information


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
* Notification Area
  * Need code signing to preserve the icon https://blogs.msdn.microsoft.com/asklar/2012/03/06/system-tray-notification-area-icons/
  * Cleanup https://winaero.com/blog/fix-notification-area-system-tray-icons-are-messed-up-in-windows-10/
