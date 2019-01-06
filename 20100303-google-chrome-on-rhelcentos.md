title: Google Chrome on RHEL/CentOS
link: https://onemoretech.wordpress.com/2010/03/03/google-chrome-on-rhelcentos/
author: lembobro
description: 
post_id: 183
created: 2010/03/03 21:19:15
created_gmt: 2010/03/03 21:19:15
comment_status: open
post_name: google-chrome-on-rhelcentos
status: publish
post_type: post

# Google Chrome on RHEL/CentOS

Thanks to Chris Staite over at the University of Birmingham for his [chrome-wrapper](http://www.cs.bham.ac.uk/~cxs548/chrome) (link to tar.gz download) rebuild of [Google’s](http://www.google.com) shipping source of [chromium](http://www.chromium.org/Home) (the open source version of the [chrome](http://www.google.com/chrome) browser).

Before running this you need to add at least the `xdg-utils` and `libXcomposite` rpms (I installed via yum).

Just unpack, (resulting directory will be “chrome”) move over under /opt, set ownership/permissions and fire up chrome-wrapper (/opt/chrome/chrome-wrapper). Not only will chromium come up, but a new menu item will appear under Applications… Internet for Chromium.

![chromium](/wp-content/images/chromium-300x268.png)

Copyright 2004-2019 Philip Lembo
