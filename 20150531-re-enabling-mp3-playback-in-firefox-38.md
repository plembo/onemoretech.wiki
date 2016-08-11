title: Re-enabling mp3 playback in Firefox 38+
link: https://onemoretech.wordpress.com/2015/05/31/re-enabling-mp3-playback-in-firefox-38/
author: phil2nc
description: 
post_id: 9728
created: 2015/05/31 23:41:20
created_gmt: 2015/06/01 03:41:20
comment_status: closed
post_name: re-enabling-mp3-playback-in-firefox-38
status: publish
post_type: post

# Re-enabling mp3 playback in Firefox 38+

Although I've got a [minidlna](https://github.com/azatoth/minidlna) server running on the [FreeBSD](http://www.freebsd.org) storage box upstairs, the disappearance of the DLNA/UPNP plugin for [Gnome Videos](https://wiki.gnome.org/Apps/Videos/) a few versions ago left the web browser as my main way of accessing music there. Come the release of Firefox 38 and that stopped working for mp3 files. Simple fix below.  Never mind _why_ Mozilla chose to disable mp3 playback with [Firefox](http://www.mozilla.com) 38\. It's really irrelevant to me. Just one more reason to look for a replacement. Until then, however, you can restore mp3 playback in Firefox 38 by going into about:config and setting the following two preferences: 
    
    
    media.gstreamer.enabled: true
    media.gstreamer.enable-blacklist: false
    

That first preference has been in Firefox's config for awhile. Not sure about the second. When I finally got in there I found that both were set to true. Setting "media.gstreamer.enable-blacklist" to "false" restored mp3 playback for me. Note that this preference may/will be changed on your next browser upgrade, so be vigilent! Being a licensee of the mp3 codec implemented for gstreamer (by purchasing Fluendo's [OnePlay Codec Pack](http://www.oneplaydirect.com/oneplay/oneplay-codec-pack/)), I think I have a right to use my web browser of choice to access mp3 content.[1] I know that isn't the case for every Linux user, many of whom use the unlicensed implementation in gstreamer-plugins-ugly. Cue the inspirational promotional video, legally shared on [YouTube](https://www.youtube.com): [youtube https://www.youtube.com/watch?v=BTDUDRIEifQ&w=560&h=315] [1] That's not a legal opinion, of course. The Rules of Professional Conduct explicitly state that retired attorney's aren't allowed to give legal opinions.

Copyright 2004-2016 Philip Lembo
