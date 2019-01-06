title: OTN downloads using wget
link: https://onemoretech.wordpress.com/2010/02/09/otn-downloads-using-wget/
author: lembobro
description: 
post_id: 194
created: 2010/02/09 18:36:19
created_gmt: 2010/02/09 18:36:19
comment_status: open
post_name: otn-downloads-using-wget
status: publish
post_type: post

# OTN downloads using wget

Already posted on how to [download patches](http://eldapo.lembobrothers.com/2010/02/04/use-wget-to-download-oracle-patches-directly-to-the-server/) from Oracle support.

This is a variation on that theme for those of us who have been in this business longer than 3 minutes and are looking for more efficient ways to do things.

[OTN](http://www.oracle.com/technology/index.html) (Oracle Technology Network) has a pretty, if not always easy to navigate, browser interface for downloading apps. The problem is that most of us real admins don’t install and run enterprise software on a browser-equipped desktop. We prefer to run stuff on headless servers, without the overhead of a graphical user environment.

The key to downloading from OTN using wget is to get the session cookie from a desktop browser session and load that into your wget command on the server.

One way to do this is to get the [Export Cookies](https://addons.mozilla.org/en-US/firefox/addon/8154) plugin for Firefox and use it to export your desktop session cookie to a standard cookies.txt file on the server. Then all you do is the following command:

`wget --load-cookies=[cookie file path] [download path]`

For example:

`wget --load-cookies=/tmp/cookies.txt  
http://download.oracle.com/otn/linux/ias/  
101401 /as_linux_x86_mrca_101401_disk1.cpio`

Copyright 2004-2019 Philip Lembo
