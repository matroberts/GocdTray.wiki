Windows System Tray application to show go.cd pipeline status

### Design Goals 

* Correct reporting of go.cd status - including multistage pipelines
* No need to add and remove pipelines - new pipelines added automatically, old pipelines removed automatically
* Better highlighting of broken builds
* Better notification to build breaker

### Feature List

* Alpha (1.0)
  * [x] Basic operation showing list of pipelines and their status
  * [x] Tray showing overall status

* Beta (1.1)
  * [x] Sorting by Build Status and A-Z.  Default to by Build Status.
  * [x] Double click to open website in correct place
  * [x] Opening position above tray.
  * [x] Dark theme
  * [x] fontawesome glyphs
  * [x] Appveryor Build
  * [x] Click Once Deploy
  * [x] Set version number properly
  * [x] Auto detect new versions available
  * [x] autostart on reboot
  * [x] Configure go.cd connection.  
  * [x] Password field for password
  * [x] Test connection button and show connection errors.
  * [x] Crash report

* Gamma (1.2)
  * [x] Flash screen when build breaks
  * [x] Show paused builds
  * [ ] Object style rows in tray, so can show more detailed information
  * [ ] Annoy build breaker
  * [ ] bootstrapper package seems to be the wrong version
  * [ ] pfx file - currently not signed.  would a test cert be better?
  * [ ] Secure storage of credentials - is it actually necessary https://weblogs.asp.net/jongalloway/encrypting-passwords-in-a-net-app-config-file
  * [ ] Force build from the tray

* Later
  * Multi go.cd sources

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
* Font awesome to icon converter
  * https://gauger.io/fonticon/
* Eigengrau
  * https://en.m.wikipedia.org/wiki/Eigengrau
* Hammer sound
  * https://freesound.org/people/blukotek/sounds/337816/
