title: Firefox says Hello
link: https://onemoretech.wordpress.com/2014/12/02/firefox-says-hello/
author: phil2nc
description: 
post_id: 8969
created: 2014/12/02 10:46:47
created_gmt: 2014/12/02 15:46:47
comment_status: closed
post_name: firefox-says-hello
status: publish
post_type: post

# Firefox says Hello

[Firefox Hello](http://blog.mozilla.org/futurereleases/2014/10/16/test-the-new-firefox-hello-webrtc-feature-in-firefox-beta/) is a new feature in the just-released [Firefox 34](https://www.mozilla.org/en-US/firefox/34.0.5/releasenotes/) that enables peer-to-peer voice and video using a [WebRTC](http://www.webrtc.org/) client built into the browser.  You're supposed to access the Hello panel by clicking on a smiley-face icon [that can be added](https://support.mozilla.org/en-US/kb/where-firefox-hello-button) to the Menu by selecting Customize and then dragging the icon from the Additional Tools palette to the Menu. But my experience was that the icon was missing from the Additional Tools palette after I updated to Firefox 34. Following [this post](http://www.reddit.com/r/firefox/comments/2jzbgx/firefox_hello_not_availablemissing/) on [Reddit](http://www.reddit.com), I went into about:config and set "loop.throttled" to "false" (this setting carried over from the Firefox Betas with the Hello feature and is the subject of an apparently intentional ["bug"](https://bugzilla.mozilla.org/show_bug.cgi?id=1083525) caused by Mozilla's effort to reduce the load on its servers). After doing that I was able to see the Hello smiley-face icon in the Additional Tools palette and drag it over to the Menu.

Copyright 2004-2016 Philip Lembo
