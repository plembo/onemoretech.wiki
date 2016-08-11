title: rpms for oci8
link: https://onemoretech.wordpress.com/2012/02/01/rpms-for-oci8/
author: lembobro
description: 
post_id: 2063
created: 2012/02/01 11:08:54
created_gmt: 2012/02/01 15:08:54
comment_status: closed
post_name: rpms-for-oci8
status: publish
post_type: post

# rpms for oci8

The good folk at [Les RPM de Remi](http://blog.famillecollet.com/) have compiled some rpms allowing you to add oci8 to your Enterprise Linux php environment.  The repo [main page](http://rpms.famillecollet.com/) lists the available mirrors (use a mirror, not the main repo). Here's the link to [php-oci8 for EL6 x86_64](http://remi-mirror.dedipower.com/enterprise/6/remi/x86_64/repoview/php-oci8.html). Those posted now are for php 5.3.8 and 5.3.9. Since RHEL 6 and its clones ship with php 5.3.3 you'll need to upgrade in order to use these. My usual source for this is the Rackspace's [IUS Repo](http://iuscommunity.org/Repos). Note: In setting up my latest SL 6.1 workstation I opted to stick with the 5.3.3 version of php and build php-oci8 from the [pecl source](http://pecl.php.net/package/oci8). The latest configure script works fine as long as you remember to specify your instantclient location and have php-devel installed (the phpize command is installed with devel).

Copyright 2004-2016 Philip Lembo
