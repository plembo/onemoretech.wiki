title: phpldapadmin 1.2.2 config
link: https://onemoretech.wordpress.com/2011/12/22/phpldapadmin-1-2-2-confi/
author: lembobro
description: 
post_id: 1884
created: 2011/12/22 18:08:49
created_gmt: 2011/12/22 22:08:49
comment_status: closed
post_name: phpldapadmin-1-2-2-confi
status: publish
post_type: post

# phpldapadmin 1.2.2 config

This is the latest (1.2.2) version of [phpldapadmin](http://phpldapadmin.sourceforge.net/wiki/index.php/Main_Page), released 2011-10-27. Following is my minimalist config file for the home network.  Comments except for the very top have been stripped to show what a passably working config would look like. Still missing the "Simple Search" form that got dropped in the transition from 1.1.0.7 to 1.2.x (I've made a feature request to have it restored). 
    
    
    <?php
    
    custom->appearance['hide_template_warning'] = true;
    $config->custom->appearance['friendly_attrs'] = array(
            'facsimileTelephoneNumber' => 'Fax',
            'gid'                      => 'Group',
            'mail'                     => 'Email',
            'telephoneNumber'          => 'Telephone',
            'uid'                      => 'User ID',
            'userPassword'             => 'Password'
    );
    
    $servers = new Datastore();
    
    // Casalembo Directory
    $servers->newServer('ldap_pla');
    $servers->setValue('server','name','Family Directory');
    $servers->setValue('server','host','ldap.example.com');
    $servers->setValue('server','port',389);
    $servers->setValue('server','base',array('dc=example,dc=com'));
    $servers->setValue('login','auth_type','cookie');
    $servers->setValue('login','bind_id','');
    $servers->setValue('login','bind_pass','');
    $servers->setValue('server','tls',false);
    
    $servers->setValue('appearance','password_hash','ssha');
    $servers->setValue('login','attr','uid');
    $servers->setValue('login','fallback_dn',true);
    //$servers->setValue('login','class',null);
    $servers->setValue('server','read_only',false);
    $servers->setValue('appearance','show_create',true);
    
    $servers->setValue('login','anon_bind',true);
    $servers->setValue('custom','pages_prefix','custom_');
    $servers->setValue('unique','attrs',array('mail','uid'));
    $servers->setValue('unique','dn',null);
    $servers->setValue('unique','pass',null);
    
    $servers->setValue('server','visible',true);
    $servers->setValue('login','timeout',30);
    $servers->setValue('server','branch_rename',false);
    $servers->setValue('server','custom_sys_attrs',array('passwordExpirationTime','passwordAllowChangeTime'));
    $servers->setValue('server','custom_attrs',array('nsRoleDN','nsRole','nsAccountLock'));
    $servers->setValue('server','force_may',array('uidNumber','gidNumber','sambaSID'));
    
    ?>

Copyright 2004-2016 Philip Lembo
