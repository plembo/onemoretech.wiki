title: 64-bit Real Player on Ubuntu
link: https://onemoretech.wordpress.com/2008/12/30/64-bit-real-player-on-ubuntu/
author: lembobro
description: 
post_id: 412
created: 2008/12/30 14:48:00
created_gmt: 2008/12/30 14:48:00
comment_status: open
post_name: 64-bit-real-player-on-ubuntu
status: publish
post_type: post

# 64-bit Real Player on Ubuntu

Yes, it’s finally [here](http://forms.helixcommunity.org/helix/builds/?category=realplay-current) (these are nightly builds, still considered “experimental”).

Requires compatibility libraries to run, specifically `libstdc++5`. For Ubuntu do an `apt-get install libstdc++5` (for more, see [this](http://ubuntuforums.org/showthread.php?t=756509) post on the forum). Screenshot follows:

![](/wp-content/images/real64-294x300.jpg)

Preliminary testing results: The plugin still fails the BBC and C-SPAN “acid tests” (you know, actually being able to access content), but I’ll be watching this closely to see how things develop. The moral of this story is, don’t give up that alternate 32-bit Firefox install yet! Mine still lives in /opt/firefox32 and is configured as a custom browser for everyday use.

Copyright 2004-2016 Philip Lembo
