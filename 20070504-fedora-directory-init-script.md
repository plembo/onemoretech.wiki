title: Fedora Directory init script
link: https://onemoretech.wordpress.com/2007/05/04/fedora-directory-init-script/
author: lembobro
description: 
post_id: 715
created: 2007/05/04 16:50:00
created_gmt: 2007/05/04 16:50:00
comment_status: open
post_name: fedora-directory-init-script
status: publish
post_type: post

# Fedora Directory init script

Here’s a very basic example, ripped off from Red Hat’s script for OpenLDAP. After creating this in /etc/init.d (I usually call the file “nsslapd”), add and enable it using chkconfig.

`
    
    
    #!/bin/bash
    #
    # processname: ns-slapd
    # nsslapd  Start and stop Fedora Directory
    # chkconfig: - 38 62
    # description: Script to control Fedora Directory server
    # Derived from /etc/init.d/ldap, 

Copyright by Red Hat, Inc.
    #
    DSHOME=/opt/fedora-ds
    HOST=myhost
    function start() {
            # Start daemons
            $DSHOME/slapd-$HOST/start-slapd
            $DSHOME/start-admin
    }
    #
    function stop() {
            # Stop daemons.
            $DSHOME/stop-admin
            $DSHOME/slapd-$HOST/stop-slapd
    }
    # See how we were called.
    case "$1" in
        start)
            start
            ;;
           stop)
           stop
            ;;
        restart)
          stop
          start
            ;;
    esac

Copyright 2004-2016 Philip Lembo
