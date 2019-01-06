title: s3 for home storage
link: https://onemoretech.wordpress.com/2014/04/03/s3-for-home-storage/
author: phil2nc
description: 
post_id: 7264
created: 2014/04/03 11:08:14
created_gmt: 2014/04/03 15:08:14
comment_status: closed
post_name: s3-for-home-storage
status: publish
post_type: post

# s3 for home storage

I am currently storing 9 GB of family photo images on [S3](http://aws.amazon.com/s3/). Total cost per month? $ 0.26 So why would I use one of those 3rd party backup services?  And yes, before you ask, there are ways to script file uploads, even on Windows. In fact Amazon supports their own take on rsync for that (the open source [AWS Cli](http://aws.amazon.com/cli/), that can be installed with an .msi for Windows or with python pip on Linux). But Windows being as unreliable as it is, and the availability of a given Windows machine being unpredictable, what I actually do is backup to S3 from my home Linux server. I'm currently experimenting with a few different tools to get the bits off the Windows machines and onto the server, including [Bittorrent Sync](http://www.bittorrent.com/sync). The main problem there is that scheduled backups aren’t an option. What really is needed is a solution that starts backing up when the machine starts and keeps it up until someone does a forced shutdown. So far Bittorrent seems to be able to handle that, but sync solutions on Windows scare me for everything that can go wrong. There's also the question of using encryption for documents I want to keep safe but also private. I wouldn't use that for family photos, but definitely would need to for scanned copies of tax returns. Thanks to the fact that I'm funneling everything through a Linux box, there are a lot of options for that (Amazon's unified AWS [sync tool](http://docs.aws.amazon.com/cli/latest/reference/s3/sync.html) doesn't support client-side encryption, but the open source third party [s3cmd](http://s3tools.org/s3cmd) does).

Copyright 2004-2019 Philip Lembo
