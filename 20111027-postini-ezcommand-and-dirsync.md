title: Postini ezcommand and dirsync
link: https://onemoretech.wordpress.com/2011/10/27/postini-ezcommand-and-dirsync/
author: lembobro
description: 
post_id: 1418
created: 2011/10/27 23:35:56
created_gmt: 2011/10/28 03:35:56
comment_status: closed
post_name: postini-ezcommand-and-dirsync
status: publish
post_type: post

# Postini ezcommand and dirsync

In addition to the standard web-based interface, administrators can operate Google's [Postini](http://www.google.com/postini/email.html#utm_campaign=en&utm_source=en-ha-na-us-bk&utm_medium=ha&utm_term=postini) "message security" service using [postini-ezcommand shell](http://code.google.com/p/postini-ezcommand-shell/), a command line utility written in perl.  The `ezcommand.pl` script comes with a short README.txt and related PSTNCrossAuth.pm module. A [E-mail Security Batch Reference Guide](http://www.postini.com/webdocs/batch/reference) contains detailed documentation on how to use batch processing to manage Postini accounts (a .pdf version can be downloaded [here](http://www.postini.com/webdocs/batch/reference/batch_reference.pdf)). Basically this remote version of Postini's ezcommand scripting environment lets you use the following command types: adduser, modifyuser, deleteuser, addalias, deletealias, suspenduser. Now if you have an enterprise LDAP directory service that has been established as the "primary source of truth" for your IT systems, you may be able to avoid using ezcommand, at least on a regular basis. That's because Postini also offers their free [Directory Sync](http://www.postini.com/dir_sync/) to let you synchronize changes on your directory with your org setup on Postini. Directory Sync looks like it is very flexible, allowing for especially granular configuration. For example, you can use exact, substring and regex matches on LDAP searches to include or exclude users. See the [video training](http://www.postini.com/webdocs/training/en/dss_admin_tasks/dss_admin_tasks.html) for more.

Copyright 2004-2016 Philip Lembo
