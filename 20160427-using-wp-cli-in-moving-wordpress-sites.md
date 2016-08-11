title: Using wp-cli in moving WordPress sites
link: https://onemoretech.wordpress.com/?p=11170
author: phil2nc
description: 
post_id: 11170
created: 2016/04/27 15:28:56
created_gmt: 2016/04/27 19:28:56
comment_status: closed
post_name: using-wp-cli-in-moving-wordpress-sites
status: private
post_type: post

# Using wp-cli in moving WordPress sites

Sven Hoffman has written a good, solid tutorial on [How to migrate a WordPress multisite with WP-CLI](http://wpkrauts.com/2014/how-to-migrate-wordpress-multisite-with-wp-cli/) over at [WPKrauts](http://wpkrauts.com).  Yeah, I didn't know that [wp-cli ](http://wp-cli.org)included a database [search and replace](http://wp-cli.org/commands/search-replace/) function either. 

> This command will searches through all rows in a selection of tables and replaces appearances of the first string with the second string. By default, the command uses tables registered to the $wpdb object. On multisite, this will just be the tables for the current site unless --network is specified. Search/replace intelligently handles PHP serialized data, and does not change primary key values.

Pretty much puts Interconnect IT's [DB Search and Replace Tool](https://interconnectit.com/products/search-and-replace-for-wordpress-databases/) out of business. Thanks for the memories! Sven's article covers all the bases, but in the interests of preserving them for posterity here are the essentials: 1\. Export the existing database [code language="bash" gutter="false"] wp-cli db export - | gzip &gt; ~/tmp/wpdb.sql.gz [/code] Note that when I install wp-cli the script gets named "wp-cli" rather than the (often) recommended "wp". That's just a matter of personal preference, and an effort give less well-informed admins something to Google if they want to figure out what it does. 2\. Import the database into the target. [code language="bash" gutter="false"] wp-cli db import wpdb.sql [/code] 3\. Test search and replace of domain values. [code language="bash" gutter="false"] wp-cli search-replace dev.example.com prod.example.com --network --dry-run [/code] 4\. Search and replace domain values. [code language="bash" gutter="false"] wp-cli search-replace dev.example.com prod.example.com --network [/code] In light of what I wrote in my earlier post on [WordPress Migration to a New Server](https://onemoretech.wordpress.com/2013/01/08/wordpress-migration-to-a-new-server/), I would of course search and replace on a couple of other values: primarily the file system path to the WordPress installation directory (like "/var/www/html/devsite" to "/var/www/html/prodsite") and the hostname of the machine where things will get uploaded by the dashboard (e.g. "web1.example.com"). The latter value gets set when you do any kind of update for the first time and if not changed will cause future updates on the new server to fail.

Copyright 2004-2016 Philip Lembo
