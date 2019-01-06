title: 64-bit Java Plugin for Firefox from Sun
link: https://onemoretech.wordpress.com/2008/12/30/64-bit-java-plugin-for-firefox-from-sun/
author: lembobro
description: 
post_id: 414
created: 2008/12/30 14:24:01
created_gmt: 2008/12/30 14:24:01
comment_status: open
post_name: 64-bit-java-plugin-for-firefox-from-sun
status: publish
post_type: post

# 64-bit Java Plugin for Firefox from Sun

Just started testing [this](https://jdk6.dev.java.net/6uNea.html) on x86_64 [Ubuntu](http://www.ubuntu.com) 8.10 (Intrepid). The release I’m working with is jre-6u12_b03 (22 Dec 2008). The archive name is `jre-6u12-ea-bin-b03-linux-amd64-22_dec_2008.bin`. The direct download link is [here](http://www.java.net/download/jdk6/6u12/promoted/b03/binaries/jre-6u12-ea-bin-b03-linux-amd64-22_dec_2008.bin) (for now!).

The new plugin file is now called `libnpjp2.so`. It is now located under `$JRE_HOME/lib/amd64`. On my system that would be `/usr/java/jre1.6.0_12_amd64/lib/amd64/libnpjp2.so`. The actual archive unwinds with the directory name `jre1.6.0_12`.

Installation is as simple as symlinking from that file to where ever your system reads 64-bit browser plugins. On Ubuntu 8.x this would normally be `/usr/lib64/firefox-addons/plugins`.

[Here’s](http://forums.java.net/jive/forum.jspa?forumID=77) the main forum thread.

After installing was able to watch ol’ Duke do his little dance by going to the [plugin test page](http://www.java.com/en/download/help/testvm.xml?ff3).

Although I’d really love to use the packaged versions of Java available for my distribution, these are unfortunately too inflexible, and eccentric, for my purposes, just as they are over on [Red Hat](http://www.redhat.com) ([jpackage](http://www.jpackage.org))– especially given that I still need to switch easily from 64 to 32 bit for some applications. Of course, no distro is perfect. Although there’s always time for someone to prove me wrong on that…

Initial Test Results: Passes on most counts. Still fails to properly run [Runescape](http://www.runescape.com), and as a result that site now becomes the new gold standard for compatibility.

Copyright 2004-2019 Philip Lembo
