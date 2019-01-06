title: Server Side Includes on RHEL 5 Apache 2.2
link: https://onemoretech.wordpress.com/2010/07/13/server-side-includes-on-rhel-5-apache-22/
author: lembobro
description: 
post_id: 145
created: 2010/07/13 15:40:55
created_gmt: 2010/07/13 15:40:55
comment_status: open
post_name: server-side-includes-on-rhel-5-apache-22
status: publish
post_type: post

# Server Side Includes on RHEL 5 Apache 2.2

The Apache Group’s own [Apache Tutorial: Introduction to Server Side Includes](http://httpd.apache.org/docs/2.2/howto/ssi.html) is the best starting point for this. There’s a [brief mention](http://www.redhat.com/docs/manuals/enterprise/RHEL-4-Manual/en-US/Reference_Guide/s3-httpd-v2-mig-mod-include.html) in the RHEL 4 Reference Guide, but it’s barely worth skimming, except for its pointing out that the “Options +Includes” or “Options +IncludesNoExec” directive needs to be enclosed in a <Directory> container (or an .htaccess file) to be effective. That last is something assumed by the Apache doc (we all know that [Options](http://httpd.apache.org/docs/2.2/mod/core.html#options) directives have to be within a <Directory> container, don’t we?), but not spelled out.  
  
Here are the essentials that must be in httpd.conf (for the purpose of this example, we’ll assume you want to enable SSI from the DocumentRoot for a particular virtual host down):
    
    
    <Directory / >
        Options +IncludesNoExec
        AddType text/html .shtml
        AddOutputFilter Includes .shtml 
    </Directory>

Note that IncludesNoExec is used in the example, as the preferred option from a security standpoint. While Includes allows execution of CGI scripts, IncludesNoExec does not, and as a result exposes one less vector for attack. See [Security Tips - Apache HTTP Server: Server Side Includes](http://httpd.apache.org/docs/2.2/misc/security_tips.html#ssi) for more on the security considerations involved.

Thanks to Patrik Stjernquist of the Unix support team for working through this with me in the real world.

Copyright 2004-2019 Philip Lembo
