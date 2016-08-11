title: User PATH issue in Fedora 20
link: https://onemoretech.wordpress.com/2014/05/27/user-path-issue-in-fedora-20/
author: phil2nc
description: 
post_id: 7705
created: 2014/05/27 14:00:46
created_gmt: 2014/05/27 18:00:46
comment_status: closed
post_name: user-path-issue-in-fedora-20
status: publish
post_type: post

# User PATH issue in Fedora 20

In Fedora 20 the system doesn't seem to be reading the user's .bash_profile, resulting in a truncated PATH value (it's missing ~/bin and ~.local/bin). Thanks to the CentOS 7 team for [uncovering this bug](http://seven.centos.org/2014/04/path-inconsistency-in-el7/) in RHEL 7RC.  I guess we should be thankful to the RHEL 7 team for helping us keep our bash environment skills sharp. The fix given in the [CentOS 7 Blog](http://seven.centos.org) is to append the following to each user's .bashrc: 
    
    
    #!/bin/bash
    . . .
    # Fix broken nautilus-open-terminal
    if ! echo ${PATH} | /bin/grep -q $HOME/bin ; then
    PATH=$PATH:$HOME/.local/bin:$HOME/bin
    export PATH
    fi
    

Really looking forward to the general release of CentOS 7, which will be replacing Fedora 19 on my servers at home. Still not sure what will happen on the desktops (I am interested in seeing what [Fedora Next](https://fedoraproject.org/wiki/Fedora.next) comes up with). I have (objectively) fond memories of running CentOS on my home workstations and servers before deep-diving into Scientific Linux for awhile. Although the Fedora development cycle is too aggressive for server deployments, I'm still glad I went through the exercise of using Fedora 17 and 19 to get familiar with all the new features (like systemd) that RHEL 7 and downstream CentOS will soon be introducing. Still, it will be nice to get back to something a bit more stable on the back end.

Copyright 2004-2016 Philip Lembo
