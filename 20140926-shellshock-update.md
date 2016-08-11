title: Shellshock update
link: https://onemoretech.wordpress.com/2014/09/26/shellshock-update/
author: phil2nc
description: 
post_id: 8525
created: 2014/09/26 16:04:35
created_gmt: 2014/09/26 20:04:35
comment_status: closed
post_name: shellshock-update
status: publish
post_type: post

# Shellshock update

This post comes a bit late, long after Red Hat and the Fedora Project pushed a new update to close the gap in the original patch that went out Wednesday. If you haven't already done a "yum update", you'll probably want to do that now. Related stuff below.  This is for Fedora: [Shellshock update: bash packages that resolve CVE-2014-6271 and CVE-2014-7169 available](http://fedoramagazine.org/shellshock-update-bash-packages-that-resolve-cve-2014-6271-and-cve-2014-7169-available/) Red Hat Enterprise Linux: [Bash specially-crafted environment variables code injection attack](https://securityblog.redhat.com/2014/09/24/bash-specially-crafted-environment-variables-code-injection-attack/) (Updated) Also see Red Hat Security's [Shellshock FAQ](https://securityblog.redhat.com/2014/09/26/frequently-asked-questions-about-the-shellshock-bash-flaws/). Red Hat SELinux expert Dan Walsh [chimes in](http://danwalsh.livejournal.com/71122.html) on how a properly configured (and enforcing!) SELinux installation could have provided some protection for unpatched systems. A really good, detailed, explanation of how Shellshocker works by Fedora Project lead Matt Miller: [Shellshock: How does it actually work?](http://fedoramagazine.org/shellshock-how-does-it-actually-work/) I'm still looking for a detailed, step-by-step howto on deploying and configuring [mod_security](http://modsecurity.org) to meet these kinds of threats, _without breaking existing apps_. Maybe one will be forthcoming soon ([Mitigating the shellshock vulnerability](https://access.redhat.com/articles/1212303) is a good technical resource for those who are already successfully running mod_security, but it might be daunting for anyone deploying the module for the first time during this crisis). ![shellshock-150x150](http://onemoretech.files.wordpress.com/2014/09/shellshock-150x150.png) Shell based off “Shell” CC-BY 3.0 by Guillaume Kurkdjian http://thenounproject.com/term/shell/40512/

Copyright 2004-2016 Philip Lembo
