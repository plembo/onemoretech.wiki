title: yum-conf-sl6x
link: https://onemoretech.wordpress.com/2011/07/30/yum-conf-sl6x/
author: lembobro
description: 
post_id: 12
created: 2011/07/30 00:30:54
created_gmt: 2011/07/30 00:30:54
comment_status: open
post_name: yum-conf-sl6x
status: publish
post_type: post

# yum-conf-sl6x

So here’s the deal: [Scientific Linux](http://www.scientificlinux.org) is a damn good clone of [Red Hat](http://www.redhat.com) Enterprise Linux, but there are some differences between it and the upstream product. I found out about one today when I noticed doing a “yum update” didn’t bump my 6.0 system up to SL 6.1, even though that updated version is now available.  
  
This is by design. As one of the SL maintainers, Troy Dawson [explains](http://listserv.fnal.gov/scripts/wa.exe?A2=ind1107&L=scientific-linux-users&T=0&P=41100):

> The default setting for Scientific Linux is for you to “sit on a release”. This means that you do not automatically update to the next release, unless you want to. So if you install SL 5.4, you will stay at SL 5.4, getting security updates, until you manually update to whichever release you want.
> 
> If you want the same functionality as RHEL (your machine is automatically updated to the latest release) you need to install yum-conf-sl6x.

In my case I just did a **yum install yum-conf-sl6x** and then ran **yum clean all**, **yum update**. When it was all over my /etc/redhat-release file said:

`Scientific Linux release 6.1 (Carbon)`

Copyright 2004-2016 Philip Lembo
