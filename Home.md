Welcome to the kalenji-gps-watch-reader wiki!

This tool allows to import data from some running watches.

It creates GPX, TCX and Fitlog files that should be usable with any software supporting those file formats.

The GPX files produced have been tested in:
  * [pytrainer] (https://sourceforge.net/apps/trac/pytrainer)
  * [SportsTracker] (http://www.saring.de/sportstracker)
  * [Turtle Sport] (http://turtlesport.sourceforge.net)
  * [Endomondo] (https://www.endomondo.com/)
  * [Runkeeper] (https://runkeeper.com/)

**Main functionalities are:**
 * import data from watch or from GPX files
 * export data to GPX, TCX, Fitlog, KML, HTML, JPG ...
 * automatically fix elevation information using Google Elevation API
 * upload route from your computer to the watch
 * replay your session in 3D in Google Earth
 * support for Linux and Windows

----

**Watches known to be supported are:**
 * W Kalenji 300 GPS
 * CW Kalenji 700 GPS
 * GPS On Move 500
 * GPS On Move 700
 * CW Kalenji 500 SD
 * Keymaze 500
 * Keymaze 500 Hiking
 * Keymaze 700
 * Keymaze 700 Trail
 * Pyle PGSPW1 (but feedback would be appreciated)
 * GPS On Move 100
 * GPS On Move 200
 * GPS On Move 510
 * GPS On Move 710

**Watches that should be supported but for which feedback would be appreciated:**
 * CW Kalenji 500 Play SD
 * W Kalenji 500 SD
 * GPS On Move 510 / 710 under Windows

If the information above is not correct or if you have a watch that is missing from the list, please contact me so that I can update it.

You have another device and would like to have it supported ? If you are ready to spend some time to provide me samples of USB dumps from imports done on windows, please contact me (if you don't know how to do the dumps, I'll explain you).  

----

Special thanks to:
 * **Alexandre Delanoë** for the support of "**Kalenji 500 SD**" watches
 * **Paolo Abeni** for his multiple contributions
 * **Amílcar Guerra** for the support of "**Keymaze**" watches
 * **Christophe Jalady** for the support of "**OnMove 510 and 710**" watches and his multiple contributions to improve GoogleMap output
 * **Miguel Dias Costa** for the support of "**OnMove 100**" watches
 * **Jean Lasson** for the support of "**OnMove 200**" watches

**Some help would also be appreciated** to build the software on Mac OS.

A functionality is missing ? You found a bug ? Please go in issues and open one. 