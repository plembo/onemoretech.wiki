title: Notes on tuning Apache
link: https://onemoretech.wordpress.com/2013/05/02/notes-on-tuning-apache/
author: phil2nc
description: 
post_id: 4746
created: 2013/05/02 02:01:46
created_gmt: 2013/05/02 06:01:46
comment_status: closed
post_name: notes-on-tuning-apache
status: publish
post_type: post

# Notes on tuning Apache

This is starting out as just a list of articles to review. Stay tuned for actual examples.  [Tuning Apache for High Traffic](http://www.fusonic.net/en/blog/2011/11/25/first-steps-to-tune-apache-for-high-load/) [5 rules to optimize your server](http://www.appnovation.com/5_rules_optimize_your_server) [Apache with fcgid](http://2bits.com/articles/apache-fcgid-acceptable-performance-and-better-resource-utilization.html) [Apache Performance Tuning](http://www.devside.net/articles/apache-performance-tuning) [How to Tweak Apache for Maximum Load](http://blog.canadianwebhosting.com/how-to-tweak-apache-for-maximum-load/) Beyond increasing MaxClients and MaximumRequestsPerChild, a key recommendation by all these sources is to set KeepAlive to On but use a really low value like 3 or even 2 for the KeepAliveTimeout. Another suggestion is to co-locate a [nginx](http://www.nginx.org) reverse proxy on the same server as Apache and proxy all traffic nginx to Apache. This is reminiscent of the old webmaster's trick of putting squid in front of Apache as a caching proxy server. [How to handle 1000's of concurrent users](http://markmaunder.com/2009/12/01/how-to-handle-1000s-of-concurrent-users-on-a-360mb-vps/) Nginx configuration examples can be found in the [Nginx Wiki](http://wiki.nginx.org/Main). [How To: Use Nginx as a Reverse Proxy](http://www.cyberciti.biz/tips/using-nginx-as-reverse-proxy.html). Of course in a LAMP stack the web server is just one part of the puzzle. Both php and the database server will also need tuning. [Configuring MySQL for High Number of Connections per Second](http://www.mysqlperformanceblog.com/2012/01/06/mysql-high-number-connections-per-secon/)

Copyright 2004-2019 Philip Lembo
