title: Things not to do on Openfire
link: https://onemoretech.wordpress.com/2013/12/11/things-not-to-do-on-openfire/
author: phil2nc
description: 
post_id: 6770
created: 2013/12/11 09:27:36
created_gmt: 2013/12/11 14:27:36
comment_status: closed
post_name: things-not-to-do-on-openfire
status: publish
post_type: post

# Things not to do on Openfire

This will be a continuing list of things NOT to do while managing [Openfire](http://www.igniterealtime.org/projects/openfire/index.jsp).  Thing number: 1\. While running with a Hazelcast cluster, do not ever flush the Client Session Info Cache on one or more (or all) of your server nodes, no matter how badly the gui shows it is overflowing. The cluster will lose its mind and you'll then need to do a hard recycle of Openfire on all nodes.

Copyright 2004-2016 Philip Lembo
