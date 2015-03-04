![CalcTunes Interface](http://i.imgur.com/MrHzJxZ.png)

CalcTunes' core functionality is based around the ability to create customized media libraries consisting of only the locations you choose.  While the Filesystem source is always available, it does not provide all of the features that the Library mode supports.  Initially, you will not have any libraries available, so the first step in using CalcTunes is to create one.

# Creating a Library
To start, tap the "Add" button on the title bar or use the Create Library button in the menu button menu.  This will bring up the Library Builder.

# Entering Library Data
To complete this step, you must have OpenIntents' OI File Manager (or a compatible equivalent such as CyanogenMod's File Manager) installed.

First, enter the library's name.  Avoid non-standard symbols, using only letters, numbers, spaces, and dashes/underscores is recommended.  Keep the name short as well.  Good examples are "Internal", "External", "USB Drive", and "Server".  This name will appear in the main window on the source list.  After entering a name, tap the "Add Folder" button.  This brings up OI File Manager's folder picker.  Pick the folder you want to add and select OK.  Repeat for all the folders you wish to add.  Note that subfolders are automatically included, so if you have a folder full of music folders you only want to select the top-level folder.  If you wish to remove a folder, tap its name to select it and then click "Remove Selected".  Finally, click "Done" and you will receive a notification about the media scan status.  When the scan is complete, the library's icon should no longer have a warning sign.  The warning sign means that the library is either updating, has no database, or is (at least partially) offline.

# Updating a Library
CalcTunes currently does not automatically update the library folders when new media is added or old media removed.  For now, when you add or remove files from the library folders, you must run a library update.  The library update will scan through the folders and build a database of all the songs with their metadata tags.  It will also attempt to download album art from Last.fm, so you may wish to disable your data plan before updating if you don't want to download album art images.  I plan to add a toggle for this in the future.