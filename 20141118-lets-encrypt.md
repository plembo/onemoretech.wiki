title: Let's Encrypt
link: https://onemoretech.wordpress.com/2014/11/18/lets-encrypt/
author: phil2nc
description: 
post_id: 8839
created: 2014/11/18 16:33:10
created_gmt: 2014/11/18 21:33:10
comment_status: closed
post_name: lets-encrypt
status: publish
post_type: post

# Let's Encrypt

It looks like [a group](https://www.letsencrypt.org/sponsors/) of software publishers and service providers have finally come to their senses and are now backing an effort to stand up a free certificate authority, [Let's Encrypt](https://www.letsencrypt.org/), whose planned launch date will be in the summer of 2015.  From the web site: 

> Let’s Encrypt is a free, automated, and open certificate authority (CA), run for the public’s benefit. Let’s Encrypt is a service provided by the Internet Security Research Group (ISRG). 

The [open source](https://github.com/letsencrypt) (Apache 2.0 License) service, called ACME (for Automated Certificate Management Environment), will use an agent installed on each participating server to install and manage certificates. There's a [Technical Overview](https://www.letsencrypt.org/howitworks/technology/) on the site. They also provide a link to the [full protocol specification](https://github.com/letsencrypt/acme-spec) on Github. From a quick look into the linked git repositories it looks like there are versions of the client written in python, and client and server implementations in node.js and the Heroku cloud platform.

Copyright 2004-2019 Philip Lembo
