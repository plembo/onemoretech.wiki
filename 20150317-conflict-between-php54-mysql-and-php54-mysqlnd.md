title: Conflict between php54-mysql and php54-mysqlnd
link: https://onemoretech.wordpress.com/2015/03/17/conflict-between-php54-mysql-and-php54-mysqlnd/
author: phil2nc
description: 
post_id: 9478
created: 2015/03/17 16:44:16
created_gmt: 2015/03/17 20:44:16
comment_status: closed
post_name: conflict-between-php54-mysql-and-php54-mysqlnd
status: publish
post_type: post

# Conflict between php54-mysql and php54-mysqlnd

A new application I was installing wanted the [mysqli_fetch_all](http://php.net/manual/en/mysqli-result.fetch-all.php) method, which is available from the [mysqlnd](http://php.net/manual/en/book.mysqlnd.php) native MySQL driver. But yum wouldn't install it because of a conflict with the already installed [original mysql](http://php.net/manual/en/book.mysql.php) driver package.  I'm using the [IUS Repository](https://iuscommunity.org/pages/Repos.html) php54 packages to allow a [Red Hat Enterprise Linux](http://www.redhat.com) 6 server to run programs that require php 5.4 or newer. The "original" php54-mysql package was installed by default as part of an upgrade from the shipping rpms. But now I needed php54-mysqlnd package, which contains the "native" MySQL driver that supports the mysqli_fetch_all method. The solution turned out to be simple: just remove php54-mysql and then install php54-mysqlnd. Fortunately I'm not running anything that requires the old driver. In fact php-mysql isn't even available for [Fedora](https://getfedora.org) 21\.

Copyright 2004-2016 Philip Lembo
