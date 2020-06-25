## Version 2.2.1(pre)
New
+ Added support for snap package creation.
+ Contextual menu on the search results, with options to copy some entry's information.
+ Retracted papers are ignored and not parsed from the Zotero database.
+ Editors are now properly identified and added as such. This addition allows searching for editors in the Zotero database.

Changes:
+ The format of the images changed to PNG
+ Setuptools replaced distutils as setup framework
+ The Main window is no longer hidden when the mouse is lost. This change is needed for the correct implementation of the new contextual menu.


Bugfixes:
+ All the search terms are now properly matched.
+ Improved logic for parsing Zotero database: items marked as attachments are ignored since they are not bibliographic references.
+ Other fixes

## Version 2.2.0
New:
+ Open a file selection dialog when an item has two or more file attachments.

Changes:
+ Retrieve abstract only when the option is activated in the preferences window.
+ Show et al. when the entry has three or more authors (instead of five).
+ Retrieve item even if it has no authors.
+ Use NSIS to generate the windows installer.
+ Use a unified setup script for all platforms.
+ Use cxFreeze to create Windows setup file and macOS bundle.
+ Retrieve different title fields from the Zotero database

Bugfixes:
+ A running instance of Qnotero is activated when a new one starts.
+ Missing DLL added to the Windows setup file.