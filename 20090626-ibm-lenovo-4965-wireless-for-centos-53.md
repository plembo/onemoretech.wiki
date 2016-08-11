title: IBM (Lenovo) 4965 Wireless for CentOS 5.3
link: https://onemoretech.wordpress.com/2009/06/26/ibm-lenovo-4965-wireless-for-centos-53/
author: lembobro
description: 
post_id: 298
created: 2009/06/26 05:10:53
created_gmt: 2009/06/26 05:10:53
comment_status: open
post_name: ibm-lenovo-4965-wireless-for-centos-53
status: publish
post_type: post

# IBM (Lenovo) 4965 Wireless for CentOS 5.3

First a confession. When I re-imaged my work laptop (a Lenovo Thinkpad T61) with CentOS 5.3 this morning, I completely drew a blank on how to get the built-in IBM 4965 a/b/g wireless card up and running. In the back of my mind I had some dark memories of compiling Atheros card drivers and ndiswrapper from scratch.

Thanks to the internets, I was able to find [this](http://www.linux4all.net/connecting_a_lenovo_t61_to_a_wireless_network_with_centos_53_gnome) post, that reminded me of what needed to be done.

Basically all I did was configure yum to go out and fetch from [rpmforge](http://dag.wieers.com/rpm/FAQ.php#B2), the repo that contains Dag Wieers’s excellent Red Hat Enterprise packages, and then just issued a

`yum install iwl4965-firmware`

and then made sure that the `NetworkManager` service was set up to start on boot (`chkconfig NetworkManager on`).

Once I verified that I could get a wireless connection, I went ahead and made the change described in [this](http://eldapo.lembobrothers.com/2008/07/22/i-hate-the-gnome-keyring-part-due/) article to keep the gnome keyring from popping a password box every time I logged in.

Copyright 2004-2016 Philip Lembo
