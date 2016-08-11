title: jpwsafe to the rescue
link: https://onemoretech.wordpress.com/2014/12/16/jpwsafe-to-the-rescue/
author: phil2nc
description: 
post_id: 9049
created: 2014/12/16 15:44:10
created_gmt: 2014/12/16 20:44:10
comment_status: closed
post_name: jpwsafe-to-the-rescue
status: publish
post_type: post

# jpwsafe to the rescue

One of the apps that didn't survive my recent upgrade to Fedora 21 [Password Safe](http://pwsafe.org) (the original pwsafe). Fortunately there's a fork written in java called [Java PasswordSafe](http://sourceforge.net/projects/jpwsafe/) (jpwsafe) that's a terrific cross-platform substitute. NOTE: The latest Beta of the GTK3 version of Password Safe for Linux [now installs on Fedora 21](https://onemoretech.wordpress.com/2015/02/19/pwsafe-0-95-1beta-3-for-fedora-21-linux/).  Password Safe is the approved password management app here at Casa Lembo. I also use it at work. Originally released for Windows, versions for Linux have been in Beta since 2010. The 0.91BETA-2 version of Password Safe for Linux worked fine under Fedora 20, but under 21 it segfaults. This has been a [known issue](http://sourceforge.net/p/passwordsafe/bugs/1216/) for awhile. Just in case, I tried 0.94BETA-3 with the same disappointing results. As noted above the jpwsafe fork of pwsafe works on Fedora 21. I successfully ran it with OpenJDK 1.8 installed on my Fedora workstation after unarchiving the x86_64 bundle for Linux to /opt/jpwsafe and running pwsafe.sh to start. To get it back on my Application menu, I created a jpwsafe.desktop file under /usr/share/applications like this (after symlinking pwsafe.sh to /usr/share/bin/pwsafe): [code lang="bash" gutter="false"] [Desktop Entry] Name=Password Safe Comment=Store and retrieve passwords securely Exec=pwsafe Type=Application Icon=/opt/jpwsafe/jpwsafe_48.xpm Terminal=false StartupNotify=false Categories=Utility;Accessories;Security [/code] Although the package could use a little polish (it lacks icons for folders and items, and has some "window framing" issues), it appears to be completely functional and compatible with data files created using the Windows version. That's a big plus for those of us who want to keep ahead of the pack but also carry on with our day to day work without too much inconvenience.

Copyright 2004-2016 Philip Lembo
