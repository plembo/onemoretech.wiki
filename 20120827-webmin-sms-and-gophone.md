title: webmin, sms and gophone
link: https://onemoretech.wordpress.com/2012/08/27/webmin-sms-and-gophone/
author: lembobro
description: 
post_id: 3259
created: 2012/08/27 16:54:07
created_gmt: 2012/08/27 20:54:07
comment_status: closed
post_name: webmin-sms-and-gophone
status: publish
post_type: post

# webmin, sms and gophone

The [System and Server Status](http://doxfer.webmin.com/Webmin/SystemAndServerStatus) module in [webmin](http://www.webmin.com) lets you set up monitors to send an alert to your cell phone when a target goes down. Turns out at least one legacy [AT&T wireless](http://www.att.com/shop/wireless) SMS gateway isn't included in the config.  If you set up an alert to go out over SMS in webmin you'll find that the config for AT&T will use the newer txt.att.net and not the older mms.att.net domain it seems is now being assigned to new no-contract [GoPhone](http://www.att.com/shop/wireless/gophone.html) accounts (the txt.att.net domain continues to serve AT&T contract accounts). To accommodate some AT&T GoPhone wielding sysadmins whose gateway is mms.att.net I edited the status-lib.pl file in our standard rpm based webmin install, which is found under /usr/libexec/webmin/status to replace the domain value under "Cingular" with that value: 
    
    
    { 'id' => 'oldcingular',
              'desc' => 'Cingular',
              'domain' => 'mms.att.net',
              'alpha' = 1 },
    

Note that the system ID for AT&T in webmin is 'cingular' because what we now know as AT&T wireless is actually the second coming of what was once called Cingular One, which is why the AT&T web site sports that ugly 70's color pallette Cingular orange navigation ribbon across the top of each page (disclaimer here: I am myself a longtime and very satisfied AT&T wireless customer, in spite of the fact that I find their web site color scheme repulsive).

Copyright 2004-2016 Philip Lembo
