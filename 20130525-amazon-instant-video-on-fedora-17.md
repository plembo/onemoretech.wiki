title: Amazon Instant Video on Fedora 17
link: https://onemoretech.wordpress.com/2013/05/25/amazon-instant-video-on-fedora-17/
author: phil2nc
description: 
post_id: 4845
created: 2013/05/25 04:38:57
created_gmt: 2013/05/25 08:38:57
comment_status: closed
post_name: amazon-instant-video-on-fedora-17
status: publish
post_type: post

# Amazon Instant Video on Fedora 17

There's a trick to making [this](http://www.amazon.com/b?ie=UTF8&node=2676882011) work, of course. But it _does_ work. Too bad the same can't be said for Netflix.  [Amazon](http://www.amazon.com) doesn't advertise that its Video services work on Linux. They certainly don't say how to get it working on Fedora. Most likely that's because they want the freedom to make it incompatible with Linux if they (or their entertainment industry partners) feel the need. They also probably don't want to support yet another O/S. That's understandable. Mark LaDoux's [Amazon Instant Video on Fedora Core 18](http://markladoux.com/2013/01/24/amazon-instant-video-on-fedora-core-18/) basically gives you everything you need to help Amazon stream to a real operating system. Mozilla Firefox 20+ Adoble Shockwave Flash Plugin 11.2 HAL That last one is the piece you won't find in either the official Fedora Project or 3rd party repositories for Fedora 16+ because HAL was deprecated as obsolete from that release forward. Fortunately Mark has included a link to a convenient .zip file with both the 32-bit and 64-bit HAL rpms that shipped with Fedora 15. hal-0.5.14-6.fc15.x86_64.rpm hal-devel-0.5.14-6.fc15.x86_64.rpm hal-filesystem-0.5.14-6.fc15.x86_64.rpm hal-info-20090716-4.fc15.noarch.rpm hal-libs-0.5.14-6.fc15.x86_64.rpm hal-storage-addon-0.5.14-6.fc15.x86_64.rpm Load these using yum to resolve any dependencies (in my case those were ConsoleKit, ConsoleKit-libs and dbus-devel). That's all there is to it. It would be nice if this info were posted some where on Amazon's site where people could find it. But I guess that's too much to ask. Postscript: Given the above config on the system [Hulu Plus](http://www.hulu.com) does work, and _is_ worth it. Props to both Hulu and Amazon (or some who work there) for recognizing the importance of cross platform compatibility -- for now.

Copyright 2004-2019 Philip Lembo
