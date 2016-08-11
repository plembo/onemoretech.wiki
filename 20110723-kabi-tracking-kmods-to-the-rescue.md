title: kABI tracking kmods to the rescue
link: https://onemoretech.wordpress.com/2011/07/23/kabi-tracking-kmods-to-the-rescue/
author: lembobro
description: 
post_id: 15
created: 2011/07/23 10:41:36
created_gmt: 2011/07/23 10:41:36
comment_status: open
post_name: kabi-tracking-kmods-to-the-rescue
status: publish
post_type: post

# kABI tracking kmods to the rescue

In Linux, like perl, there’s often “more than one way to do it.” Just yesterday I was proudly crowing [in an updated post](//eldapo.lembobrothers.com/2011/07/05/scientific-linux-6-fedora-15-and-me/) about my “discovery” that the microphone problem I’d been experiencing with the latest Enterprise Linux (RHEL/SL/CentOS) kernel was fixed by installing the corresponding ALSA kernel mod from [atrpms](http://www.atrpms.net). But there’s another option.  
  
Today I opened my inbox to find an update from Phil Perry of the [elrepo project](http://elrepo.org) to my [SL mailing list post](http://listserv.fnal.gov/scripts/wa.exe?A2=ind1107&L=scientific-linux-users&T=0&X=5210F12AB0056027EF&Y=phil.lembo%40gmail.com&P=34367) on the subject. Turns out that [elrepo-testing](http://elrepo.org/linux/testing/el6/x86_64/RPMS/) has two versions of a [kABI-tracking kmod for ALSA](http://elrepo.org/tiki/kmod-alsa).

I wrote about the advantages of kABI-tracking kmods [some time ago](http://eldapo.lembobrothers.com/2009/10/29/painless-kernel-mods-with-elrepo/), and they are significant enough that I decided to give Phil’s suggestion a try.

After uninstalling the [atrpms](http://www.atrpms.net) mod, I first installed the newer elrepo one (version 1.0.24-1). On rebooting I found that one didn’t fix the problem. I then tried the earlier version (1.0.23-1), which did work. My guess is that either my hardware or the other alsa libraries on my system aren’t compatible with the newer version. For those who need this fix, the specific file that I now have installed is [kmod-alsa-1.0.23-1.el6.elrepo.x86_64.rpmp](http://elrepo.org/linux/testing/el6/x86_64/RPMS/kmod-alsa-1.0.23-1.el6.elrepo.x86_64.rpm).

Once again, a big thank you to Phil Perry and the crew at elrepo!

Copyright 2004-2016 Philip Lembo
