title: Gimme my metadata
link: https://onemoretech.wordpress.com/2012/06/29/gimme-my-metadata/
author: lembobro
description: 
post_id: 2935
created: 2012/06/29 01:11:25
created_gmt: 2012/06/29 05:11:25
comment_status: closed
post_name: gimme-my-metadata
status: publish
post_type: post

# Gimme my metadata

The LDAP browser in [Apache Directory Studio](http://directory.apache.org/studio/) has this neat feature that allows you to see not only the basedn(s) listed in your LDAP directory root, but also any additional suffixes (like "cn=config") that contain directory metadata. A step-by-step guide to turning this feature on follows.  This feature is actually very useful on directory products that store some of their configuration in places like "cn=config", "cn=schema", etc. In fact both of the products (ForgeRock's OpenDJ and Oracle's OID) I spend a lot of time in make significant use of such suffixes. Here's what the base dn plus metadata suffixes look like in my home OpenDJ directory (the metadata entries are highlighted in grey): ![](http://eldapo.lembobrothers.com/wp-content/uploads/2012/06/ads_metadata_shown.png) I actually had this enabled on one of the many copies of Apache Directory Studio running on my computers, but couldn't for the life of me figure out how to get it working on the others. The online and downloadable manuals weren't very helpful: 

> To make RootDSE and Schema entry visible in the Browser view enable Show Directory Metadata in the Browser's drop down menu.

What drop down menu? No picture accompanied the text, and I couldn't find one anywhere else. After yet another late night I am happy to report I found it. Here is where you click to get the drop down menu (highlighted in cyan): ![](http://eldapo.lembobrothers.com/wp-content/uploads/2012/06/ads_drop_down_loc.png) And here is the aforementioned drop down menu, in well... its dropped position (note that the "Show Directory Metadata" option has been selected): ![](http://eldapo.lembobrothers.com/wp-content/uploads/2012/06/ads_menu_dropped.png) So there you go, some actual, professionally prepared, documentation.

Copyright 2004-2016 Philip Lembo
