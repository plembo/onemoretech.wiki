title: RouterOS gets an update
link: https://onemoretech.wordpress.com/2015/06/13/routeros-gets-an-update/
author: phil2nc
description: 
post_id: 9804
created: 2015/06/13 14:53:47
created_gmt: 2015/06/13 18:53:47
comment_status: closed
post_name: routeros-gets-an-update
status: publish
post_type: post

# RouterOS gets an update

Did some more testing of the [RouterBoard 750GL](http://routerboard.com/RB750GL) last night and was pleasantly surprise to see an update to [RouterOS](http://wiki.mikrotik.com/wiki/Manual:RouterOS_features) 6.29.1 (I had upgraded to 6.28 shortly after buying the unit). Not bad for a _mostly_ closed source product.  It turns out that Mikrotik is actually quite good about updating RouterOS. A quick perusal of [the Changelog](http://www.mikrotik.com/download) for the MIPS version my device uses revealed that there were 20 updates in 2014, and so far there have been 5 in 2015. That's impressive when compared to the update history of other SOHO equipment vendors. RouterOS is based on [version 3.3.5 of the Linux kernel](http://wiki.mikrotik.com/wiki/Manual:RouterOS_features), but [its complete source is closed](http://www.mikrotik.com/downloadterms.html) and not available for public inspection. They do offer to provide the source of those components, like the kernel, that are under the GPL. While that's damned inconvenient, it is still a far cry from the blatant violations of the GPL we've seen in the past (e.g. Linksys back before it was bought by Cisco). As I've previously written, I think this is unfortunate because it means the code can't be audited by third parties who could verify its integrity -- and could not be forked in the event Mikrotik were ever drop support for it or go out of business.

Copyright 2004-2016 Philip Lembo
