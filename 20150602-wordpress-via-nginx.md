title: WordPress via Nginx
link: https://onemoretech.wordpress.com/2015/06/02/wordpress-via-nginx/
author: phil2nc
description: 
post_id: 9734
created: 2015/06/02 15:07:51
created_gmt: 2015/06/02 19:07:51
comment_status: closed
post_name: wordpress-via-nginx
status: publish
post_type: post

# WordPress via Nginx

A few years ago I would never have recommended using [Nginx](http://nginx.org/) with [WordPress](https://wordpress.org). But Nginx, the PHP-FPM server and WordPress have all matured and become positively stable over the last few years. Times change.  I'm not going to lecture here. People can go out and research the pros and cons of [Nginx vs. Apache](https://duckduckgo.com/?q=nginx+vs+apache&ia=qa) on their own. Assuming you've decided to use Nginx (or someone else has made that decision for you, it turns out that getting Nginx to serve up WordPress is pretty easy. In fact most installations only need a single line added to the typical generic configuration. Note that mine was a very simple setup, a single subdirectory based blog. For more complex scenarios, checkout the [Nginx Community: WordPress](http://wiki.nginx.org/Wordpress) page. Of course you'll need to make sure you've got a php server like [PHP-FPM](http://php.net/manual/en/install.fpm.php) up and running first. For a nice description of all the pieces, look [here](http://www.binarytides.com/install-nginx-php-fpm-centos/). While the example platform is [RHEL 6.4](http://www.redhat.com/en/technologies/linux-platforms/enterprise-linux), the nginx and php-fpm configurations are pretty generic. There's a more detailed series of articles [in the Rackspace Knowledge Center](http://www.rackspace.com/knowledge_center/article/installing-nginx-and-php-fpm-setup-for-nginx) for an example Debian system. Note that as a WordPress old-timer I usually create my database, database user and database permissions ahead of time. This is the magic line to embed in your Nginx server block(s): 
    
    
    try_files $uri $uri/ /index.php?q=$uri&$args;
    

Here it is in context: 
    
    
        server {
            listen              443 ssl;
            server_name         www.example.com;
            root                /var/www/html;
            ssl                 on;
            ssl_certificate     /etc/pki/tls/certs/example.crt;
            ssl_certificate_key /etc/pki/tls/private/example.key;
            ssl_protocols       TLSv1 TLSv1.1 TLSv1.2;
            ssl_ciphers         HIGH:!aNULL:!MD5;
            error_log           /var/log/nginx/ssl_error.log;
            access_log          /var/log/nginx/ssl_access.log  main;
            include             /etc/nginx/default.d/*.conf;
            location / {
                autoindex on;
                try_files $uri $uri/ /index.php?q=$uri&$args;
            }
       }
    

NOTE: If you're running a distribution in the Red Hat Family (Red Hat Enterprise, CentOS, Fedora), you'll find that permissions on some system folders have been set with the assumption that the local web server is Apache. For example, the subfolders under /var/lib/php. For some applications to work correctly you will need to switch nginx for apache. So instead of root:apache being the owner of /var/lib/php/session, it will need to be root:nginx. I _do not_, however, recommend running nginx as the apache user, as that could result in unanticipated issues.

Copyright 2004-2019 Philip Lembo
