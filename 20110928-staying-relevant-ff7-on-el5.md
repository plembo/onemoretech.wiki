title: Staying relevant: FF7 on EL5
link: https://onemoretech.wordpress.com/2011/09/28/staying-relevant-ff7-on-el5/
author: lembobro
description: 
post_id: 1149
created: 2011/09/28 15:12:19
created_gmt: 2011/09/28 19:12:19
comment_status: closed
post_name: staying-relevant-ff7-on-el5
status: publish
post_type: post

# Staying relevant: FF7 on EL5

Awhile back [I wrote](http://eldapo.lembobrothers.com/2011/08/16/ff-6-for-el6/) about updating to the latest (then 6) [Firefox](http://www.mozilla.org) on Enterprise Linux 6 (in my case, Scientific Linux -- but it would apply to CentOS or Red Hat as well). As of Firefox 7 you can do the same on Enterprise Linux 5.  Back when I did the EL6 upgrade article I tried unsuccessfully to get FF6 to work on EL5. But as of FF7 things look much better. There are some plugins that won't work. You'll get an ELF library mismatch error for nppdf.so, the Adobe Reader plugin, for example. You can (and probably should) still configure Firefox so that it will open .pdf documents using the Adobe Reader fat client rather than the plugin. Builds for all platforms are still found [here](http://releases.mozilla.org/pub/mozilla.org/firefox/releases/). I used the tree labelled "7.0" rather than "latest". Call me a wimp, but the being on the bleeding edge got old for me a long time ago. To install just `tar -xjf firefox-7.0.tar.bz2` and move the resulting firefox folder to /opt. I finish up by making a symlink from the 64-bit plugins directory into my new firefox folder: `ln -s /usr/lib64/mozilla/plugins /opt/firefox/plugins` The last step is to reconfigure the Web Browser in my Preferred Applications to Custom, setting out the following in the Command window: `/opt/firefox/firefox %s` ![](http://eldapo.lembobrothers.com/wp-content/uploads/2011/09/prefapp-moz-firefox.png) Postscript: The only major issue I've found so far running FF7 on EL5 is with the 64-bit Adobe Flash plugin. Basically it hangs up the browser on some sites to the point that the process has to be killed. That's disappointing, but a good reminder of just how awful Flash is and a continuing incentive to rid the world of it.

Copyright 2004-2016 Philip Lembo
