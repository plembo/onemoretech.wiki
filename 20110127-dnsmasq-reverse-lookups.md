title: dnsmasq reverse lookups
link: https://onemoretech.wordpress.com/2011/01/27/dnsmasq-reverse-lookups/
author: lembobro
description: 
post_id: 74
created: 2011/01/27 01:38:39
created_gmt: 2011/01/27 01:38:39
comment_status: open
post_name: dnsmasq-reverse-lookups
status: publish
post_type: post

# dnsmasq reverse lookups

As I [mentioned earlier](http://onemoretech.wordpress.com/2010/07/31/putting-the-dns-321-to-work-as-a-home-server/), I’ve been using [dnsmasq](http://www.thekelleys.org.uk/dnsmasq/doc.html) on the NAS device at home to serve up name resolution for my internal network. With a few spare moments to kill, I decided to see if there was a way to configure it to do reverse lookups.

There is.  
  
One of the nice things about dnsmasq is that it will let you use a simple /etc/hosts type file (or an /etc/hosts alone) as its DNS “database”. While that’s convenient, it does have its limitations. For me the main issue was in not being able to do reverse lookups, something that some security software wants to do for obvious reasons.

To add PTR support, open up dnsmasq.conf and add a record like the following someplace before any DHCP section:

`ptr-address=5.0.0.10.in-addr,arpa,host.example.com`

That’s all there is to it.

Copyright 2004-2016 Philip Lembo
