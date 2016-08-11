title: 389 Directory Admin Console Annoyance
link: https://onemoretech.wordpress.com/2010/12/21/389-directory-admin-console-annoyance/
author: lembobro
description: 
post_id: 95
created: 2010/12/21 19:22:38
created_gmt: 2010/12/21 19:22:38
comment_status: open
post_name: 389-directory-admin-console-annoyance
status: publish
post_type: post

# 389 Directory Admin Console Annoyance

Keep getting this very annoying message when navigating the [389 Directory](http://directory.fedoraproject.org/) gui admin console after the latest update:

![389_insufficient.png](http://eldapo.lembobrothers.com/wp-content/images/389_insufficient.png)  
**“The user cn=directory manager does not have permission to perform this operation.”**  
  
This happens on the first tab you select after logging into a directory instance. If I click OK and then re-enter Directory Manager’s password (or just click Cancel), I seem to get past it and go on my merry way.

Nothing on the lists other than [this thread](http://lists.fedoraproject.org/pipermail/389-users/2010-December/012560.html), in which it seems people couldn’t get past the error at all. I took a cue from that thread anyway and removed `[selinux-policy-targeted](http://www.centos.org/docs/5/html/Deployment_Guide-en-US/rhlcommon-chapter-0001.html)` anyway, since I currently have [SELinux](http://docs.redhat.com/docs/en-US/Red_Hat_Enterprise_Linux/5/html/Deployment_Guide/selg-overview.html) disabled.

There are some days that I think going completely command line with 389 Directory, like I have with (O)DSEE, would make life much happier.

P.S. Regarding SELinux, [here is](http://magazine.redhat.com/2007/05/04/whats-new-in-selinux-for-red-hat-enterprise-linux-5/) a terrific overview that appeared in [Red Hat Magazine](http://magazine.redhat.com). I really miss Red Hat Magazine.

Some other nice resources out there: 

[Fedora 13 SELinux FAQ](http://docs.fedoraproject.org/en-US/Fedora/13/html/SELinux_FAQ/)  
[Taking Advantage of SELinux in Red Hat Enterprise Linux](http://www.redhat.com/magazine/006apr05/features/selinux/)

Although I’m not exactly an SELinux fanboy, it’s definitely one of those things that every sysadmin should be able to manage, just as they should BIND and sendmail.

Copyright 2004-2016 Philip Lembo
