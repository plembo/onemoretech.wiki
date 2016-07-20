title: OpenDJ Cheat Sheet
link: https://onemoretech.wordpress.com/2012/03/29/opendj-cheat-sheet/
author: lembobro
description: 
post_id: 2371
created: 2012/03/29 15:32:02
created_gmt: 2012/03/29 19:32:02
comment_status: closed
post_name: opendj-cheat-sheet
status: publish
post_type: post

# OpenDJ Cheat Sheet

I love this product. Following is my [OpenDJ](http://opendj.forgerock.org/) Cheat Sheet. This is a Work in Progress, but I needed to have it available for my own purposes. Hope others find it useful. 

##  OpenDJ Cheat Sheet

### Introduction

The examples below are all done at the command line. Many of the configuration changes shown below can also be done using an LDAP editor like [Apache Directory Studio](http://directory.apache.org/studio/) or using an LDIF file and ldapmodify. When setting up a new OpenDJ server I usually create a system opendj user and group to own the instance. Unfortunately, as a pure Java app OpenDJ has to be run as root in order to listen on standard LDAP ports 389 and 636 (LDAPS). I get around this by using the server's own firewall to redirect traffic coming in over ports 389 and 636 to ports above 1000 on my server (usually ports 1389 and 1636). See my [Using iptables to redirect LDAP ports](http://onemoretech.wordpress.com/2013/02/27/using-iptables-to-redirect-ldap-ports/) for a way to avoid running OpenDJ as root while still serving up access over port 389 and 636. 
    
    
    [root@test1 opendj]# pwd
    /opt/opendj
    [root@test1 opendj]# ls
    ds-user1  OpenDJ-2.4.5.zip
    [root@test1 opendj]# chown -R root:opendj ds-user1
    [root@test1 opendj]# chmod g+rwx ds-user1
    [root@test1 opendj]# chmod -R g+rw ds-user1
    [root@test1 opendj]# ls -l
    total 17700
    drwxrwx--- 18 opendj opendj     4096 Feb 20 18:20 ds-user1
    -rw-r--r--  1 opendj opendj   18092296 Mar 21 11:15 OpenDJ-2.4.5.zip
    [root@test1 ds-user1]#
    

Full documentation can be found in the [OpenDJ Administration Guide](http://opendj.forgerock.org/doc/admin-guide/index.html). The documentation is actually quite good, although like most technical doc it could use more "real life" examples. You can never have too many examples. When using command line utilities you will be making constant reference to the companion [Configuration Reference](http://opendj.forgerock.org/opendj-server/configref/index.html). The examples given below assume that the $DSHOME environment variable is set to the directory server's installation path. 

### OpenDJ dsconfig utility help

The main command line utility used in configuring OpenDJ is dsconfig. Several levels of help are available from the utility itself. 
    
    
    dsconfig --help

This provides a basic list of help topics. 
    
    
    dsconfig --help-core-server

Provides a more in-depth listing of sub commands and options to be used in managing core server settings. Note that some options are set by default. For example, the bindDN property ("-D") is assumed to be "cn=Directory Manager". You can avoid having to enter the bindPassword ("-w") by creating a text file that contains the password in clear text. Having done this you can use the "-j" option to point to that file, for example "-j $HOME/etc/pwd.txt". The utility also has a menu driven interactive mode that may be more efficient to use when doing initial setup of a directory server, this can be invoked with: 
    
    
    dsconfig

the utility will prompt for all required information. 

### Starting and Stopping a Directory Instance

#### Starting an instance

Execute "$DSHOME/bin/ds-start". 

#### Stopping an instance

Execute "$DSHOME/bin/ds-stop". 

#### Getting instance status
    
    
    $DSHOME/bin/status

Follow the prompts: 
    
    
    [opendj@test1 ~]$ $DSHOME/bin/status
    
    >>>> Specify OpenDS LDAP connection parameters
    
    Administrator user bind DN [cn=Directory Manager]: 
    
    Password for user "cn=Directory Manager": 
    
              --- Server Status ---
    Server Run Status:        Started
    Open Connections:         1
    
              --- Server Details ---
    Host Name:                test1.myco.com
    Administrative Users:     cn=Directory Manager
    Installation Path:        /opt/opendj/ds-user1
    Version:                  OpenDJ 2.4.5
    Java Version:             1.6.0_30
    Administration Connector: Port 5444 (LDAPS)
    
              --- Connection Handlers ---
    Address:Port : Protocol               : State
    -------------:------------------------:---------
    --           : LDIF                   : Disabled
    0.0.0.0:161  : SNMP                   : Disabled
    0.0.0.0:1389 : LDAP (allows StartTLS) : Enabled
    0.0.0.0:1636 : LDAPS                  : Enabled
    0.0.0.0:1689 : JMX                    : Disabled
    
              --- Data Sources ---
    Base DN:     dc=example,dc=com
    Backend ID:  userRoot
    Entries:     1
    Replication: Disabled
    
    [opendj@test1 ~]$ 
    

### Configuring Directory Access and Performance

#### Making the lookthrough limit unlimited
    
    
    dsconfig set-global-configuration-prop \
    --set lookthrough-limit:0 \
    -h localhost \
    -p 5444 \
    -w ********** \
    -X \
    -n 
    

To confirm the change was made use 
    
    
    dsconfig get-global-configuration-prop -h localhost 
    -p 5444 -j $HOME/etc/pwd.txt -X -n

Note that in this example I'm using a password file rather than entering it on the command line. 

#### Changing the search entries limit
    
    
    dsconfig set-global-configuration-prop \
    --set size-limit:25000 \
    -h localhost \
    -p 5444 \
    -w ********** \
    -X \
    -n 
    

####  Changing the search time limit
    
    
    dsconfig set-global-configuration-prop \
    --set time-limit:5 m \
    -p 5444 \
    -j $HOME/etc/pwd.txt \
    -X \
    -n 
    

Note the value for the time limit is expressed in minutes. To express it in seconds you would use the value "300 s". On getting the property value you'll see that the utility shows it in minutes. Here again the command uses a password file ("pwd.txt" in the user's home directory), the hostname has also been left off -- leaving the program to default to the installation hostname. This is the minimal syntax allowed, and will be used in the remaining examples. 

#### Turning schema checking on/off

You may need to turn off schema checking to get legacy data loaded into the directory. If you do turn it off, I recommend you turn it back on as soon as practicable. To turn off schema checking: 
    
    
    dsconfig set-global-configuration-prop \
    --set check-schema:false \
    -p 5444 \ 
    -j $HOME/etc/pwd.txt \
    -X \
    -n 
    

To turn it back on just change the value of "check-schema" to "true". Seeing the state of this value (and others like it) requires invoking the "advanced" option for "get-global-configuration-prop", thus: 
    
    
    disconfig --advanced set-global-configuration-prop \
    -p 5444 \
    -j $HOME/etc/pwd.txt \
    -X \
    -n
    

#### Turning syntax checking on/off

Syntax checking was first introduced with Directory Server Enterprise Edition. It did not exist in Netscape/iPlanet/Sun directories prior to version 6. Having it enabled can present a major challenge for an initial data load or in subsequent exchanges of data between different directories. To turn off syntax checking: 
    
    
    dsconfig set-global-configuration-prop \
    --set invalid-attribute-syntax-behavior:warn \
    -p 5444 \ 
    -j $HOME/etc/pwd.txt \
    -X \
    -n 
    
    
    
    dsconfig set-global-configuration-prop \
    --set single-structural-objectclass-behavior:warn \
    -p 5444 \ 
    -j $HOME/etc/pwd.txt \
    -X \
    -n 
    

Note that the first command will allow attributes to be populated with "illegal" values (at least from a strict schema compliance perspective). The second command does the same for situations where multiple structural object classes are added to or exist in an entry. To turn these "features" back on just change the value for "invalid-attribute-syntax-behavior" and/or "single-structural-objectclass-behavior" to "reject". 

#### Allowing pre-encrypted passwords

OpenDJ's default password policy settings will cause it to reject any entry in an LDIF When trying to load an LDIF that includes the standard UUEncoded hash as the value for userPassword. To get around this set the "allow-pre-encoded-passwords" property to "true". 
    
    
    dsconfig --help-user-management
    
    
    dsconfig list-password-policies -p 5444 -j $HOME/etc/pwd.txt -X -n
    
    
    dsconfig get-password-policy-prop \
    --policy-name "Default Password Policy" \
    --advanced \
    -p 5444 -j $HOME/etc/pwd.txt -X -n