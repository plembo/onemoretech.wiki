title: One less nag screen
link: https://onemoretech.wordpress.com/2015/08/14/one-less-nag-screen/
author: phil2nc
description: 
post_id: 10031
created: 2015/08/14 22:14:30
created_gmt: 2015/08/15 02:14:30
comment_status: closed
post_name: one-less-nag-screen
status: publish
post_type: post

# One less nag screen

When logging in with a normal (non-privileged) user an annoying login dialog kept popping up: "Authentication required to set the Network Proxy used for downloading packages"  There are some Red Hat Bugzilla entries for this problem, but none of them are at all helpful. One, in fact, was downright obnoxious. But that latter bug report did at least help me narrow the problem down to a PackageKit driven process connected to the Gnome Software Center, perhaps the most useless feature in Gnome. Whenever a useless piece of software gets annoying, I make it gone. This case was no exception: "yum remove PackageKit". That's all there is to it. Cheers.

Copyright 2004-2019 Philip Lembo
