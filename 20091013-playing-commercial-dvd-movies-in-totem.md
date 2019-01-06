title: Playing commercial DVD movies in Totem
link: https://onemoretech.wordpress.com/2009/10/13/playing-commercial-dvd-movies-in-totem/
author: lembobro
description: 
post_id: 230
created: 2009/10/13 00:03:13
created_gmt: 2009/10/13 00:03:13
comment_status: open
post_name: playing-commercial-dvd-movies-in-totem
status: publish
post_type: post

# Playing commercial DVD movies in Totem

Using Linux as my desktop operating system at home gets me involved in many areas I don’t get involved in at work. Playing commercial DVD movies is one of those.

While I’ve [previously written](http://eldapo.lembobrothers.com/2009/09/01/fluendo-and-legal-linux-multimedia/) about my purchase of [Fluendo’s](http://www.fluendo.com/) licensed plugins for gstreamer, I haven’t yet had a chance to try out the DVD player from the same company (a personal budget matter). For now I decided to experiment with the free gstreamer plugins available for Totem.

There’s actually a pretty informative article on this over at the [Solaris Multimedia](http://ips.homeunix.com/) site, where Murray Blakeman [details](http://ips.homeunix.com/?q=node/22) how he got it to work on his favorite O/S.

For me, making it happen on Linux, in particular CentOS 5.3, was a matter of installing the [gstreamer-plugins-ugly](http://dag.wieers.com/packages/gstreamer-plugins-ugly/) (and its dependencies) package from [rpmforge](http://dag.wieers.com/rpm/). The only annoyance with this setup for me was having to load the disk by opening it from the toolbar by selecting `Movie... Open Location... dvd://`. The “Play Disc” option wouldn’t work for me.

![Totem Playing a DVD](/wp-content/images/alien_planet-300x284.png)

(the screenshot is of the opening minutes of the film [Alien Planet](http://dsc.discovery.com/convergence/alienplanet/splash.html), a very cool speculative science piece from [Discovery](http://www.discovery.com) on what kinds of life we might find on an extraterrestrial planet)

Copyright 2004-2019 Philip Lembo
