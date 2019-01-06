title: Drupal on RHEL/CentOS: It begins
link: https://onemoretech.wordpress.com/2011/01/18/drupal-on-rhelcentos-it-begins/
author: lembobro
description: 
post_id: 75
created: 2011/01/18 13:20:54
created_gmt: 2011/01/18 13:20:54
comment_status: open
post_name: drupal-on-rhelcentos-it-begins
status: publish
post_type: post

# Drupal on RHEL/CentOS: It begins

[Drupal](http://drupal.org/) is now at version 7, but if you want to install via yum on RHEL/CentOS your choices are limited to v6 at best. Default is v5.

**`[root@myhost]# repoquery -ql drupal5`**

Results after the jump.  


Here’s the listing:
    
    
    [root@myhost]# repoquery -ql drupal5
    /etc/httpd/conf.d/drupal5.conf
    /usr/share/doc/drupal5-5.23
    /usr/share/doc/drupal5-5.23/CHANGELOG.txt
    /usr/share/doc/drupal5-5.23/INSTALL.mysql.txt
    /usr/share/doc/drupal5-5.23/INSTALL.pgsql.txt
    /usr/share/doc/drupal5-5.23/INSTALL.txt
    /usr/share/doc/drupal5-5.23/LICENSE.txt
    /usr/share/doc/drupal5-5.23/MAINTAINERS.txt
    /usr/share/doc/drupal5-5.23/UPGRADE.txt
    /var/www/drupal-5.23
    /var/www/drupal-5.23/.htaccess
    /var/www/drupal-5.23/cron.php
    /var/www/drupal-5.23/files
    /var/www/drupal-5.23/includes
    /var/www/drupal-5.23/includes/bootstrap.inc
    /var/www/drupal-5.23/includes/cache.inc
    /var/www/drupal-5.23/includes/common.inc
    /var/www/drupal-5.23/includes/database.inc
    /var/www/drupal-5.23/includes/database.mysql.inc
    /var/www/drupal-5.23/includes/database.mysqli.inc
    /var/www/drupal-5.23/includes/database.pgsql.inc
    /var/www/drupal-5.23/includes/file.inc
    /var/www/drupal-5.23/includes/form.inc
    /var/www/drupal-5.23/includes/image.inc
    /var/www/drupal-5.23/includes/install.inc
    /var/www/drupal-5.23/includes/install.mysql.inc
    /var/www/drupal-5.23/includes/install.mysqli.inc
    /var/www/drupal-5.23/includes/install.pgsql.inc
    /var/www/drupal-5.23/includes/locale.inc
    /var/www/drupal-5.23/includes/menu.inc
    /var/www/drupal-5.23/includes/module.inc
    /var/www/drupal-5.23/includes/pager.inc
    /var/www/drupal-5.23/includes/path.inc
    /var/www/drupal-5.23/includes/session.inc
    /var/www/drupal-5.23/includes/tablesort.inc
    /var/www/drupal-5.23/includes/theme.inc
    /var/www/drupal-5.23/includes/unicode.inc
    /var/www/drupal-5.23/includes/xmlrpc.inc
    /var/www/drupal-5.23/includes/xmlrpcs.inc
    /var/www/drupal-5.23/index.php
    /var/www/drupal-5.23/install.php
    /var/www/drupal-5.23/misc
    /var/www/drupal-5.23/misc/arrow-asc.png
    /var/www/drupal-5.23/misc/arrow-desc.png
    /var/www/drupal-5.23/misc/autocomplete.js
    /var/www/drupal-5.23/misc/blog.png
    /var/www/drupal-5.23/misc/collapse.js
    /var/www/drupal-5.23/misc/drupal.js
    /var/www/drupal-5.23/misc/druplicon.png
    /var/www/drupal-5.23/misc/farbtastic
    /var/www/drupal-5.23/misc/farbtastic/farbtastic.css
    /var/www/drupal-5.23/misc/farbtastic/farbtastic.js
    /var/www/drupal-5.23/misc/farbtastic/marker.png
    /var/www/drupal-5.23/misc/farbtastic/mask.png
    /var/www/drupal-5.23/misc/farbtastic/wheel.png
    /var/www/drupal-5.23/misc/favicon.ico
    /var/www/drupal-5.23/misc/feed.png
    /var/www/drupal-5.23/misc/forum-closed.png
    /var/www/drupal-5.23/misc/forum-default.png
    /var/www/drupal-5.23/misc/forum-hot-new.png
    /var/www/drupal-5.23/misc/forum-hot.png
    /var/www/drupal-5.23/misc/forum-new.png
    /var/www/drupal-5.23/misc/forum-sticky.png
    /var/www/drupal-5.23/misc/grippie.png
    /var/www/drupal-5.23/misc/jquery.js
    /var/www/drupal-5.23/misc/maintenance.css
    /var/www/drupal-5.23/misc/menu-collapsed.png
    /var/www/drupal-5.23/misc/menu-expanded.png
    /var/www/drupal-5.23/misc/menu-leaf.png
    /var/www/drupal-5.23/misc/powered-black-135x42.png
    /var/www/drupal-5.23/misc/powered-black-80x15.png
    /var/www/drupal-5.23/misc/powered-black-88x31.png
    /var/www/drupal-5.23/misc/powered-blue-135x42.png
    /var/www/drupal-5.23/misc/powered-blue-80x15.png
    /var/www/drupal-5.23/misc/powered-blue-88x31.png
    /var/www/drupal-5.23/misc/powered-gray-135x42.png
    /var/www/drupal-5.23/misc/powered-gray-80x15.png
    /var/www/drupal-5.23/misc/powered-gray-88x31.png
    /var/www/drupal-5.23/misc/print.css
    /var/www/drupal-5.23/misc/progress.gif
    /var/www/drupal-5.23/misc/progress.js
    /var/www/drupal-5.23/misc/tableselect.js
    /var/www/drupal-5.23/misc/textarea.js
    /var/www/drupal-5.23/misc/throbber.gif
    /var/www/drupal-5.23/misc/update.js
    /var/www/drupal-5.23/misc/upload.js
    /var/www/drupal-5.23/misc/watchdog-error.png
    /var/www/drupal-5.23/misc/watchdog-ok.png
    /var/www/drupal-5.23/misc/watchdog-warning.png
    /var/www/drupal-5.23/misc/xml.png
    /var/www/drupal-5.23/modules
    /var/www/drupal-5.23/modules/aggregator
    /var/www/drupal-5.23/modules/aggregator/aggregator.css
    /var/www/drupal-5.23/modules/aggregator/aggregator.info
    /var/www/drupal-5.23/modules/aggregator/aggregator.install
    /var/www/drupal-5.23/modules/aggregator/aggregator.module
    /var/www/drupal-5.23/modules/block
    /var/www/drupal-5.23/modules/block/block.css
    /var/www/drupal-5.23/modules/block/block.info
    /var/www/drupal-5.23/modules/block/block.module
    /var/www/drupal-5.23/modules/blog
    /var/www/drupal-5.23/modules/blog/blog.info
    /var/www/drupal-5.23/modules/blog/blog.module
    /var/www/drupal-5.23/modules/blogapi
    /var/www/drupal-5.23/modules/blogapi/blogapi.info
    /var/www/drupal-5.23/modules/blogapi/blogapi.install
    /var/www/drupal-5.23/modules/blogapi/blogapi.module
    /var/www/drupal-5.23/modules/book
    /var/www/drupal-5.23/modules/book/book.css
    /var/www/drupal-5.23/modules/book/book.info
    /var/www/drupal-5.23/modules/book/book.install
    /var/www/drupal-5.23/modules/book/book.module
    /var/www/drupal-5.23/modules/color
    /var/www/drupal-5.23/modules/color/color.css
    /var/www/drupal-5.23/modules/color/color.info
    /var/www/drupal-5.23/modules/color/color.install
    /var/www/drupal-5.23/modules/color/color.js
    /var/www/drupal-5.23/modules/color/color.module
    /var/www/drupal-5.23/modules/color/images
    /var/www/drupal-5.23/modules/color/images/hook.png
    /var/www/drupal-5.23/modules/color/images/lock.png
    /var/www/drupal-5.23/modules/comment
    /var/www/drupal-5.23/modules/comment/comment.css
    /var/www/drupal-5.23/modules/comment/comment.info
    /var/www/drupal-5.23/modules/comment/comment.install
    /var/www/drupal-5.23/modules/comment/comment.module
    /var/www/drupal-5.23/modules/contact
    /var/www/drupal-5.23/modules/contact/contact.info
    /var/www/drupal-5.23/modules/contact/contact.install
    /var/www/drupal-5.23/modules/contact/contact.module
    /var/www/drupal-5.23/modules/drupal
    /var/www/drupal-5.23/modules/drupal/drupal.info
    /var/www/drupal-5.23/modules/drupal/drupal.install
    /var/www/drupal-5.23/modules/drupal/drupal.module
    /var/www/drupal-5.23/modules/filter
    /var/www/drupal-5.23/modules/filter/filter.info
    /var/www/drupal-5.23/modules/filter/filter.module
    /var/www/drupal-5.23/modules/forum
    /var/www/drupal-5.23/modules/forum/forum.css
    /var/www/drupal-5.23/modules/forum/forum.info
    /var/www/drupal-5.23/modules/forum/forum.install
    /var/www/drupal-5.23/modules/forum/forum.module
    /var/www/drupal-5.23/modules/help
    /var/www/drupal-5.23/modules/help/help.css
    /var/www/drupal-5.23/modules/help/help.info
    /var/www/drupal-5.23/modules/help/help.module
    /var/www/drupal-5.23/modules/legacy
    /var/www/drupal-5.23/modules/legacy/legacy.info
    /var/www/drupal-5.23/modules/legacy/legacy.module
    /var/www/drupal-5.23/modules/locale
    /var/www/drupal-5.23/modules/locale/locale.css
    /var/www/drupal-5.23/modules/locale/locale.info
    /var/www/drupal-5.23/modules/locale/locale.install
    /var/www/drupal-5.23/modules/locale/locale.module
    /var/www/drupal-5.23/modules/menu
    /var/www/drupal-5.23/modules/menu/menu.info
    /var/www/drupal-5.23/modules/menu/menu.module
    /var/www/drupal-5.23/modules/node
    /var/www/drupal-5.23/modules/node/content_types.inc
    /var/www/drupal-5.23/modules/node/node.css
    /var/www/drupal-5.23/modules/node/node.info
    /var/www/drupal-5.23/modules/node/node.module
    /var/www/drupal-5.23/modules/path
    /var/www/drupal-5.23/modules/path/path.info
    /var/www/drupal-5.23/modules/path/path.module
    /var/www/drupal-5.23/modules/ping
    /var/www/drupal-5.23/modules/ping/ping.info
    /var/www/drupal-5.23/modules/ping/ping.module
    /var/www/drupal-5.23/modules/poll
    /var/www/drupal-5.23/modules/poll/poll.css
    /var/www/drupal-5.23/modules/poll/poll.info
    /var/www/drupal-5.23/modules/poll/poll.install
    /var/www/drupal-5.23/modules/poll/poll.module
    /var/www/drupal-5.23/modules/profile
    /var/www/drupal-5.23/modules/profile/profile.info
    /var/www/drupal-5.23/modules/profile/profile.install
    /var/www/drupal-5.23/modules/profile/profile.module
    /var/www/drupal-5.23/modules/search
    /var/www/drupal-5.23/modules/search/search.css
    /var/www/drupal-5.23/modules/search/search.info

Copyright 2004-2019 Philip Lembo
