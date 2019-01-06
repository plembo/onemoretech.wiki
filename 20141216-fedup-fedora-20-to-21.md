title: FedUp Fedora 20 to 21
link: https://onemoretech.wordpress.com/2014/12/16/fedup-fedora-20-to-21/
author: phil2nc
description: 
post_id: 9032
created: 2014/12/16 02:54:47
created_gmt: 2014/12/16 07:54:47
comment_status: closed
post_name: fedup-fedora-20-to-21
status: publish
post_type: post

# FedUp Fedora 20 to 21

The first Fedora.Next release, Fedora 21, is out. Upgrade advice follows.  In a word: backup everything, especially configurations under /etc and each user's $HOME. Pay particular attention to any custom .desktop files you have for 3rd party apps installed to /opt or /usr/local. I found that most of my configs got overwritten or cast aside due to a combination of rpm replacement magic and config schema changes. Also, temporarily hide any third party yum repo files (e.g. you could move them to someplace yum won't read like /etc/yum.repos.d/archive). This will prevent the upgrade failing due to the lack of support for Fedora 21 in those repos. You should check to make sure your favorite apps from any 3rd party repos are actually available in Fedora 21. To upgrade a Fedora 20 system to Fedora 21 (as opposed to doing a fresh install) follow the instructions on the [FedUp](https://fedoraproject.org/wiki/FedUp#How_Can_I_Upgrade_My_System_with_FedUp.3F) page on the [Fedora Project Wiki](https://fedoraproject.org/wiki/Fedora_Project_Wiki). It's no [FreeBSD Handbook](http://www.freebsd.org/doc/en/books/handbook/), but it's the best we've got for now. Be sure to follow the advice there for cleaning up after the upgrade. It will make things run much more smoothly going forward. If you're running the Gnome Shell as your desktop you'll need to re-install most extensions, and find that a few aren't available for Fedora 21 (like Gnome Shell Open Terminal, which allowed you to right-click on the desktop for a terminal).

Copyright 2004-2019 Philip Lembo
