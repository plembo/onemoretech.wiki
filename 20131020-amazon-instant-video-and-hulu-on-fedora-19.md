title: Amazon Instant Video and Hulu on Fedora 19
link: https://onemoretech.wordpress.com/2013/10/20/amazon-instant-video-and-hulu-on-fedora-19/
author: phil2nc
description: 
post_id: 6541
created: 2013/10/20 00:43:56
created_gmt: 2013/10/20 04:43:56
comment_status: closed
post_name: amazon-instant-video-and-hulu-on-fedora-19
status: publish
post_type: post

# Amazon Instant Video and Hulu on Fedora 19

A working procedure [here](http://thinkingconcurrently.com/blog/2013/07/17/fedora-19-amazon-instant-video/) for playing Amazon Instant Video and Hulu on Fedora 19.  In a previous post on this subject for Fedora 17 I laid out what was needed at that time. The requirements have not changed much: (a) latest Firefox; (b) latest flash-plugin; and (c) the now deprecated hal libraries. The "fakehal" rpms cited in the above [Thinking Concurrently](http://thinkingconcurrently.com/blog) blog post have replaced the old Fedora 15 packages that I'd used on Fedora 17. I've also taken to using Adobe's repo for the Linux flash-plugin rpm package. So currently I have: Fedora 24 (from Fedora 19 base repository) [flash-plugin](http://fedoraproject.org/wiki/Flash) (11.2.202.310) fakehal-0.5.14-7.fc19 fakehal-libs-0.5.14-7.fc19 A couple of important notes: after updating your software be sure to delete the .adobe directory before trying to access Amazon videos or Hulu. Also make sure that all firefox processes are dead, otherwise the plugin update won't take. It is possible you may have to blow away your Firefox profile (.mozilla/firefox) to force the new configuration (and software updates) to be recognized.

Copyright 2004-2016 Philip Lembo
