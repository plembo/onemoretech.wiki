title: OpenIG is the way to go
link: https://onemoretech.wordpress.com/2015/06/12/openig-is-the-way-to-go/
author: phil2nc
description: 
post_id: 9799
created: 2015/06/12 18:00:09
created_gmt: 2015/06/12 22:00:09
comment_status: closed
post_name: openig-is-the-way-to-go
status: publish
post_type: post

# OpenIG is the way to go

My colleague, Greg Cranz, repeated this point this morning. [OpenIG](http://openig.forgerock.org) is [ForgeRock's](http://forgerock.com) answer to the "web agents will only take you so far, assuming you want to go there" conundrum many of us in identity management have struggled with over the years. More follows.  OpenIG, or "Open Identity Gateway", was originally introduced to the world by ForgeRock in 2011. At the time a lot of us had been in a decades long struggle with various flavors of web agent for SSO products like SiteMinder, and later, ForgeRock's own OpenAM. The basic problem was simple. A web agent is basically a plugin for a web server (e.g. Apache's HTTP Server) that allows identity system policies to be applied at the point where web content is being published to users. The problem has always been that general purpose web servers are not designed for this, and that has caused suffering to many sysadmins along the way. OpenIG is different. It's a purpose-built reverse proxy that was designed from the ground up to work with identity service providers while publishing web content to users. In most cases OpenIG will run on your application servers (e.g. Apache Tomcat) just like any other Java web service. In addition to flat files, SQL databases and OpenAM, the OpenIG server can be configured to as SAML v2 service provider or an OAuth v2 resource server or client. This makes it much more flexible than any "web agent" I can think of, and positions it as a kind of "Swiss Army Knife" for identity service managers. On June 23, ForgeRock is giving a webinar on OpenIG appropriately entitled, "[OpenIG: Your Swiss Army Knife](http://info.forgerock.com/T9kPd0G07000TUz10T4ixR0). References: [Guide to OpenIG 3.1.0](http://docs.forgerock.org/en/openig/3.1.0/gateway-guide/index/index.html) [A Contemplation of OpenIG: Deep Thoughts](https://vimeo.com/113350685) (video)

Copyright 2004-2019 Philip Lembo
