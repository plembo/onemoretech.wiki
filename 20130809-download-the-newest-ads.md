title: Download the newest ADS
link: https://onemoretech.wordpress.com/2013/08/09/download-the-newest-ads/
author: phil2nc
description: 
post_id: 6243
created: 2013/08/09 10:00:55
created_gmt: 2013/08/09 14:00:55
comment_status: closed
post_name: download-the-newest-ads
status: publish
post_type: post

# Download the newest ADS

[Apache Directory Studio](http://directory.apache.org/studio/) was misbehaving under the latest OpenJDK on Fedora 19. So I decided to do something about it.  Basically "something" consisted of downloaded the newest version (labeled 2.0.0-M8) to see if that worked better. It did. I had been running something older, but once I overwrote it with 2.0.0.v20130628 all is well again (including the apparent squashing of the bug that caused ADS to fail to close prior connections in the same session). I'd like to post a snipped from the latest Release Notes here, but unfortunately those packaged with the installer are woefully out of date and the project has seen fit not to publish an up to date document anywhere else. Really?

Copyright 2004-2019 Philip Lembo
