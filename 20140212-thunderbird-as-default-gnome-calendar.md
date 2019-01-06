title: Thunderbird as default gnome calendar
link: https://onemoretech.wordpress.com/2014/02/12/thunderbird-as-default-gnome-calendar/
author: phil2nc
description: 
post_id: 6997
created: 2014/02/12 16:49:58
created_gmt: 2014/02/12 21:49:58
comment_status: closed
post_name: thunderbird-as-default-gnome-calendar
status: publish
post_type: post

# Thunderbird as default gnome calendar

**NOTE: This still works, but see update below** Just another nail in Evolution's coffin. Here's how to configure things so [Thunderbird](http://www.mozilla.org/en-US/thunderbird/) (with the [Lightning](http://www.mozilla.org/projects/calendar/lightning/) plugin) can be used as the default calendar app under Gnome.  Mozilla Thunderbird is still my favorite desktop mail client (and, despite what you may have heard to the contrary, is still in [active development](http://www.rumblingedge.com/) by its user community), whereas Evolution is not. Unfortunately the Gnome developers have not provided any obvious way of designating Thunderbird's Lightning calendar as the default in place of Evolution. In order to get Thunderbird in the drop down list in Gnome's Settings... Details... Default Applications... Calendar you need to edit the mozilla-thunderbird.desktop profile under /usr/share/applications by appending some text to the MimeType-message line: 
    
    
    MimeType=message/rfc822;x-scheme-handler/mailto;text/calendar;text/x-vcard;
    

The added text is "text/calendar;text/x-vcard". Once the change is made you need to make Gnome recognize it with the update-desktop-database command, issued **as root**: 
    
    
    update-desktop-database -q
    

Once that's done Thunderbird will show up in the list and can be selected. Update: Added the "as root" qualifier to the instruction to invoke update-desktop-database. Only running it as my user didn't work for me with the latest release of Fedora ("Twenty Three"). As always with Gnome, YMMVFRTRWW ("Your Mileage May Vary From Release to Release Without Warning").

Copyright 2004-2019 Philip Lembo
