title: Chromium on Fedora 20
link: https://onemoretech.wordpress.com/2014/08/05/chromium-on-fedora-20/
author: phil2nc
description: 
post_id: 8104
created: 2014/08/05 14:06:56
created_gmt: 2014/08/05 18:06:56
comment_status: closed
post_name: chromium-on-fedora-20
status: publish
post_type: post

# Chromium on Fedora 20

Just installed the latest stable Chromium package for Fedora 20 from the [russianfedora-tested repo](http://copr.fedoraproject.org/coprs/churchyard/chromium-russianfedora-tested/) found at [Fedora COPR](http://copr.fedoraproject.org/).

I had actually been running Chromium 34 from the same repo for Fedora 19 but wanted to see if an issue I was having on Chromium 36 for Windows was a regression. In fact it was. While Chromium 34 on Linux worked perfectly, Chromium 35 failed spectacularly.

[The problem had to do with the browser's requesting and obtaining access to the system webcam and mic. Versions of Chromium and Firefox on both Linux and Windows prior to v35 worked just fine, later versions failed miserably. So much for the WebRTC revolution!]

On a related note, here is an updated link to Woolyss's [Chromium for Windows Downloads](http://chromium.woolyss.com/download/) (that now include nightly 64-bit builds).

Copyright 2004-2016 Philip Lembo
