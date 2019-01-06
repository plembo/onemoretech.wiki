title: Archives for Mailman
link: https://onemoretech.wordpress.com/2010/01/28/archives-for-mailman/
author: lembobro
description: 
post_id: 198
created: 2010/01/28 17:01:24
created_gmt: 2010/01/28 17:01:24
comment_status: open
post_name: archives-for-mailman
status: publish
post_type: post

# Archives for Mailman

These are notes for another day.

[GNU Mailman](http://www.gnu.org/software/mailman/index.html) is one of the better open source mail list managers out there. It’s used by … almost everyone.

Postfix is the preferred MTA, as it should be.

Mailman comes with a built-in non-searchable mail archive manager called pipermail. Most sites use pipermail for their archives and are happy with it. Unfortunately, in addition to not providing search, Pipermail also doesn’t handle MIME encoded messages well (your bargain variety HTML formatted e-mail).

There are two external mail archivers that can address the MIME encoding issue:

[MHonArc](http://www.mhonarc.org/)  
[Hypermail](http://www.hypermail-project.org)

While there are RHEL/CentOS packages for mailman, as far as I can tell there aren’t any for either MHonArc or Hypermail.

For integrating with MHonArc, there’s [this](http://archive.ncsa.illinois.edu/lists/mhonarc/oct01/msg00017.html) old thread (from 2001).

Wasn’t able to find much on integrating Hypermail. It’s not as popular as MHonArc, apparently.

Being able to search archives is an issue for another post.

Copyright 2004-2019 Philip Lembo
