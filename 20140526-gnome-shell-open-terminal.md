title: Gnome Shell Open Terminal
link: https://onemoretech.wordpress.com/2014/05/26/gnome-shell-open-terminal/
author: phil2nc
description: 
post_id: 7698
created: 2014/05/26 14:39:03
created_gmt: 2014/05/26 18:39:03
comment_status: closed
post_name: gnome-shell-open-terminal
status: publish
post_type: post

# Gnome Shell Open Terminal

Finally! A Gnome Shell extension that gives me back the "right-click for terminal" behavior even when the desktop isn't being controlled by Nautilus: [Gnome Shell Open Terminal](https://extensions.gnome.org/extension/721/gnome-shell-open-terminal/).  Right-clicking on the desktop for a terminal is probably my single most common move in Unix graphical environments. I've been doing it for almost 20 years now, since first running Red Hat Linux with TWM in 1995. Since the advent of Gnome Shell on Red Hat products (including Fedora) this functionality doesn't exist in the default install. To restore it on RH distros now requires installation of the nautilus-open-terminal package using gconf-editor to change the value of /apps/nautilus-open-terminal/desktop_opens_home_dir to true (by checking the box). What Gnome Shell Open Terminal does is give you the same behavior without having to rely on Nautilus controlling the desktop. For many installations this shell extension will be all many will need or want. Every distribution that ships Gnome Shell should consider including this extension as part of their default configuration.

Copyright 2004-2016 Philip Lembo
