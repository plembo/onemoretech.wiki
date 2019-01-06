title: Webmin LDAP Server Module
link: https://onemoretech.wordpress.com/2008/01/27/webmin-ldap-server-module-2/
author: lembobro
description: 
post_id: 572
created: 2008/01/27 14:55:30
created_gmt: 2008/01/27 14:55:30
comment_status: open
post_name: webmin-ldap-server-module-2
status: publish
post_type: post

# Webmin LDAP Server Module

I just installed the latest version of the [Webmin](http://webmin.com) web-based system administration tool and was pleasantly surprised to find they have finally implemented a working [LDAP Server Module](http://webmin.com/standard.html) as a standard module for managing [OpenLDAP](http://www.openldap.org) servers.

![Webmin LDAP Server Module](http://eldapo.lembobrothers.com/wp-content/uploads/2008/01/webmin_ldap.thumbnail.png)

In addition to the expected controls for starting and stopping the server (which on my [CentOS](http://centos.org) system leverages the already installed Sys V style init scripts), it also lets you make basic changes to `slapd.conf` and generate TLS certificates. Additionally, there are Schema, Access Control and DIT (Directory Information Tree) editors and a Database browser. While the interface of the last is not quite as polished and full featured as available with [phpldapadmin](http://phpldapadmin.sourceforge.net/) it _is_ particularly handy for doing things like quickly creating or renaming objects. Any experienced LDAP administrator should not only find it easy to use, but may wind up preferring it for it’s simplicity.

As a standard webmin module, LDAP Server can be installed over the web using the Webmin Modules tool in the Webmin Configuration group.

Copyright 2004-2019 Philip Lembo
