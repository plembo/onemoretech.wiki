title: missing option to create folders in windows 7
link: https://onemoretech.wordpress.com/2013/11/08/missing-option-to-create-folders-in-windows-7/
author: phil2nc
description: 
post_id: 6572
created: 2013/11/08 16:41:02
created_gmt: 2013/11/08 21:41:02
comment_status: closed
post_name: missing-option-to-create-folders-in-windows-7
status: publish
post_type: post

# missing option to create folders in windows 7

One of my boys got infected by some pretty nasty malware this week while I was away on a business trip to Denver. One of the negative side-effects of their removal was that Windows Explorer's "New Folder" button stopped working. Fix below.  When I found [this post](http://social.technet.microsoft.com/Forums/windows/en-US/9ee6ecdf-5958-4af4-b640-c659ada57bc4/option-to-create-new-folder-on-desktop-is-missing?forum=w7itproui) in a [Windows 7 IT Pro Forum](http://social.technet.microsoft.com/Forums/windows/en-US/home?forum=w7itproui) by [Linda Yan](http://social.technet.microsoft.com/profile/linda%20yan/?ws=usercard-inline), and was able to examine the regedit fix file she provides, I knew right away that this was something I needed to post. Linda's solution involves resetting 16 registry keys under HKEY_CLASSES_ROOT/Folder back to their defaults. Go to the post linked above to find a link to Linda's SkyDrive, where you can download the folderfix.zip that contains the folderfix.reg file.

Copyright 2004-2016 Philip Lembo
