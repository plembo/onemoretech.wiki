title: Have some empathy
link: https://onemoretech.wordpress.com/2014/12/30/have-some-empathy/
author: phil2nc
description: 
post_id: 9126
created: 2014/12/30 20:38:02
created_gmt: 2014/12/31 01:38:02
comment_status: closed
post_name: have-some-empathy
status: publish
post_type: post

# Have some empathy

I decided to give Gnome's [Empath](https://wiki.gnome.org/Apps/Empathy)y messaging client another try during the long break. One thing I learned is that it now supports [SIP](http://infraadvisory.wordpress.com/2012/09/29/adding-sip-to-empathy/).  While the link above talks about how to install SIP support for Empathy on Ubuntu (because, really, Ubuntu _is_ Linux, isn't it?), it's easy enough to get working under Fedora as well. [code lang="bash" gutter="false"] yum install telepathy-rakia [/code] That will install a bunch of depndencies, including sofia-sip. Telepathy is to Empathy as libpurple is to pidgin, it seems, so I'm now in the process of getting familiar with the various Telepathy capabilities that are in Fedora's package repository. I'm also going to try this all in conjunction with a couple of different XMPP servers, including Prosody and ejabberd -- because I'm not comfortable with continuing to put everything in the Openfire basket (although I'm still convinced Openfire is the best XMPP server out there right now). POSTSCRIPT (2015/01/06): With the latest batch of package updates (not to Empathy specifically, but other core libraries), I've been able to get Empathy to connect to my Openfire test servers with their self-signed certs. Empathy now prompts for the user to accept or reject the cert. If accepted, the client completes the connection. pulling in the user's profile and roster.

Copyright 2004-2016 Philip Lembo
