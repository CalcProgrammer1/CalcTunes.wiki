## CalcTunes - A Full Featured Android Music Player
![CalcTunes Interface](http://img405.imageshack.us/img405/5434/screenshot1326265569355.png)

## What is CalcTunes?
CalcTunes is a full-featured media player for Android that aims to bring a more featured "desktop" style media manager to the Android platform.  CalcTunes accomplishes this by using libraries, each library being a list of user-selected folders which are scanned for media files.  In addition, CalcTunes will eventually support folder browsing and playlists.

## What formats are supported?
CalcTunes aims to support as many media formats as possible!

CalcTunes is built upon both the built-in Android MediaPlayer as well as the AndLess project's additional codec library.  The Android MediaPlayer supports most popular formats on all Android platforms while the AndLess library provides FLAC, WavPack, APE (Monkey's Audio), and more.

CalcTunes uses the JAudioTagger Java library for media tag reading.  This library will pull song information from a wide variety of media formats and is used to build the library database.

## How do I use it?
The first step is to create a library.  You may create as many libraries as you need.  A library is simply a collection of folders that are scanned into one media database.  If you have several media sources (such as an SD card, phone/tablet internal storage, and network shares), I recommend making one library for each source.

To create a library, click the menu button and select Create Library.  Then, give the library a name.  Finally, click Add Folder to add a folder to the library.  You may add as many folders as you like, but you must have at least one folder.  Finally, select "Done".  You will get a notification that indicates the library scanning progress.  This is searching the selected folders for any media files it can find.  When this is done, you should have a library entry in the Libraries drop-down list.  Select it to load the library.  Finally, select the desired song from the right-hand list and click Play.

If you have a small screen, you may hide the left-side bar with the Show/Hide Sidebar option in the menu.  This is particularly useful for portrait mode.

## How do I get it?
For now, I haven't provided any .apk releases (mainly due to Eclipse signing development apk's with a temporary key), so you will have to build from source.  You will need Eclipse with the Android SDK.  Simply clone the repository into your workspace and build.  The native libraries should be provided pre-built, but if not you can follow the AndLess build documentation with the Android NDK to build them.

## What other projects does CalcTunes utilize?
JAudioTagger ([http://www.jthink.net/jaudiotagger/](http://www.jthink.net/jaudiotagger/)) - A Java audio file tag reading and writing library

AndLess ([http://code.google.com/p/andless/](http://code.google.com/p/andless/)) - An Android media player that includes its own lossless codecs and native library (liblossless).

## What license does CalcTunes use?
GPL (not sure which version to use yet)