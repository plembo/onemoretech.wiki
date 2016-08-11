title: more monitoring tools
link: https://onemoretech.wordpress.com/2013/12/30/more-monitoring-tools/
author: phil2nc
description: 
post_id: 6861
created: 2013/12/30 12:30:43
created_gmt: 2013/12/30 17:30:43
comment_status: closed
post_name: more-monitoring-tools
status: publish
post_type: post

# more monitoring tools

Three more vacation days left and I'm here at home trying out different monitoring tools as a way to relax. Yeah, I'm hopeless.  Struggled with [cacti](http://www.cacti.net/) and [ntop](http://www.ntop.org/) for too many hours. My efforts with cacti paid off nicely, I'm now monitoring a number of Linux hosts in the house with it. Going to add the [Percona templates and scripts](http://www.percona.com/doc/percona-monitoring-plugins/1.0/cacti/) for Apache and MySQL next. Not sure what the deal is with ntop, but so far no joy in trying to connect over http -- either from localhost or remotely. Oh well. Here's a short list of some other interesting utilities I'm playing around with today: [iptraf-ng](http://iptraf.seul.org/) does local host network traffic monitoring in an ncurses interface, which isn't as pretty via PuTTY as it is on a real terminal (for example an ssh console on Linux). [iftop](http://www.ex-parrot.com/pdw/iftop/) uses a plain-vanilla monochrome display like top that shows network rather than process usage. [htop](http://htop.sourceforge.net/) is a nice, colorful ncurses version of top, that's actually easier on the yes than its progenitor. [monitorix](http://www.monitorix.org/) is a standalone monitoring service that right out of the box graphs a larger set of system statistics than cacti, including Apache, MySQL and named. To my eye the graphs are artistically drawn and attractive to look at.

Copyright 2004-2016 Philip Lembo
