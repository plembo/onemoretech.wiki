title: Chromium on Fedora 19
link: https://onemoretech.wordpress.com/2014/05/22/chromium-on-fedora-19/
author: phil2nc
description: 
post_id: 7679
created: 2014/05/22 17:09:00
created_gmt: 2014/05/22 21:09:00
comment_status: closed
post_name: chromium-on-fedora-19
status: publish
post_type: post

# Chromium on Fedora 19

Courtesy of the [Fedora](http://fedoraproject.org) Project's [copr](http://copr.fedoraproject.org/coprs/), I present to you the [Chromium web browser](http://copr.fedoraproject.org/coprs/churchyard/chromium-russianfedora-tested/) from [Russian Fedora](http://russianfedora.ru/) (the link is to the .repo files for Fedora 19, 20 and rawhide).  Google's official Chrome browser is just too spywary for me, but has been a necessary tool for UI testing web applications. Now that I've got a stable, tested, build of open source [Chromium](http://www.chromium.org/Home) installed I can get my work done without worrying about whether my browsing sessions are being hoovered up by the search giant. Commands to add the repo to Fedora 19 and 20: 
    
    
    yum-config-manager --add-repo=http://copr.fedoraproject.org/coprs/churchyard/chromium-russianfedora-tested/repo/fedora-19-i386/churchyard-chromium-russianfedora-tested-fedora-19-i386.repo
    
    
    
    yum-config-manager --add-repo=http://copr.fedoraproject.org/coprs/churchyard/chromium-russianfedora-tested/repo/fedora-20-i386/churchyard-chromium-russianfedora-tested-fedora-20-i386.repo

Copyright 2004-2019 Philip Lembo
