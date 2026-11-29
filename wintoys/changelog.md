# Wintoys changelog

> ### **3.0.258.0** • Nov 30, 2026 (in certification)

#### Bug fixes and stabilization

- fix for an issue where the application won't navigate to the main page after being opened with the window in the maximized state, leaving the window with a blank page
- fix for an issue where virtual volumes like those mounted by Google Drive would be displayed on the home page when hovering over the storage specifications
- handled an exception where an application uninstaller executable might not launch because the executable would be flagged as malware

> ### **3.0.250.0** • Nov 28, 2026

#### New features, changes and improvements

- added **_Initial section state_** application setting under the Settings page to choose whether sections are expanded or collapsed by default when first landing on a page
- added **_Legacy sign-in options_** option under _Tweaks > Superuser_ (available on both Windows 10 & 11) - it restores the sign-in checkbox in User Accounts (netplwiz) so you can configure automatic sign-in without having to enter the password every time
- added support for the **Chinese** language (thanks to Hongzhen Dong)
- application startup animations are now smoother:
    - the blank window splash screen duration is now reduced at a minimum (unnoticeable)
    - options now appear as soon as the main window opens; the app no longer determines which options to show (based on hardware, Windows version and so on) while the page animates in - this was causing interruptions for insert animations
    - every page now supports a drill in navigation transition when set as landing page
- added descriptive logging in EventViewer for when the network statistics can't be loaded because some services might not be running in Windows
- removed Diagnostic Policy Service from the list of optional services as it is used by Windows to track [the network usage](https://www.elevenforum.com/t/view-network-data-usage-by-apps-stats-in-windows-11.16372/), data neccessary for the network statistics displayed in Windows and in the application
- added warning about services from a multiselection that will be skipped due to lack of permissions, instead of showing the same unhandled failure for each of them
- the system drive is no longer loaded based on the letter but based on the system directory
- changed severity of infobars for the storage cleaner and for file explorer history dialog from _Informational_ to _Warning_

#### Bug fixes and stabilization

- fix for an issue where the VBS option state would not be correctly displayed if only Memory Integrity would be enabled
- fix for an issue where changing the VBS option would display the message _"This setting is managed by your administrator"_ in Windows Security even when no policies are used to configure the setting
- fix for an issue where restarting the system when having pending settings won't work because other users might be logged in
- potential fix for an issue where some executables the application relies on like `powercfg` or `bcdedit` would not launch on some systems for unknown reasons
- fix for an issue where the check for updates button indicator would not be correctly displayed when there are new system updates
- handled an exception where security solutions like Smart App Control could block the uninstaller from being executed
- handled multiple exception scenarios when uninstalling an app
- handled multiple exception scenarios when changing services, including a refactoring to reuse the logic
- handled an exception where trying to register the ScheduledDefrag scheduled task using the XML file from the assets folder would fail because the file could not be found for unknown reasons
- handled multiple unhandled Group Policy files corruption exceptions
- handled multiple exceptions when trying to read the internet connection status on debloated systems
- handled multiple exceptions where the store components might be missing or corrupt
- handled an exception where the system updates settings might be misconfigured on debloated systems
- handled some exception when loading modern applications
- handled an exception when setting the _Shortcut arrow_ option
- handled an exception when setting the _Classic context menu_ option
- handled an exception when setting _Notifications on the lockscreen_ option
- handled some exceptions when setting the DMA option
- handled an exception when checking for Windows Hello status if dependencies are missing or corrupt

<br>


> ### **3.0.22.0** • Nov 18, 2026

#### Bug fixes

- fix for an issue where a policy sync would not work the first ~10 minutes after boot on some systems; the settings are now directly saved in the GPO database and the registry, leaving the sync asyncronous for when the system is prepared to execute it
- added compatibility for the _Classic context menu_ option with [the new Windows context menu](https://blogs.windows.com/windows-insider/2026/08/17/improving-file-explorer-context-menu-faster-simpler-and-more-customizable/)

<br>

> ### **3.0.15.0** • Nov 16, 2026

#### Bug fixes and stabilization

- potential fix for an issue where a policy sync would not work the first ~10 minutes after boot on some systems
- fix for an issue where dates on the home page (video card driver date, Windows installation date, etc.) could not be correctly displayed for the Hijri calendar
- potential fix for an issue where the _Shortcut arrow_ option would not apply because of an encryption failure
- handled an exception where trying to disable some services would not show the app's localized warning when access is denied
- handled an exception where uninstalling an application might fail because the uninstaller is corrupt
- handled an exception when navigating two fast between pages

<br>

> ### **3.0.10.0** (major update++) • Nov 8, 2026

#### New features, changes and improvements

Since this is a special update, I wrote [a blog post](blogs/wintoys-3.0.md) about it's story, with more insights, screenshots and GIFs to illustrate the most important changes. I highly recommend you read that first, I promise it's worth it! 🎉

- finally, added the most-requested feature, **profiles**:
    - the feature is part of Wintoys+, an in-app extension you can acquire for lifetime, to support my work and effort; the add-on allows you the convenience of applying profiles of settings with a single click, automatically; you won't see dark UI patterns or annoying popups, nor the application will become worse or get ads to force you buy "a better version" like most products do after the honey moon phase - there is no better version, just the same application you already know, **+** an extension
    - you can use profiles to save your current configuration for a new Windows installation, or for sharing it with your friends or community
    - profiles are exported as JSON files and work seamless between different versions and builds of the OS
    - the import has a compatibility scanner that will tell you if a profile is corrupt, identical with your current configuration or compatible
    - the import / export options are available on the _Settings_ page
    - for more details, click the 🍕 button from the application's navigation bar
- added _**Configuration mode**_ option under the _Settings_ page; this setting will let you configure the mode a system setting is applied, either as a preference (regular registry settings) or as a policy, if both are supported, while also giving the option to choose if existing policies should be reset or reused depending on the configuration mode of choice:
    - with the addition of this mode, I'm proud to announce that Wintoys is now the first popular Windows utility to properly sync policies with the Group Policy Editor; this new capability offers consistency between what Group Policy Editor displays and what system settings are actually applied, meaning settings configured by the application will no longer be overriden by the Group Policy engine once every 90 minutes or with every forced sync an organization might trigger
    - all settings that can be configured both as a preference or as a policy were revised to support this new behavior
    - the already configured settings won't be synced: **a reapply is required**
- added _**AI components**_ option on the _Optimizations_ page (this service can use a considerable amount of RAM to facilitate AI features in the system or other apps by loading machine learning models into memory - 2 GBs to 8GBs+ according to multiple reports); available on Copilot Plus PCs (with CPUs that have an NPU component)
- added _**Window preloading**_ _(File Explorer preloading)_ option under the _Optimizations_ page (available on systems with Windows 11 starting from build 26100.8328 or 26200.8328)
- added _**Artificial intelligence**_ section to manage settings related to AI features available in Windows (if you don't see these settings, it means you don't have those specific AI features on your system):
    - added _**Recall**_ option (an additional download button will appear as well if the Recall component is not part of the system)
    - added _**Click to Do**_ option
    - added _**Writing tools in Notepad**_ option
    - added _**Agentic search experience**_ option
- added _**Device search history**_ option under _Tweaks > Privacy_ (available on both Windows 10 and 11)
- added _**Notifications on the lock screen**_ option under _Tweaks > Privacy_ (available on both Windows 10 and 11)
- added _**Online tips in the settings app**_ option under _Tweaks > Ads_ (available on both Windows 10 and 11)
- added _**Communication with unpaired devices**_ option under _Tweaks > Privacy_ (available on both Windows 10 and 11)
- added _**Learn more about this picture**_ option under _Tweaks > Desktop_ (available on both Windows 10 and 11)
- added _**WPBT (Windows platform binary table)**_ option on the _Health_ page (available only for devices that have the WPBT table, configured by the OEM)
- added page navigation cache; the application remembers things like what sections were expanded or where the scrollbar was when you last visited that page at runtime
- after applying a setting that results in a failure, the setting will now be automatically reverted to the previous value so the UI displays the correct state (applies to all options available)
- the restore settings dialog has been revamped to display the list of settings that were modified since the app was first launched, including a gray status dot that will display on hover the restoration point date when the setting initial value was saved; since no previous application version has the restoration point date, a reset of the application is required for the new dates to be populated
- the pending settings dialog has been revamped to display the list of settings that might require a restart, including a notification badge that shows the number of pending settings in the navigation bar
- the applications and services pages now support CTRL + F shortcut to focus on the search box
- system and hidden files are now included when calculating the size of applications
- replaced the option to disable system updates with the option to pause them for **20** years because Windows was reverting the change after some time; the option to pause has the same effect, but Windows should no longer revert it randomly
- _**Home**_ page changes:
    - replaced the **_Space cleaned_** card with a **_Drive (C:)_** card showing disk activity and size
    - renamed the _System_ card to _Platform_ so it better represents the information from the tooltip
    - changed the _System_ card icon to a PC case instead of a PC case with monitor
    - added TPM version information on the _Platform_ card
    - added Secure Boot information on the _Platform_ card
    - added Family (device family) information on the _Platform_ card
    - added memory usage size for the _Memory_ card alonsgide the percentage
    - hovering over the Windows version will now display 26H1 or 26H2 depending on the build number
- the _Performance_ page has been renamed to _Optimizations_ to better reflect what the page represents
- the _Applications_ page has been renamed to _Uninstaller_ to better reflect what the page represents, alongside with an icon change
- added support for the **Ukrainean** language and updated all translations (thanks to RikuZume)
- improvements to the storage cleaner tool:
  - added complete information about the C: drive at the top (used space, total space, progress bar) 
  - tweaked the UI for the selection information to be consistent with the rest of the application
  - the button to scan for files is now using a subtle style
  - scanned files now include both system files and hidden files
  - the button to delete files is disabled until a selection is made
- with the revision of all settings available in the application a few inconsistencies caused by new Windows updates or recent changes in the official Microsoft documentation have been addressed:
    - fix for the _System updates_ option, a deprecated key was removed and a new one to allow proper GPEDIT sync was added
    - fix for the _Search indexing_ option state not being properly displayed if the underlying policy was configured as disabled
    - fix for the _Settings app: home page_ option state not being properly displayed if the underlying policy was configured to hide multiple pages
    - fix for the _Settings app: home page_ option, now plays friendly if other pages are set to be hidden, instead of overriding the entire key
    - fix for the _Tailored experiences_ option (now Personalized offers in 25H2) not applying because of a new update that changed the underlying registry key
    - fix for the _Application telemetry_ option state not being properly displayed if the underlying policy was not configured
    - fix for the _Location_ option using the per-app access location policy instead of the global one
    - for the _Telemetry_ option, a deprecated key was removed
    - the _Recent items tracking_ option now requires an `explorer.exe` restart
    - the _Widgets_ option now requires a system reboot due to the inconsistencies when applying the setting
    - the _Fun facts_ option no longer turns on/off Windows Spotlight when set
- revised the list of optional services:
    - third party services are no longer considered optional (they can be filtered as a separate category)
    - 10 new services were added as optional with their corresponding explanations regarding of when they are safe to be disabled
    - 2 optional services are no longer marked as optional (Windows Connect Now - Config Registrar and Sensor Service) due to the bugs they can cause or impredictable impact / side effects
- added a few warnings for various scenarios:
    - for when UCPD blocks changing the _Widgets_ option
    - for when trying to toggle options that rely on scheduled tasks but Task Scheduler is not running (options like UCPD, telemetry, storage optimization)
    - for when there is an error while saving application data
    - for when StorePurchase app is missing from the system
    - to inform that VBS can't be completely disabled without turning off Windows Hello
    - for the Windows bug preventing purchases on Windows 10; users need to know the add-on has to be bought on Windows 11 before use
- the navigation pane now has the same consistent size as in other WinUI 3 apps
- rephrased the feedback dialog instructions and added a link to the [FAQ section](https://bogdan-patraucean.github.io/about/wintoys/faq.html)
- the restore action will display a success toast instead of a warning toast if all settings were successfully restored
- hidden the option to enable the classic context menu from Windows build `26340.9577` forward as Microsoft made some changes to the new context menu that caused the option to no longer work
- removed a limit that prevented GPU usage from being calculated on VMs due to a Windows bug
- changed the icons for Camera on/off indicator option and Camera on the lock screen option to a web cam
- changed the UI separator/devider color

#### Bug fixes and stabilization

- fix for an issue where the _Restore_ button would be enabled because it would check options that are not available on that system
- potential fix for an issue that would prevent launching other utilities like `bcdedit` or `powercfg`
- fix for an issue where services that can't be changed due to lack of permissions would not have the context menu options disabled to indicate that (ie: Task Scheduler)
- fix for an issue where [per-user services](https://learn.microsoft.com/en-us/windows/application-management/per-user-services-in-windows) would not have the context menu options disabled accordingly (ie: Agent Activation Runtime)
- handled errors when changing options that rely on services (like Search indexing or Telemetry); suggestive toasts will now be displayed in case something fails and the options will be reverted to their previous state
- fix for an issue where the secondary startup entry registry key would be copied in the clipboard instead of the primary one
- fix for an issue where trying to browse apps, startup entries or services would cause errors in certain scenarios:
    - wrong path syntax (Linux paths syntax)
    - unauthorized access for kernel level files (anti-cheat services, antiviruses, etc.)
- fix for an issue where certain app installs would fail to reload the application list (ie: installing FilePilot)
- fix for an issue where _God mode_ could not be disabled after being synced by OneDrive
- fix for trimming text changing carret position in some input fields
- fix for an issue where calculating the size of an application while the system is making changes to its files would fail; the inaccessible files will now be ignored; a real case scenario would be when the apps are loaded while the system is updating them in the background
- fix for an issue where due to a race condition, the same toast could be displayed twice
- fix for an issue where application size could not be calculated because of registry string residual values left by installers
- handled exception when trying to load the shortcut target for a corrupt startup entry from the Startup folder
- handled exception while trying to load the package signature for modern apps due to system data corruption
- handled exception while trying to load apps when the disk is almost full
- handled exception while trying to load apps when the app repository is corrupt or inaccessible
- handled exception while checking the internet status on devices with the Network Location Awarness service disabled on Windows 10 or devices with the Network List Service service disabled on Windows 11
- handled exception when trying to get app licensing information while the app runs in Safe Mode
- handle exception while trying to reset modern apps before they were first open at least once
- handled exception while trying to open apps (unknown cause)
- handled exception when an app would fail to reset because there is nothing to reset
- handled multiple IO exceptions while calculation application size
- handled exception when .mui system localization files are missing
- handled exception where `COMCTL32.dll` is not found on the device
- handled timeout exception while loading applications or startup entries
- handled exception while loading initial DMA status when the json file is corrupt
- handled an exception when reading the video card usage values

#### Technical

- rewritten all user controls to templated controls for improved performance (home page cards, the settings card, etc)
- upgraded to Windows App SDK 2.6.5
- replaced UWP ApplicationDataContainer and ResourceLoader with WASDK ones
- added icons for each environment (prod with gray ones, dev with purple ones)
- added OS arhitecture as details for ApplicationInsights to further troubleshoot errors
- improved logging based on severity and providers
- added logging when importing an option fails
- added logging on add-on purchase failure

<br>


> ### **2.6.71.0** • Aug 22, 2026

#### New features, changes and improvements

- availability to download the MSIX application package via `winget download` command; (requires an organization account)

#### Bug fixes and stabilization

- fix for a crash due to Windows Event Log service access being restricted - a descriptive error message will now appear instead
- fix for an issue where loading apps, services or startup entries would remain in an infinite loading loop if any error occurred during the load operation

<br>
  
> ### **2.6.69.0** (Quality of life improvements update) • July 25, 2026

#### New features, changes and improvements

- added the option to enable or disable the recommended section under _Tweaks > Start menu_ for all Windows 11 editions
- added the option to to enable or disable recent items tracking (opened documents, projects, etc) so that they can appear in File Explorer or Jump Lists under _Tweaks > Start menu_ for both Windows 10 and 11; Windows 11 25H2 combines this option with another one called _Show recommended files in Start, recent files in File Explorer, and items in Jump Lists_ to create friction for users who'd like to keep the recommended section clean while preserving the history of recent items, you either keep both on or both off at the same time; with the addition of this option you can now remove the section completely while keeping your recents
- added _Device metadata_ option under _Health_, to prevent devices from installing apps without consent like the[ recent LG Monitor Installer App case](https://www.youtube.com/watch?v=Q9uefFYe6bM) documented by GamerNexus
- added an option to include installed applications cache and a warning about its side effects when clearing the Microsoft Store cache accessible from _Health > Cleanup_; previously the installed apps were included by default with no warning
- the welcome experience now supports keyboard navigation
- ##### rewritten the _Services_ page to improve performance:
    - the rewrite reduces the memory usage of the services page with ~**30%**, while also preparing for a long-term effort of making the app **AOT compatible** (replaced the WMI notification mechanism that was used to listen for service changes with a native API and will continue to replace bits and pieces where WMI is used, hopefully removing it completly since the library will not be AOT compatible any time soon, maybe never)
    - a few notable changes that were done alongside the rewrite:
        - the monitor mechanism used for when services change now supports the scenario when a new service is added or removed while responding to changes almost instantly - this means you see changes that the OS or other apps are doing to the services in real time, automatically (a feature that the services.msc or Task Manager is missing)
        - rewritten the service card control from scratch to make the page feel snappier and use less memory (~30% less memory)
        - removed the 3-dot menu from the right section of the service card since the context menu can be right clicked anywhere
        - replaced the info icon with a question mark icon for a service description to nudge the user into reading it before making any changes
        - the options to change the start mode of a service (auto, manual, disabled) are now part of the main context menu, no longer part of a submenu, so it's simpler to click them and save a bit of time (icons were also added for these three menu items)
        - renamed the `Useless` filter option to `Optional` to reduce the risk of disabling services that might be needed
        - fix for an issue where certain context menu items (start, stop, etc.) would not update their enabled/disabled state correctly after a service change
        - fix for an issue where the service restart context menu option won't restart the services in some cases

- ##### rewritten the _Apps_ page to improve performance:
    - the rewrite reduces the memory usage of the applications page with ~**20%**
    - a few notable changes that were done alongside the rewrite:
        - rewritten the app card control from scratch to make the page feel snappier and use less memory (~20% less memory)
        - instead of checking system apps by instalation path, the signature will now be used to filter them
        - packages that have multiple entries (like bundles) can no longer be opened or closed; previously, the first entry was always used
        - removed the 3-dot menu from the right section of the app card since the context menu can be right clicked anywhere
        - apps that don't have a display name will now be included in the list with `Missing name` as the display value
        - fix for an issue where certain app uninstalls won't trigger a change in the list of apps after being uninstalled
       
- ##### rewritten the _Startup entries_ page to improve performance:
    - the rewrite reduces the memory usage of the startup entries page with ~**10%**
    - a few notable changes that were done alongside the rewrite:
        - rewritten the startup entry card control from scratch to make the page feel snappier and use less memory (~10% less memory)
        - fix for an issue where certain packages with multiple entries registered to run at startup would be displayed only as the first entry with the name of the main package ([Microsoft 365 companions apps](https://learn.microsoft.com/en-us/microsoft-365-apps/companions/overview) is a good example of this case) - you will now see Calendar, Files and People entries instead of one entry called Microsoft 365 companions apps
        - fix for an issue where certain startup apps would get a corrupted state if misconfigured after installation
        - improved the state detection mechanism for entries: even if an app has a startup entry configured as enabled, it will not be displayed as enabled if the app was never launched, aligning with the Task Manager behaviour
        - the on hover buttons for copy and delete a registry key are now available as options on the context menu  so it consistently alings with the other lists in the application (installed apps, services, etc.)
        - the option to copy the registry key of an entry is now also available for modern apps, not just the classic ones
        - when sorting entries by their status they will also be sorted by name so they remain ordered (ascending or descending)
- added the acrylic backdrop for Windows 10 and 11 (on Windows 10, acrylic will be applied by default and the only option available)
- _Activity history_ option is no longer displayed on Windows versions that don't support the feature
- added a warning for when `IntegratedServicesRegionPolicySet.json` file is corrupt on some devices due to manual changes or debloater changes
- included _Microsoft Compatibility Appraiser Exp_ scheduled task when disabling telemetry

#### Bug fixes and stabilization

- fix for an issue where newly added system settings via updates won't be restored to their initial values accordingly
- fix for an issue where modifiying a setting in Windows that would require a restart, then restarting without opening the application, would display the _Action required_ button when opening the app after the restart, even though the setting was already in effect because of the restart
- fix for an issue where scrolling when the setting "Scroll inactive windows when hovering over them" is off won't work
- fix for an issue where the titlebar caption buttons background and hover colors won't be consistent with the system ones (both on light and dark themes)
- fix for an issue where storage devices won't load because some of them might be locked with BitLocker
- fix for an issue where network stats won't load on devices with VMs and/or third-party VPNs installed
- fix for an issue where most system tools like `bcdedit`, `wsreset`, `powercfg` etc. would fail to launch because of the `SYSTEM` PATH environment variable being corrupted or missing (`%SystemRoot%\system32`) on some systems
- fix for logging failures when the EventLog service is not running in Windows - when the service is not available, the Event Viewer logging configuration will no longer be set
- fix for an issue where a temp file would not cleaned after changing the _Digital Markets Act_ option
- fix for an issue where opening the app would not bring the window in the foreground in some scenarios
- potential fix for an issue where startup apps won't load because of broken registry paths
- potential fix for an issue where using the _Browse_ context menu option from apps, startup apps or services would fail to launch File Explorer because File Explorer is not the default file manager. The fix should use the default file manager now, even if it's a third party one
- replaced `rstrui.exe` with `systempropertiesprotection.exe` to actually open the _Create a restore point_ window on the welcome experience screen
- fix for an issue where the redirect button for the _Search indexing_ would not open the correct settings page on Windows 10
- fix for an issue where the God mode option would fail to turn off because the folder was manually deleted
- fix for an issue where the ultimate performance power plan option would fail to load its state on some systems
- gracefully handled a few exceptions:
    - handled an exception when loading services that are no longer found
    - handled the case when the app runs out of system memory or out of disk space, by showing a descriptive warning
    - handled cases where certain operations on services might fail due to internal API exceptions
    - handled a case where loading modern apps (including startup ones) or subscribing to catalog changes for modern apps would fail if **AppX Deployment Service (AppXSVC)** is missing, fails to start or is stopping. It will now only load and subscribe for classic apps. A UI warning will be added at a later point to indicate the dependency on this service. For now the warning will be found in logs (EventViewer)
    - handled cases where the **StoreContext** might be unavailable because its services or the Store itself is not installed on the device (like using an LTSC or debloated version of Windows for example)
    - handled some cases where operations on files could not be done because they were in use by other processes (loading startup apps, deleting a startup app, toggling the app shortcut option etc.)
    - handled an exception where the memory diagnostic could not be loaded because the **Event Viewer** logs are corrupted or not enough permissions were set to access them. Hovering over the heart icon will show the text _inaccessible logs_ in this scenario
    - handled an access denied exception preventing changes to certain registry keys because of antivirus protection; a descriptive warning will now be displayed
    - handled an exception when loading certain scheduled tasks

#### Technical

- added [a guide](https://bogdan-patraucean.github.io/about/wintoys/offline) for offline unattended installation - a script that doesn't require the Microsoft Store component or services to be installed (it's for technical users)
- upgraded to Windows App SDK 2.3.1
- upgraded to .NET 10
- logging is now faster and details were enriched to further troubleshoot errors and exceptions
- replaced native file and folder pickers with modern APIs
- reduced CPU usage spikes while loading OS stats on the home page
- added logging for when the restore operation fails for a setting (EventViewer can be checked for details)

<br>

> ### **2.4.12.0** • Oct 5, 2025

#### New features, changes and improvements

- added app execution alias, now the app can be launched from the command line (the execution alias is also used to create the app shortcut on desktop), all you need to do is open the Terminal, or the old command prompt, type `wintoys` and press enter

#### Bug fixes and stabilization
  
- fixed an issue where apps won't load due to old MSI installers adding unhandled value types in the registry
- fixed an issue that would cause an exception when the device setup region is missing from the registry
- fixed an issue where checking for a service's active dependents when trying to stop it would fail due to localization resources not being found
- fixed an issue where the UCPD option would not load because the ucpd service does not exist

<br>

> ### **v2.4.6.0** (25H2 ready update) • Oct 4, 2025

#### New features, changes and improvements

- bumped minimum supported application version from 19041.0 to 19044.1706 (this will make sure the OS contains the update that allows the application to run elevated, as 1706 servicing update is required and [MSIX does not yet cover this scenario](https://github.com/microsoft/WindowsAppSDK/issues/5730), (Windows 10 will still be supported despite the fact that official suport is ending this month)
- improved welcome screen _end presentation_ flow UX (the button will now be easier to spot)
- Storage cleaner improvements:
  - added support for all browser release channels (Beta, Dev, Canary, Nightly, etc.)
  - added label with the free space available on disk C
  - added a lot of new paths to scan for temporary files in the already existing categories like LiveKernelReports folder
  - relocated the tooltip details to be always visible
  - renamed the junk cleaner to storage cleaner, as not everything is junk (icon updated as well)
  - items from the tree that don't occupy space on the disk will no longer be displayed (except for the System category)
  - improved performance of the deletion process
  - added new items:
     - Logs (Windows logs)
     - Others (only apps or services that come packaged with Windows, like Remote Desktop, Widgets, or Nuget, for developers)
  - fixed a bug showing an incorrect number of files deleted in the toast notification
  - fixed a bug where the MEMORY.DMP file would not be deleted
  - fixed an issue where scanning would fail due to the root directory not existing 
- New advanced reset/troubleshoot network dialog that's replacing the flushing DNS one, with multiple options:
   - DNS cache
   - Windows socket catalog
   - TCP/IP protocol: 
   - HTTP proxy
   - Firewall rules
   - Network adapters
   - IP adress
- Startup apps:
  - added startup items from the Startup folder execution delay option
  - relocated the list of applications, will be displayed in a content dialog for a better scrolling experience
  - added a default focus on the application name field when opening the dialog to add a new startup app
- DMA improvements and fixes:
  - fixed a bug where DMA status would be incorrectly displayed in certain scenarios like choosing an EEA region during Windows installation setup and then changing it to one outside EEA
  - in EEA countries the DMA option will no longer be displayed since it's on by default
  - added a tooltip detail regarding SFC reverting the effect of DMA
  - added a [FAQ section](https://bogdan-patraucean.github.io/about/wintoys/faq.html#why-cant-i-uninstall-microsoft-edge-even-if-i-enabled-the-digital-markets-act-option) for LTSC  versions of Windows not supporting the uninstallation of Microsoft Edge
- Performance benchmark:
  - updated the performance score icon to be less confusing (the star suggested a 5 star rating system)
  - removed GamingScore as it was hardcoded to 9.9 due to winsat no longer supporting it (the score might drop because of this)
  - added the maximum score legend when hovering over the score (maximum is 9.9, not 10)
- added _num lock on by default_ option under tweaks/system
- added _co-installers_ option under health page (can help prevent software auto-installers like Razer Synapse, when you plug-in a new mouse)
- added _driver updates_ option under health page (can help prevent Windows from overriding the GPU driver with an outdated version)
- the system model should now display a more reliable value on the home page
- rewritten messages for File Explorer and Microsoft Store dialog options from the cleanup section
- added the total used space of restore points and a backup warning to the system restore dialog from the cleanup section
- when setting the Windows updating mode to manual, notifications will no longer annoy the user, being fully manual
- added application window minimum height and width
- default app size takes scaling into consideration
- added a debounce to all input fields for better validation performance and a better user experience


#### Bug fixes and stabilization

- gracefully handled access denied error
- fixed _1 is not a supported codepage_ error when trying to run DISM
- fixed crashes when resizing on some scalings
- fixed an issue where multiple ultimate performance power plan entries were created when turning the option on/off in some cases
- fixed an issue where app updates option would no longer work, after a recent Microsoft Store [update](https://www.neowin.net/news/microsoft-no-longer-allows-turning-off-app-updates-in-the-microsoft-store)
- fixed Snipping Key option not reflecting the OS state
- fixed Windowed mode optimization option not reflecting the OS state on a clean system install
- fixed an issue where some options would be displayed as disabled when loaded on the landing page
- fixed some issues where certain apps were missing from the apps page like Remote Desktop Connection (uninstallable starting from Windows 11 version 23H2), Paint (uninstallable starting from Windows 10 22H2 19045.3758), Snipping Tool (uninstallable starting from Windows 10 22H2 19045.3758), NVIDIA HD Audio Driver, etc.
- fixed an issue where apps with major version 0 were not having the version displayed (for example PowerToys with version 0.94.0.0)
- fixed an issue where apps where displayed using the Store display name instead of the system name (for example Files App will now be displayed as Files, Windows Calculator as Calculator)
- fixed an unhandled exception when the store context might not be available on the device
- fixed an issue where a removed profile option will break the compatibility scanning
- fixed showing empty space for the memory frequency on some virtual machines
- potential fix for not terminating Dropbox promotion app

#### Technical

  - upgraded to .NET 9
  - upgraded to Windows App SDK 1.7
  - updated libraries
  - replaced custom titlebar theming with the new native API introduced in 1.7
  - replaced getting UBR (Windows revision version) from registry with native API

<br>
  
> ### **v2.0.91.0** • Jun 17, 2025

#### New features, changes and improvements

- updated translations

#### Bug fixes and stabilization

- fixed an issue where Alt + Tab might make the app freeze
- fixed an unhandled exception when the store context might not be available on the device
- fixed an issue where a removed profile option would break the compatibility scanning

#### Technical

- improved security of the feedback process
- updated libraries
- upgraded .sln to .slnx

<br>
  
> ### **v2.0.81.0** (major update) • Mar 31, 2025

#### New features, changes and improvements

- designed a new **logo**, with colors dinamically adapting to your theme (light or dark); you might have to rebuild the icon's cache for the icon to update everywhere in the system - you can use Wintoys for this: Health section > Icons cache
- revamped the welcome experience (it's now fullscreen and includes a shortcut for system restore)
- added a neat titlebar app icon animation that will play when the app opens
- added system settings restoration: you can now undo all the changes to the state when the app was first opened; even settings changed by the system itself will be detected
- redesigned sorting and filtering dropdowns across all pages and improved their performance
- added storage system property on the Home page, with on-hover details about partitions, disk type, disk interface, disk model and disk serial number
- added uptime system property on the Home page
- system properties such as storage used space or video card driver will update periodically to reflect the system changes in real time
- settings that require an explorer.exe restart will no longer automatically restart it, letting you to choose the right moment; you will be informed that a restart is requierd with the _Action required_ button from the bottom left, which once clicked will offer you the option to restart explorer.exe
- File explorer section changes and improvements:
    - added _Classic interface_ option (on Windows 11)
    - added options to set _Home_ and _Gallery_ items (on Windows 11)
    - changing _Hidden system files and items_ or _File extensions_ options no longer require a refresh of File explorer
    - the toast to reopen File explorer will now only appear if a window is already opened
- added _Digital Markets Act_ option under Tweaks > System; unlocks exclusive features for EEA (European Economic Area), such as being able to uninstall Edge, but only by launching the uninstaller from a Microsoft signed process like Control Panel or the Settings app; this option does not change your region settings, but Microsoft made it work only with country  codes, not region codes; for example, if you live in Bahrain, you'd have to set the Windows region to India
- added _End task_ option under Tweaks > System (on Windows 11)
- added _Home page in settings_ option under Tweaks > Ads (on Windows 11); this will remove the Home page in Windows settings app
- added new _Super-user_ section under Tweaks with the following options:
    - God mode - moved from the System section
    - Developer mode - new
    - User account control - moved from the System section
    - User choice protection driver (UCPD) - new (hidden if the service is completely missing)
- added an option to receive a notification whenever a startup app is enabled (on Windows 11)
- changing _This PC_ and _Recycle Bin_ options no longer require a manual desktop refresh
- changing _Clock with seconds_ option no longer requires an explorer.exe restart on Windows 11
- the displayed video card will now always be the high power one if present (external or dedicated)
- changed validation behavior for all content dialogs due to consistency reasons (now the action button will be disabled until all validation requirements are met)
- replaced error reporting service: AppCenter is being shutdown by Microsoft on 31st of March, so it was replaced by Application Insights
- updated UAC option icon to match the system one
- improved applications size calculation accuracy and sent an email to Gaben to fix Steam not reporting the size of games according to Windows guidelines
- replaced the teaching tip with a tooltip so a click is no longer needed for the information to be displayed (consumes less memory as well)
- the Cleanup section was moved at the top of the page for a more convenient access
- the junk cleaner now supports Opera and Brave browsers, and crash dumps files in the Error reporting category
- added entrance missing animations for apps and services pages (will play when the pages are set as a landing page)
- the option to unpin everything from the taskbar was removed due to the new [UCPD](https://www.reddit.com/r/Windows11/comments/1imcltj/microsoft_added_a_hidden_driver_that_blocks_third/) service that blocks changes to certain registry keys
- the uninstall option will be greyed out for Windows Security, App Installer and Settings app because they can no longer be removed using official Windows APIs
- repair tool logs dialog now has a smaller font for better readability where there's a lot of text
- a native restart API will now be used to restart Windows when a restart is required to apply some settings
- the _Ultimate performance power plan_ option will now be disabled on unsupported devices
- removed _Watermark_ option under Tweaks > Desktop due to Microsoft making it impossible to safely remove it in recent versions of Insider Preview

#### Bug fixes and stabilization

- fixed an issue where the window size was going out of bounds of the screen on smaller resolutions
- fixed a library issue when loading scheduled tasks (noisy scheduled tasks that require a password to be disabled will be ignored due to security reason)
- fixed _Action required_ button not hiding when reverting the wallpaper quality setting to the original value
- fixed an issue where buttons with progress rings were not preserving their space (meaning their size would change to fit the progress ring)
- fixed an issue with system model and manufacturer not being correctly identified on laptops
- fixed an issue where _Delivery optimization_ option was displayed as disabled when _Devices on the internet and my local network option_ was selected in Windows settings app
- fixed an issue where the divider between sections in a tooltip for services would appear when there is no content to separate
- fixed a random infinite loading when uninstalling modern (Store) apps
- fixed not correctly setting Windows update mode when Windows DisplayVersion is not found in the registry
- fixed an issue where the apps page will crash on devices with Umm Al-Quara calendars
- fixed an issue where the apps page might not load due to versioning containing characters
- fixed an annoying refresh button animation when uninstalling an app or changing a service
- fixed not logging all home page errors for system properties in the EventViewer


#### Known issues

- Alt + Tab might make the app freeze; this is a known WinUI 3 bug that has not yet been fixed by Microsoft, you can find more details about the issue [here](https://github.com/microsoft/microsoft-ui-xaml/issues/10213)

#### Technical

- removed Powershell SDK dependency and reduced app size from 65 to 48 MB
- updated packages

<br>

> ### **v1.3.15.0** • Apr 29, 2024

#### Bug fixes and stabilization

- fixed an issue when stopping SYSTEM account owned scheduled tasks (SYSTEM tasks are now skipped)
- fixed an issue when loading corrupted scheduled tasks
- fixed an issue while closing the app

<br>

> ### **v1.3.12.0** • Apr 27, 2024

#### New features, changes and improvements

- a service start mode can now be changed even if the service is stopped

#### Bug fixes

- fixed an issue where the Junk Cleaner would not open again after being closed
- fixed an issue when loading the Store apps

<br>

> ### **v1.3.8.0** • Apr 25, 2024

#### New features, changes and improvements

- added startup entrance animation for the Home page
- updated some translations and added a missing one

#### Bug fixes and stabilization

- fixed services not updating correctly after internal or external changes
- fixed not being able to delete a manually added startup app
- fixed a crash caused by double clicking on a dialog button that would sometimes result in trying to open the same dialog twice
- fixed an issue where restoring the window after opening the app maximized would place it into a weird position

<br>

> ### **v1.3.0.0** (anniversary update) • Apr 18, 2024

#### New features, changes and improvements

- added **Memory diagnostic** feature under Health page
- added **Sleeping pill** feature under  Health page
- added **App updates** option under Health page
- added **Windowed mode optimizations** option under Boost/Gaming settings
- added **Watermark** option under Tweaks/Desktop (only for Insider Previews)
- added two new languages: Italian and Polish
- improved the **Junk Cleaner** by:
     - adding missing files from the Disk Cleanup tool (error reports and dump files)
     - adding the ability to display and select browsers individually
     - adding file size and file count for selected items
- the Reboot button is now hidden instead of disabled when a reboot is not required
- improved layout alignment on the Home page and added two missing translations
- updated some border colors to be more visible on dark theme
- changed the benchmark button's icon and the tooltip translation
- changed the progress ring to a progress bar for apps and services changes
- removed process tracing for win32 apps as it was unreliable (the progress will only be displayed for store apps)
- when an app or a service is changing, now the context menu will not be displayed since the options are disabled
- changed the service context menu so that when it can't be stopped, the start mode is disabled

#### Bug fixes and stabilization

- fixed an issue where closing the app would throw an exception (the most occuring exception)
- handled startup crash when certain date information was unavailable on Umm Al-Qura calendars
- fixed an issue where extracting spotlight images to a deleted destintion folder would not work
- fixed an issue where uninstalling an app will break updating the list of apps in realtime
- fixed not being able to open the context menu of a selected service
- fixed an issue where hibernation file size percent was displayed as 20% when the default was actually 40%
- handled exceptions when loading apps and startup apps
- handled exception when stopping an unexisting service
- handled exception when loading a benchmark file that's in use
- handled exception when deleting an unexisting file of a startup app
- handled exception of missing service's translations for `Auto` and `System` start modes
- handled exception when turning off Widgets while the registry key is missing
- handled exception when trying to kill a browser for cache cleaning
- handled exception when counting system restore points

#### Technical

- upgraded to .NET 8
- updated WinAppSdk to 1.5.2
- removed Mapster

<br>

> ### **v1.2.35.0** • Dec 2, 2023

#### Bug fixes and stabilization

- fixed regression of Health page crashing on some systems with exotic date time formats
- fixed dialogs border color when changing OS theme
- fixed multiple win32 app uninstall errors
- fixed null reference exception for license channel
- fixed error when registry key access is denied while loading apps

#### Technical

- updated to cswin32 0.3.49

<br>

> ### **v1.2.25.0** • Nov 30, 2023

#### New features, changes and improvements

- updated privacy policy and copyright range
- updated some translations

#### Bug fixes and stabilization

- handled error for volume licenses
- fixed registry GetNumber method when passing an invalid number as string

<br>

> ### **v1.2.22.0** • Nov 27, 2023

#### New features, changes and improvements

- added the top requested feature, localization infrastructure and the following languages:
     - Romanian
     - French
     - Turkish
     - Spanish
     - German
 - added new information when hovering over your Windows version on the _Home_ page
     - license status
     - license channel
     - product key
     - UBR (update build revision)
 - improved app startup times by optimizing CPU and GPU usage algorithms
     - the CPU usage now sits under 1% with optimized code on the Home page (previously there were spikes at every 2 seconds with values between 1-3% on a 13th gen i7)
     - querying the GPU usage is now 1.6 times faster
 - HAGS option will now be disabled if not supported by the GPU
 - added setting to place a shortcut of the app on your Desktop
 - added Widgets option under _Tweaks > Desktop_ (only Windows 11)
 - added Account notifications option under _Tweaks > Start menu_
 - added Suggested notifications option under _Tweaks > Ads_
 - added the option to choose a folder for where spotlight images should be extracted (previously extracted images will be kept and new ones will be apended)
 - added support to show percentages based on culture
 - added support to unpin search, task view, widgets and copilot from the taskbar when using the option to unpinn all items
 - added file name validations when adding an app to open at startup (invalid characters and max length)
 - added checks for safe mode when loading apps and warning on Home page
 - added a system restore warning/recommendation on the welcome experience
 - moved Clock with seconds option from _Tweaks > Desktop_ under _Tweaks > System_
 - File Explorer will now be restarted automatically when setting the Classic context menu option
 - improved welcome experience using FlipView and PipsPager
 - better email validation for the Feedback form
 - changed border color of selected services to be the system accent color (for better visibility)
 - changed apps' and services' labels to have rounded corners (for consistency)
 - all tooltip toggles are now consistently displayed on the left when hover over them
 - changed God mode icon
 - updated to Windows App SDK 1.4.3
 - updated to CommunityToolkit 8
 - removed WUApiLib DLL reference
 - removed IWshRuntimeLibrary DLL reference
 - removed WMI dependency for Restart graphics driver option
 - replaced performance counters for network traffic speed
 - replaced performance counters with PerfLib to query the GPU usage

#### Bug fixes and stabilization
 
- fixed an issue where turning off _Lockscreen fun facts, tips and tricks_ would disable the wallpapers slideshow
- fixed an issue where remaining orphan apps registry keys would not be removed when trying to uninstall them
- fixed an issue where expanding the Cleanup section would render the transition with lag
- fixed an issue where TaskScheduler would throw an error on create folder
- fixed an issue that would throw an error on some configurations when getting the active power plan
- fixed an issue that will sometimes not activate the app window when minimized while closing or rebooting your device
- fixed an issue where the Shortcut Arrow option would not apply due to a race condition
- fixed an issue where the network statistics would no longer be available while using some VPNs like ExpressVPN
- fixed an issue where the GPU usage was displayed correctly only for 3D engine tasks
- fixed an issue showing the wrong GPU on multimonitor setups
- fixed an issue where the GPU name is not displayed on a VM

<br>

> ### **v1.1.65.0** • Jul 23, 2023

#### Bug fixes and stabilization

- fixed Health page crashing on some systems with "exotic" date time formats
  
<br>

> ### **v1.1.58.0** • Jul 20, 2023

#### New features, changes and improvements

- improved spacing across the app
- clicking Properties on a startup app will now open the Properties dialog much faster

#### Bug fixes and stabilization

- handled WMI unavailability (a reason for some of the startup crashes)
- fixed benchmark not loading all scores
    
<br>
 

> ### **v1.1.55.0** • Jul 7, 2023

#### New features, changes and improvements

- Windows Repair
    - changed how results are displayed: a complete list of logs will be displayed instead of a summary, accessible via a button
    - added the percentage on top of the progress bar
    - fixed not enabling Scan and Repair buttons in some cases where internet was reported as disconnected
- improved hibernation percent file size format validations

#### Bug fixes and stabilization

- fixed enabling defragmentation when task folder does not exist
- replaced powercfg with win32 apis to avoid issues for different languages
- logging to EventViewer when the service is not available will no longer crash or display an error
- other stability improvements
    
<br>

> ### **v1.1.38.0** • Jun 22, 2023

#### New features, changes and improvements

- added warning for when a startup app that's an antivirus can't be disabled

#### Bug fixes and stabilization

- fixed app no longer being displayed when reopened after closing it while minimized
- fixed tools like Windows Repair not working due to the OS encoding not being found
- fixed not being able to toggle some startup apps found in the Startup folder
- fixed error when resetting apps that don't have settings saved locally
- apps that might not have the Installed Date available are now displayed

#### Technical

- added Microsoft.VCLibs.140.00.UWPDesktop as a dependency because it might fix some startup crashes

<br>

> ### **v1.1.32.0** • Jun 17, 2023

#### New features, changes and improvements

- added search by family name for store apps
- removed Create Restore Point button as the feature was not working reliably
- updated, replaced and removed some unused or legacy packages

#### Bug fixes and stabilization

- tools like Windows Repair, Battery Report, System Restore, should now work no matter what language is set in the OS
- fixed hibernation file size percent input format errors
- fixed appxmanifest root error for startup apps
- fixed Drive Optimization by replacing powershell commands with TaskScheduler library
- fixed Search context menu option (apps, services) for some default browsers not working
- fixed not launching the app as admin if the user was not an administrator (this was causing a lot of access denied errors)

#### Technical

- updated, replaced and removed some unused or legacy packages


<br>

> ### **v1.1.16.0** • May 23, 2023

#### New features, changes and improvements

- rephrased all descriptions to be more clear for both Boost and Health pages
- added recommendations and details as tooltips over the toggles so you know all the benefits and downsides of those settings
- added Classic context menu tweak for Windows 11 under Tweaks > Desktop
- added Taskbar clock seconds tweak for Windows 11 Moment 3 under Tweaks > Desktop
- added Camera on/off indicator under Tweaks > Privacy
- added warning when trying to uninstall Microsoft Store and App Installer
- added Error Reporting to improve app stability under Settings
- added revision version number for Win32 apps
- added a warning for when the Ultimate Performance Power Plan is not supported
- improved About section under Settings
- improved Autoinstall suggestions by covering more cases (apps should no longer reinstall after Windows updates)
- trying to safely uninstall Edge no longer works so the option is now disabled

#### Bug fixes and stabilization

- fixed VBS not disabling
- other stability improvements

  <br>
 
> ### **v1.0.46.0** (big-bang) • Apr 18, 2023
