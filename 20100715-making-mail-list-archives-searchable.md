title: Making mail list archives searchable
link: https://onemoretech.wordpress.com/2010/07/15/making-mail-list-archives-searchable/
author: lembobro
description: 
post_id: 143
created: 2010/07/15 09:05:46
created_gmt: 2010/07/15 09:05:46
comment_status: open
post_name: making-mail-list-archives-searchable
status: publish
post_type: post

# Making mail list archives searchable

In a [previous post](http://eldapo.lembobrothers.com/2010/01/28/archives-for-mailman/) I mentioned the alternatives for maintaining mail list archives under [GNU Mailman](http://www.gnu.org/software/mailman/index.html). Making those archives searchable was not discussed.

Most solutions for search presuppose an open list hosted on the Internet that can be accessed by search engines like Google. This is obviously not going to work for an internal corporate list that needs to be kept confidential.

One solution for internal lists might be to integrate mailman with another open source product, called [Swish-e](http://swish-e.org/).  
  
No, that’s “Swish”, not “Swiss”. This has nothing to do with CERN or anything else in Central Europe.

There is a how-to on [Integrating Mailman with a Swish e-search engine](http://wpkg.org/Integrating_Mailman_with_a_Swish-e_search_engine/).

In addition to the aforementioned article, you may also want to look at [Listserv to Mailman Part 1.2: Installing Swish for Archive Searching](http://blog.anthonyrthompson.com/2010/02/listserv-to-mailman-installing-swish-for-archive-searching/), which does a good job of giving practical advice on how to address the major architectural issues. There’s a follow on article [here](http://blog.anthonyrthompson.com/2010/07/listserv-to-mailman-setting-up-archive-search/) on how to actually set up searching.

(another resource on Swish is the venerable Linux Journal article, [How to Index Anything](http://www.linuxjournal.com/article/6652) by [Josh Rabinowitz](http://www.joshr.com/html/articles_by_joshr.html)).

Copyright 2004-2016 Philip Lembo
