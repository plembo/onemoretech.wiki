title: LDAP Client Utilities for Windows
link: https://onemoretech.wordpress.com/2011/05/02/ldap-client-utilities-for-windows/
author: lembobro
description: 
post_id: 41
created: 2011/05/02 23:49:11
created_gmt: 2011/05/02 23:49:11
comment_status: open
post_name: ldap-client-utilities-for-windows
status: publish
post_type: post

# LDAP Client Utilities for Windows

After [Googling](http://www,google.com) around a bit, I found a new place to get the latest free [OpenLDAP](http://www.openldap.org) client utilities for Windows:  
  
[Userbooster OpenLDAP for Windows](http://www.userbooster.de/downloadablecontent/freeware/openldap-for-windows.msi).

This package is installed using an .msi that loads all the required prerequisites (e.g. Visual C++ Redistributable).

Of course, being an Windows installer the default is to install everything. For my machine specified that the OpenLDAP Server components not be installed (click the on the OpenLDAP Server object and select “This feature will not be installed). I changed the install path to c:appsOpenLDAP (never was a big fan of “Program Files”, which I always considered an entire gratuitous use of long file naming for its own sake). The utilities were then copied to c:appsOpenLDAPClientTools, which I added to my %PATH% (the installer should automatically append the required “c:appsOpenLDAPkfwBinary” to %PATH%) .

Copyright 2004-2019 Philip Lembo
