### Latest
+ The format of the images changed to PNG
+ Distutils is no longer used. It changed to setuptools.


### Version 2.2.0
New:
+ Open a file selection dialog when an item has two or more file attachments.
+ Added support for snap package creation.

Changes:
+ Retrieve abstract only when the option is activated in the preference window.
+ Show et al. when the entry has three or more authors (instead of five).
+ Retrieve item even if it has no authors.
+ Use NSIS to generate the windows installer.
+ Use a unified setup script for all platforms.
+ Use cxFreeze to create Windows setup file and macOS bundle.
+ Retrieve different title fields from the Zotero database

Bugfixes:
+ A running instance of Qnotero is activated when a new one starts.
+ Missing DLL added to the Windows setup file.