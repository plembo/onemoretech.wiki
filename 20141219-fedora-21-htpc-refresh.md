title: Fedora 21 HTPC Refresh
link: https://onemoretech.wordpress.com/2014/12/19/fedora-21-htpc-refresh/
author: phil2nc
description: 
post_id: 9090
created: 2014/12/19 21:27:49
created_gmt: 2014/12/20 02:27:49
comment_status: closed
post_name: fedora-21-htpc-refresh
status: publish
post_type: post

# Fedora 21 HTPC Refresh

This is a follow-up to my [A Fedora 20 HTPC Reboot](http://onemoretech.wordpress.com/2014/05/26/a-fedora-20-htpc-reboot/), except it's about... a Fedora 21 HTPC.  The basics are pretty much the same as on Fedora 20, except for a change in the name of the [Postinstaller](http://sourceforge.net/projects/postinstaller) HAL package needed for watching Amazon Instant Video. For Fedora 21 it's: [libhal1-flash-0.2.0rc1-2.fc21.x86_64.rpm](http://sourceforge.net/projects/postinstaller/files/fedora/releases/21/x86_64/libhal1-flash-0.2.0rc1-2.fc21.x86_64.rpm) The Fedora 20 package will actually work, but to avoid having something (or someone) remove it by mistake it's probably a good idea to use the fc21 version. The recent addition of HTML5/EME support by Netflix makes confguring for that service a lot cleaner. Basically you need to follow the directions in [this post](http://onemoretech.wordpress.com/2014/09/20/netflix-on-linux-again/) and install Google Chrome (not Chromium) with the User Agent Switcher extension. With the correct agent configuration you'll be able to view Netflix video without any further ado.

Copyright 2004-2016 Philip Lembo
