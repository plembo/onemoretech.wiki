title: Mediatomb broken in fc17
link: https://onemoretech.wordpress.com/2013/03/25/mediatomb-broken-in-fc17/
author: phil2nc
description: 
post_id: 4555
created: 2013/03/25 23:47:48
created_gmt: 2013/03/26 03:47:48
comment_status: closed
post_name: mediatomb-broken-in-fc17
status: publish
post_type: post

# Mediatomb broken in fc17

And [Fedora](http://fedoraproject.org) 18 as well. Specifically the latest package, mediatomb-0.12.1-23. Right now the only option for me was to downgrade to 0.12.1-21, which is just fine.  At home I like to keep my systems up to date with the latest packages, mostly for security reasons but also as a way to discover problems before they occur at work. [Mediatomb](http://sourceforge.net/projects/mediatomb) has been a good, solid performer for me over the years. I've installed this UPnP media server dozens of times over the years. Currently I have it running on a couple of Scientific Linux 6.3 and Fedora 17 x86_64 desktops, and an ARM powered NAS device. A few days ago I let the system update mediatomb to this latest version on the strength of a [security advisory](http://lists.fedoraproject.org/pipermail/package-announce/2013-February/099069.html). Would that I had seen [this thread](http://sourceforge.net/projects/mediatomb/forums/forum/440751/topic/6842624) up on the [Mediatomb Forums](http://sourceforge.net/projects/mediatomb/forums) first. As it was I wasted a few hours this evening trying to figure out why the media player downstairs couldn't play any media served up by the server. Once I'd read the post I went out and downloaded the old 0.12.1-21 rpm from my [favorite updates mirror](http://mirror.umd.edu/fedora/linux/updates/17/x86_64/), removed the new version and then installed the older one. To prevent Fedora from attempting to upgrade I added "exclude=mediatomb" to /etc/yum.conf on my machine. Once the package was installed I restored the old configuration files (/etc/mediatomb.conf and /etc/mediatomb/config.xml) and everything was back to normal.

Copyright 2004-2016 Philip Lembo
