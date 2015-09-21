# Release Notes

#### SIM 1.4 rev. 150921 (Update-1) and further releases 

SIM 1.4 rev. 150921 Update-1 and further releases are available as native GitHub releases here:  
https://github.com/Sitecore/Sitecore-Instance-Manager/releases

#### SIM 1.4 rev. 150618 released on June 18, 2015

[MainWindow]

* MainWindow style is updated to Office 2013 
* Ribbon got more useful buttons and menu ([sim14.gif](http://dl.sitecore.net/updater/1.1/sim/sim14.gif))
* Preheat feature is disabled by default
* Log In Admin timeout is extended to 5 minutes

[Downloads]

* Download Sitecore 6.x and 7.x wizard is fixed
* Download Sitecore 8.x is implemented

[Install]

* Configuration settings are updated
* Added support of Sitecore 7.2 rev. 150408 
* Added config for Sitecore 8.0 initialize speed improvement in dev environments
* Coub was removed
* DataFolder set via include file
* MailServer set via include file
* ServerSideRedirect set via include file

[Reinstall]

* Added support of hotfixes

[Tools]  

* SCLA was embedded  
* SSPG was embedded as ClickOnce link

#### SIM 1.3 rev. 150224 (Update-8) released on February 26, 2015

This release contains bug fixes and few small enhancements.

[App]

1. [Issue 284](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/284) - [App] Implement random Coub shown during operation in progress
1. [Issue 298](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/298) - [App] Update Support Toolbox to 8.0 Dashboard version

[MainWindow]

1. [Issue 296](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/296) - [MainWindow] Implement Collect memory dump with MGAD bundled tool
1. [Issue 283](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/283) - [MainWindow] Implement Attach debugger bundled tool
1. [Issue 287](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/287) - [MainWindow] Speed up instances list
1. [Issue 271](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/271) - [MainWindow] SIM Tool will not load if web.config is invalid
1. [Issue 276](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/276) - [MainWindow] SIM doesn't work after install
1. [Issue 289](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/289) - [MainWindow] Specify Backend and Frontend browser and login admin via chrome
1. [Issue 249](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/249) - [MainWindow] Courier <sitecorediff> elements break SIM menu tasks
1. [Issue 292](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/292) - [MainWindow] web config result xml normalized xml button works as non normalized
             
[Install]    
             
1. [Issue 297](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/297) - [Install] Add support of 7.5/8.0 modules
1. [Issue 295](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/295) - [Install] Add Simple MVC presentation package
1. [Issue 291](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/291) - [Install] Move all configuration packages to separate configuration step
1. [Issue 294](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/294) - [Install] Show only appropriate configuration options for selected Sitecore version
1. [Issue 285](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/285) - [Install] Review step does not indicate versions
1. [Issue 290](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/290) - [Install] Install JetStream fails due to CRM connection string
1. [Issue 286](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/286) - [Install] Searching unchecks already selected modules
1. [Issue 293](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/293) - [Install] Add support of wrong Sitecore 8 distributive name

[Delete] 

1. [Issue 288](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/288) - Deleting instance does not update Windows Registry

#### SIM 1.3 rev. 141126 (Update-7) released on November 26, 2014 

This release contains bug fixes and few small enhancements.

[Known Issues]

1. [Integrated Security is not supported](KnownIssue-IntegratedSecurity)
1. [HTTPS or IP-based bindings are not supported](KnownIssue-IpBindings)
1. [SQL Server 2012 default user account is not supported](KnownIssue-SqlServerDefaultAccount)

[App]

1. [Issue 263](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/263) - [App] Allow running different operations in parallel by default
1. [Issue 266](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/266) - [App] Incorporate MongoDB installer

[Plug-ins]

1. [Issue 270](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/270) - [Plugins] Enable bundled plug-ins by default
1. [Issue 269](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/269) - [Plugins] Incorporate Sitecore Rocks plug-in

[MainWindow]

1. [Issue 268](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/268) - [MainWindow] Add skip option to the instance is warming up dialog
1. [Issue 267](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/267) - [MainWindow] Open current log file watcher uses wrong filter
1. [Issue 264](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/264) - [MainWindow] Open current log file doesn't work with spaces in file path
1. [Issue 261](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/261) - [MainWindow] Open in browser buttons should check if site is stopped
1. [Issue 252](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/252) - [MainWindow] Open Support Toolbox uses bypass admin in both buttons
1. [Issue 258](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/258) - [MainWindow] Open in different browser buttons
1. [Issue 255](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/255) - [MainWindow] Improve Log in admin logic

[Install]

1. [Issue 260](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/260) - [Install] Open Visual Studio final action in wizard
1. [Issue 259](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/259) - [Install] Enable server side redirect for error pages
1. [Issue 257](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/257) - [Install] Speed up installation by ignoring RTE dicts
1. [Issue 246](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/246) - [Install] MongoDB connection strings with invalid chars
1. [Issue 254](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/254) - [Install] Mail server does not get configured

[Wizards]

1. [Issue 265](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/265) - [Delete] Mongo databases are not deleted
1. [Issue 247](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/247) - [Setup] Cannot apply permissions
1. [Issue 262](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/262) - [Download] Do not cache products list locally
1. [Issue 256](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/256) - [Restore] ALTER DATABASE is not permitted while a database is in the Restoring state
1. [Issue 253](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/253) - [Reinstall] Custom port bindings are not recreated correctly
1. [Issue 242](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/242) - [Export] Temp folder setting

#### SIM 1.3 rev. 140916 (Update-6) released on September 22, 2014 

This release contains bug fixes and few small enhancements: 

1. Support of Sitecore 7.5/8.0 
1. showing readme messages of the packages selected to install
1. enhance open current log file button

#### Issues resolved:

[MainWindow]

1. [Issue 240](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/240) - [MainWindow] Enhance Current Log file button
1. [Issue 241](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/241) - [MainWindow] Double click doesn't work
1. [Issue 233](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/233) - [MainWindow] SIM unresponsive for 30+ seconds just after startup
1. [Issue 234](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/234) - [Updater] Make updater independent from external assemblies

[Restore]

1. [Issue 235](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/235) - [Restore] Restore databases does not skip already processed items when retry
1. [Issue 236](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/236) - [Restore] Restore database steps fails with IIS exception

[Install]

1. [Issue 226](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/226) - [Install] Reporting database for Sitecore 7.5 not connected during instance installation
1. [Issue 230](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/230) - [Install] SIM Instance Installation crashes on start-up every time
1. [Issue 237](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/237) - [Install] Failed to build a manifest
1. [Issue 238](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/238) - [Install] Display packages readme messages on review step
1. [Issue 239](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/239) - [Install] Operation has timed out error when installing packages

#### SIM 1.3 rev. 140819 (Update-5) released on August 19, 2014 

This is big release that includes new compact Ribbon buttons arrangement, bug fixes and new small features. Invisible, but very important change is related to addressed manifest engine that now supports solid merging logic that allows writing manifests to custom modules and packages. 

Note, there are a lot of small fixes that are not detailed in release notes.

#### Issues resolved:

[Plug-ins]

1. [Issue 219](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/219) - [Plug-in] Implement Publish Dialog plug-in

[MainWindow]

1. [Issue 193](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/193) - [MainWindow] Refresh failed ... The type initializer for 'SIM.Products.Product' threw an exception.
1. [Issue 201](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/201) - [MainWindow] Improve log in admin logic
1. [Issue 200](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/200) - [MainWindow] Publish button on Ribbon
1. [Issue 212](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/212) - [MainWindow] Refresh instances list after each button press
1. [Issue 213](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/213) - [MainWindow] Improve manifests update mechanism
1. [Issue 206](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/206) - [MainWindow] Improve search by checking Sitecore version
1. [Issue 195](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/195) - [MainWindow] Address Visual Studio templates
1. [Issue 221](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/221) - [MainWindow] Add buttons to open different folders
1. [Issue 224](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/224) - [MainWindow] Add open Showconfig.xml file button

[Wizards]

1. [Issue 202](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/202) - [Setup] Setup must take settings from existing Sitecore instances
1. [Issue 197](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/197) - [Setup] Setup wizard issues
1. [Issue 209](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/209) - [Restore] Restore wizard must stop application pool
1. [Issue 210](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/210) - [Export] Add an option to cleanup solution before ziping
1. [Issue 198](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/198) - [Backup] Backup created in wrong folder
1. [Issue 196](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/196) - [Import] Disable Integrated Security in connection string while importing
1. [Issue 223](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/223) - [Export] Add Exclude License option

[Install]

1. [Issue 203](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/203) - [Install] Add support of Sitecore 7.5
1. [Issue 208](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/208) - [Install] Speed up installation
1. [Issue 194](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/194) - [Install] Add Package button crashes application
1. [Issue 217](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/217) - [Install] When installing DMS 7.1+ uncomment MvcAnalytics.config
1. [Issue 216](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/216) - [Install] Select latest version of module by default
1. [Issue 215](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/215) - [Install] Improve CD Configuration package
1. [Issue 214](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/214) - [Install] WFFM must use SQL Server by default
1. [Issue 211](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/211) - [Install] Install items using sitecore\admin user account
1. [Issue 061](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/061) - [Install] Wrong existing instance
1. [Issue 207](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/207) - [Install] Add support of SOLR
1. [Issue 205](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/205) - [Install] Can't install packages when data folder is /data
1. [Issue 204](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/204) - [Install] Search Modules and Custom Packages by shortname
1. [Issue 199](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/199) - [Install] DMS 7.2 is installed wrong
1. [Issue 192](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/192) - [Install] Handle hard drive permissions the same as Sitecore Installation Wizard does.
1. [Issue 218](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/218) - [Install] Implement Add Module button
1. [Issue 220](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/220) - [Install] Error while installing DMS 7.1+ two times 
1. [Issue 222](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/222) - [Install] Error when installing package takes more 30 minutes

#### SIM 1.3 rev. 140402 (Update-4) released on April 02, 2014 

#### Issues resolved:

[General]

1. [Issue 030](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/30) - [Wizard] Make wizard window collapsible
1. [Issue 105](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/105) - Setup wizard doesn't create folder
1. [Issue 155](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/155) - Preheat instance feature hangs
1. [Issue 156](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/156) - Log in admin feature doesn't work
1. [Issue 157](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/157) - Updater crashes on start-up every time
1. [Issue 165](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/165) - Introduce additional log file for debug logging and use primary log for important entries only
1. [Issue 168](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/168) - Use x86 architecture to speed up start up
1. [Issue 170](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/170) - Improve Open Visual Studio button
1. [Issue 179](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/179) - Advanced Settings dialog shows settings only for used components
1. [Issue 180](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/180) - [Hosts Editor] scroll to end when new entry is added
1. [Issue 189](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/189) - Open current log file doesn't work
1. [Issue 191](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/191) - Manifests updater doesn't clear caches

[Install]

1. [Issue 012](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/12) - [Install] Select an oldest version and revision by default
1. [Issue 160](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/160) - [Install] Modules list search is not cleared when moving back
1. [Issue 169](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/169) - [Install] Add Package button clears selected packages
1. [Issue 177](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/177) - [Install] Add multiple selection to Add Package button
1. [Issue 178](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/178) - [Install] Add Add Package button to Review step
1. [Issue 181](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/181) - [Install] Log in admin final action doesn't work
1. [Issue 184](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/184) - [Install] Uncomment MvcAnalytics.config.disabled when installing Analytics onto 7.1+
1. [Issue 186](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/186) - [Install] Implement more configuration templates
1. [Issue 188](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/188) - [Install] Sitecore 7.2 defaults .NET Framework 4.0 32 bit

[Export]

1. [Issue 119](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/119) - [Export] Some symbols in folder paths are not supported.

1. [Issue 129](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/129) - [Export] Locked file corrupts export wizard
1. [Issue 164](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/164) - [Export] Wipe SQL Server credentials while exporting
1. [Issue 166](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/166) - [Export] Database backup operation fails if database name has special characters
1. [Issue 182 ](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/182) - [Export] Exclude temp data while exporting
1. [Issue 183](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/183) - [Export] The specified path, file name, or both are too long

[Import]

1. [Issue 161](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/161) - [Import] Backup contains Include\DataFolder.config file
1. [Issue 162](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/162) - [Import] Split post actions step 

[Plug-ins]

1. [Issue 020](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/20) - [Plugin Manager] Application will not restart after applying changes
1. [Issue 158](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/158) - [Plugin: LINQPad] LINQPad icon should use a transparent background
1. [Issue 163](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/163) - [Plugin: Tray Plugin] Application is closed if window is closed during startup
1. [Issue 187](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/187) - [Plugin: Support Toolbox] Update package to 1.0 rev. 140321
1. [Issue 190](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/190) - [Plugin: Update Licenses] Improve plug-in

#### SIM 1.3 rev. 140221 (Update-3) released on February 21, 2014

In this release stable plug-ins were incorporated as default functionality, and also three new plugins were added. It also got an engine for proper treating further Sitecore releases that downloads new metabase while application is shutting down. 

#### Features implemented:

1. [Issue 138](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/138) - Implement preheating Sitecore feature
1. [Issue 134](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/134) - Implement manifest updating mechanism
1. [Issue 136](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/136) - [API] Develop API for permanent data storage
1. [Issue 064](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/64) - [API] Advanced Settings API for plugins

#### Plugins implemented:

1. [Issue 041](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/41) - Implement Update licenses plugin
1. [Issue 148](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/148) - Implement SSPG plugin
1. [Issue 140](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/140) - Incorporate Linqpad plugin (author: Adam Conn)

#### Issues resolved:

[Install]

1. [Issue 042](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/42) - Add search boxes for filtering modules and custom packages
1. [Issue 053](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/53) - Package names with some symbols not installing
1. [Issue 054](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/54) - Ability to deploy Sitecore databases to remote SQL Server
1. [Issue 095](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/95) - Add support of product postfixes
1. [Issue 097](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/97) - Forbid choosing not supported framework versions
1. [Issue 126](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/126) - First page of Install wizard forgets data when returning back to 
1. [Issue 128](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/128) - Enhance Reorder Packages step
1. [Issue 135](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/135) - Add support of Web Forms for Marketers 2.4 rev. 140117
it

[General]

1. [Issue 026](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/26) - [Delete] Update hosts must be non-blocking processor
1. [Issue 037](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/37) - [API] Custom Final actions don't work
1. [Issue 063](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/63) - [Pipelines] Bad logging
1. [Issue 078](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/78) - Refactor to clean up dependencies
1. [Issue 147](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/147) - Improve documentation for API
1. [Issue 149](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/149) - Refactor Tool assembly
1. [Issue 150](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/150) - Missing application icon
1. [Issue 153](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/153) - Enhance logging

[Plug-ins]

1. [Issue 030](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/30) - [Visual Studio] Rename Solution file according to instance name
1. [Issue 072](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/72) - [Config Builder] Run tool against selected instance
1. [Issue 137](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/137) - [Emergency Login] Plugin doesn't work when instance is responsive
1. [Issue 139](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/139) - [Support Toolbox] Implement preheating feature
1. [Issue 145](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/145) - [Visual Studio] Improve Visual Studio support 
1. [Issue 146](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/146) - Incorporate stable plug-ins into main assembly

#### SIM 1.3 rev. 140114 (Update-2) released on January 14, 2014

This update includes manifests to the most recent Sitecore CMS releases.

#### Features implemented:

3. [Issue 96](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/96) - Reorder packages before installing
1. [Issue 113](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/113) - [Install] Add package button doesn't make it selected 
2. [Issue 123](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/123) - Implement Info Panel in the bottom of Instances List
4. [Issue 125](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/125) - Various API changes, will be updated later

#### Issues resolved:

[General]

* [Issue 117](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/117) - Sitecore ConfigBuilder API issues 
* [Issue 121](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/121) - Support of Web Forms for Marketers 2.3.0 rev. 131126 
* [Issue 122](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/122) - Reinstall Jetstream installs CMS 
* [Issue 124](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/124) - Make SPEAK package installed before ECM

[Plug-ins]

* [Issue 90](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/90) - [Emergency Login] Cold start doesn't work on slow machines 
* [Issue 103](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/103) - [Database Manager] Move database button 
* [Issue 116](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/116) - [Multiple Deletion] Non-informative failure message 

#### SIM 1.3 rev. 131206 (Update-1) released on December 06, 2013

#### Features implemented:

1. [Issue 58](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/58) - [Multiple Deletion](Plugins) plug-in

#### Issues resolved:

[General]

* [Issue 87](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/87) - [About Window] Official page link leads to wrong place
* [Issue 94](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/94) - Backup format was changed
* [Issue 102](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/102) - Visual Studio 2013 non-admin rights issue
* [Issue 49](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/49) -  [Install] Packages always put into /Data/Packages
* [Issue 92](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/49) -  [Plugins] Log Analyzer not using patched in Data folder

[Database Manager]

* [Issue 44](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/44) -  Database doesn't disappear after removal
* [Issue 46](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/46) -  Save paths during backup restoring

[Export]

* [Issue 69](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/69) - Choose filename just after importing

[Import]

* [Issue 67](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/67) -  Changing of the site bindings before the import process doesn't work
* [Issue 68](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/68) -  Choose wrong .zip fileclicking Export button
* [Issue 70](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/70) -  Ask user if license should be updated
* [Issue 71](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/71) -  Button Next starts importing
* [Issue 79](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/79) -  Instance doesn't appear when wizard closes
* [Issue 81](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/81) -  Empty folder prevents 

#### SIM 1.3 rev. 131030 (Initial Release) released on October 30, 2013

#### Features implemented:

2. [Issue 52](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/52) - [Emergency Login](Plugins) plug-in
1. [Issue 86](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/86) - [Export/Import](Manual-ExportImport) functionality
3. [Issue 85](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/85) - [Main Window] Change instance double click action 

#### Issues resolved:

* [Issue 6](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/6) - [Toolbox] Renamed Website folder
* [Issue 14](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/14) - [Database Manager] Cannot detach due to database is in use
* [Issue 50](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/50) - Make SIM write current version to log file
* [Issue 82](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/82) - [Main Window] Enhance instances list performance
* [Issue 83](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/83) - [Plugin] Log Analyzer got broken
* [Issue 84](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/84) - [Advanced Settings] Order Advanced Settings by xpath

#### SIM 1.2 rev. 130830 (Update-2) released on August 30, 2013

#### Features implemented:

1. New Ribbon / Windows 8 full support
2. [Extended plugin engine](API)
3. [Customizable Ribbon and Context Menu via App.xml file](API)
4. [Tray Plugin](Plugins)

#### Issues resolved:

[General]

* [Issue 1](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/1) - Sitecore Version Downloader hangs when invalid credentials were provided
* [Issue 2](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/2) - Setup wizard doesn't indicate process or applying permissions
* [Issue 9](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/9) - Invalid information in message box during the attaching databases
* [Issue 10](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/10) - [Advanced Settings] Default Product Name doesn't work
* [Issue 12](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/12) - Install Instance) - version defaults to oldest version
* [Issue 15](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/15) - Error while deleting databases during deleting instance
* [Issue 21](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/21) - Regular expression for local repository product detection
* [Issue 29](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/29) - [Main Window] Search instance case-specific
* [Issue 32](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/32) - [Downloader] Make SIM download manifests as well
* [Issue 33](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/33) - [Modules] WFFM 2.3.0 rev.130118 doesn't work

[Database Manager]

* [Issue 13](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/13) - [Database Manager] Batch detach freezes UI
* [Issue 27](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/27) - [Database Manager] Restore database dialog isn't closed when done
* [Issue 34](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/34) - [Database Manager] Restore database dialog falls with timeout exception

[API]

* [Issue 7](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/7) - [API] In Win8 plugin assemblies can't be loaded from plugin folder
* [Issue 8](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/8) - [API] IMainWindowLoadedProcessor plugins are not crash-safe

[MISC]

* [Issue 40](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/40) - Implement About button and dialog
* [Issue 43](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/43) - Implement new launcherless update mechanism

#### SIM 1.2 rev. 130530 (Update-1) released on May 30, 2013

#### Issues resolved:

* [Issue 18](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/18) – modules are installed in wrong order
* [Issue 24](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/24) – error when making backup of large solutions
* [Issue 28](https://bitbucket.org/alienlab/sitecore-instance-manager/issue/28) – added support of Sitecore 7 Initial Release and Sitecore 6.6 Update-5

#### Other changes:

* [Sitecore Support Toolbox](Plugins) plug-in was updated to 1.0 rev. 130522 version

#### SIM 1.2 rev. 130404 released on April 4, 2013

* Auto-updater
* [Sitecore CMS and DMS version downloader](Manual-Download)
* IIS Application Pool change operations
* [Plugin API](API) and [6 Bundled Plugins](Plugins)
...

#### SIM 1.1 rev. 120704 released internally on July 4, 2012

* Module installation with manifest-driven engine
* File Package installation 
* Wizard engine
...

#### SIM 1.0 rev. 120131 released internally on Januray 31, 2012

* Display list of installed Sitecore instances
* Install Sitecore CMS and OMS/DMS
* Re-install or delete Sitecore instance
* Backup/Restore Sitecore instances
...