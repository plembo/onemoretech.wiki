title: wine notes: wine web browser
link: https://onemoretech.wordpress.com/2008/01/01/wine-notes-wine-web-browser/
author: lembobro
description: 
post_id: 584
created: 2008/01/01 05:43:26
created_gmt: 2008/01/01 05:43:26
comment_status: open
post_name: wine-notes-wine-web-browser
status: publish
post_type: post

# wine notes: wine web browser

Couldn’t get [wine’s](http://winehq.org) “built-in” web browsing utility, `iexplore.exe`, to work and it really bugged me. So I went up to the [Wine-Wiki](http://wine-wiki.org/index.php/Main_Page) (not the [Official Wine Wiki](http://wiki.winehq.org/)) and found [this page](http://wine-wiki.org/index.php/Wine_Web_Browser) that explains how to do a manual install of the requisite `gecko` libraries.

Basically you have to download `wine_gecko` from [here](http://source.winehq.org/winegecko.php), run `cabextract` against it and then move the whole folder over to `~/.wine/Program Files`. Then you add a new string value to `HKCU/Software/Wine/MSHTML` named “GeckoPath” with a value of “C:Program Fileswine_gecko” using `regedit`. Because the interface is still rough (it’s doesn’t provide a navigation bar or even an address window — no working controls at all), it’s recommended that you invoke it with the command `iexplore.exe http://[website address]` (e.g. `iexplore.exe http://google.com`).

Copyright 2004-2019 Philip Lembo
