title: Sun Directory 5.2 Console on CentOS 5.3
link: https://onemoretech.wordpress.com/2009/06/24/sun-directory-52-console-on-centos-53/
author: lembobro
description: 
post_id: 302
created: 2009/06/24 14:22:01
created_gmt: 2009/06/24 14:22:01
comment_status: open
post_name: sun-directory-52-console-on-centos-53
status: publish
post_type: post

# Sun Directory 5.2 Console on CentOS 5.3

It’s been such a long time…

Anyway, just a quick note for anyone installing Sun Directory 5.2 Console on CentOS 5.3 (I’m sure there are many out there).

Two libraries that aren’t installed by default will be needed for both setup _and_ running startconsole thereafter:

compat-libstdc++-33.i386  
libXp.386

without them, you’ll get this:

> java.lang.UnsatisfiedLinkError: /u00/install/sun/ds52/linux/setup_data/base/nsjre/bin/base/jre/lib/i386/libawt.so: libXp.so.6: cannot open shared object file: No such file or directory

Copyright 2004-2016 Philip Lembo
