title: An openfire cluster
link: https://onemoretech.wordpress.com/2013/09/18/an-openfire-cluster/
author: phil2nc
description: 
post_id: 6358
created: 2013/09/18 17:22:02
created_gmt: 2013/09/18 21:22:02
comment_status: closed
post_name: an-openfire-cluster
status: publish
post_type: post

# An openfire cluster

Researching what it's going to take to convert a test [Openfire](http://www.igniterealtime.org/projects/openfire/) instance into a 2 node cluster. Yeah, scary.  Step by step instructions from Vincent Paca (a guy who knows what he's doing) for how to get this going on the Amazon cloud, [Openfire+Hazelcast on Amazon EC2](http://vincentpaca.github.io/2013/05/23/openfire-plus-hazelcast-clustering-on-amazon-ec2/#!). The active ingredients are: 1\. A common database. 2\. A pair of Openfire servers. 3\. The [Hazelcast Plugin](http://www.igniterealtime.org/projects/openfire/plugins/hazelcast/readme.html) for Openfire. This last is based on the open source [Hazelcast Community Edition](http://www.hazelcast.org/products-community.jsp) code base.

Copyright 2004-2016 Philip Lembo
