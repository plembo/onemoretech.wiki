title: Android 6 media files not visible over USB
link: https://onemoretech.wordpress.com/2016/05/24/android-6-media-files-not-visible-over-usb/
author: phil2nc
description: 
post_id: 11321
created: 2016/05/24 12:00:31
created_gmt: 2016/05/24 16:00:31
comment_status: closed
post_name: android-6-media-files-not-visible-over-usb
status: publish
post_type: post

# Android 6 media files not visible over USB

The kids got bit by this the last few days after an upgrade to Android 6. It's a [known bug](https://code.google.com/p/android/issues/detail?id=38282) in Android that existed before the release of 6. Fix below.The problem is that when you try looking at media files on the phone over a USB connection many/most of them are not visible. The solution is to force the Android Media Manager needs to rebuild its indexes for all media on the phone, including any on an external SD Card. You may find other instructions online on how to do that, with slightly different navigation. This is what worked on our stock Moto G 2nd Gen handsets now running Android 6: 1\. Go to "Settings"... "Apps". 2\. In the upper right click the menu with 3 vertical dots. 3\. Select "Show System". 4\. Scroll down to "Media Storage" and select. 5\. Click "Force Stop". 6\. Click "Storage" and then press "Clear Data". 7\. Power off the phone and then on again. Once the phone boots back up all media should have been re-indexed and now visible over a USB connection.

Copyright 2004-2016 Philip Lembo
