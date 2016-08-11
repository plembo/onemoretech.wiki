title: OpenDJ Tools on Windows
link: https://onemoretech.wordpress.com/2012/10/22/opendj-tools-on-windows/
author: phil2nc
description: 
post_id: 3580
created: 2012/10/22 17:28:18
created_gmt: 2012/10/22 21:28:18
comment_status: closed
post_name: opendj-tools-on-windows
status: publish
post_type: post

# OpenDJ Tools on Windows

After failing to get the tools in the [OpenDJ](http://opendj.forgerock.org) SDK to work on Windows, I decided to try just unzipping the latest server distribution (2.5.0-Xpress1) and trying my luck with it. Turns out it worked right out of the box.  I still haven't figured out what's wrong with the SDK snapshot, but to get the same functionality out of an unzipped copy of the Xpress1 server distro all I had to do was a "set PATH=c:\apps\opendj\tools\bat;%PATH%" and it just worked (that being the path to where I unzipped the distro). No running setup necessary (or desired). So far everything seems to work as it should, although I haven't tried anything fancy like dsconfig (well, I _did_ try the control-panel applet -- and THAT worked too -- at least connecting to a 2.5.0 server, it wouldn't let me connect to a 2.4.5 instance).

Copyright 2004-2016 Philip Lembo
