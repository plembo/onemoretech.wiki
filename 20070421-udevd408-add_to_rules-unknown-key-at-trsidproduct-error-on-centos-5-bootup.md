title: udevd[408]: add_to_rules: unknown key ‘AT TRS{idProduct}’ Error on CentOS 5 Bootup
link: https://onemoretech.wordpress.com/2007/04/21/udevd408-add_to_rules-unknown-key-at-trsidproduct-error-on-centos-5-bootup/
author: lembobro
description: 
post_id: 724
created: 2007/04/21 15:22:00
created_gmt: 2007/04/21 15:22:00
comment_status: open
post_name: udevd408-add_to_rules-unknown-key-at-trsidproduct-error-on-centos-5-bootup
status: publish
post_type: post

# udevd[408]: add_to_rules: unknown key ‘AT TRS{idProduct}’ Error on CentOS 5 Bootup

Ever since I upgraded the one laptop to CentOS 5, I’ve been getting this annoying error on bootup:

udevd[408]: add_to_rules: unknown key ‘ATTRS{idProduct}’

Finally found the cause. It was kino. Specifically /etc/udev/rules.d/kino.rules, which got installed when I originally setup kino back before the CentOS 5 upgrade. Here’s a related [post](http://lists.freshrpms.net/pipermail/freshrpms-list/2007-April/014604.html) from a [Fresh RPMS](http://freshrpms.net) mail list.

Deleting the file cleared the error.

I used kino to do video editing on my main workstation, which has the necessary firewire (IEEE 1394) port. Although the laptop isn’t equipped to firewire, I like to have kino there so I can do some off line editing.

Copyright 2004-2016 Philip Lembo
