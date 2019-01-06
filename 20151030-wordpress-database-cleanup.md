title: WordPress database cleanup
link: https://onemoretech.wordpress.com/2015/10/30/wordpress-database-cleanup/
author: phil2nc
description: 
post_id: 10204
created: 2015/10/30 13:57:40
created_gmt: 2015/10/30 17:57:40
comment_status: closed
post_name: wordpress-database-cleanup
status: publish
post_type: post

# WordPress database cleanup

Specifically, getting rid of orphaned tables and options after a plugin has been removed.

My two top candidates aren't much to look at, and (at least to date) don't include nag screens or adware:

[Clean Options](https://wordpress.org/plugins/clean-options/), according to its page on WordPress.org "hasn’t been updated in over 2 years. It may no longer be maintained or supported and may have compatibility issues when used with more recent versions of WordPress", but it allowed me to clean up some leftover options on a WordPress 4.3.1 site. 

[Plugins Garbage Collector](https://wordpress.org/plugins/plugins-garbage-collector/) finds orphaned tables and lets you nuke them. [WP Optimize](https://wordpress.org/plugins/wp-optimize/) doesn't address orphaned options or tables, but does display database statistics and includes routines to remove stale data, metadata, transient options, spam comments and other stuff that takes up unnecessary space and cycles.

Copyright 2004-2019 Philip Lembo
