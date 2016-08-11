title: Do not try this at home. Or work.
link: https://onemoretech.wordpress.com/2014/10/22/do-not-try-this-at-home-or-work/
author: phil2nc
description: 
post_id: 8733
created: 2014/10/22 16:55:26
created_gmt: 2014/10/22 20:55:26
comment_status: closed
post_name: do-not-try-this-at-home-or-work
status: publish
post_type: post

# Do not try this at home. Or work.

Some time ago a colleague asked me for help getting python 3 on an old RHEL 5 box. That box now runs RHEL 6. If you're curious as to why, read on.  In short, I screwed up. What my friend asked for was to have python 3 _available_ on his server. What I heard was, "We need to replace python 2 with python 3." "No problem", I thought. I'll just use the [IUS Community repo](http://iuscommunity.org) to do a "yum replace python" and he'll be up and running in a snap. As a long time Red Hat Enterprise guy I should have known better. See, python 2 is a core part of the RHEL operating system. As fundamental as bash. Maybe even more fundamental. You really don't want to mess with it. Ever. Of course my little operation completely hosed the server, requiring that it be rebuilt from a fresh image. We decided we might as well ramp up to RHEL 6 while we were at it, which resulted in many hours spent porting stuff (mostly perl scripts) that really should have worked without modification. Oh yeah, and reconstructing really long crontabs that scheduled a ton of critical batch jobs. All of those backups I had in place over a decade of running those jobs suddenly went from evidence of paranoid fears on my part to proof of my infinite wisdom (the one file I failed to back up was the crontab of the user that ran most of those jobs -- not a mistake I'll ever make again). All of which is an important reminder that no matter how smart we think we are, it's sometimes not smart enough. NOTE: For python 3 support my friend ended up just downloading the latest tarball and installing to /usr/local. Sometimes the simplest solution is really the best one after all.

Copyright 2004-2016 Philip Lembo
