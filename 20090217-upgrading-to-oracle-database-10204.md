title: Upgrading to Oracle Database 10.2.0.4
link: https://onemoretech.wordpress.com/2009/02/17/upgrading-to-oracle-database-10204/
author: lembobro
description: 
post_id: 375
created: 2009/02/17 21:22:01
created_gmt: 2009/02/17 21:22:01
comment_status: open
post_name: upgrading-to-oracle-database-10204
status: publish
post_type: post

# Upgrading to Oracle Database 10.2.0.4

Just started setting up a new test instance of the latest [Oracle Identity Manager](http://www.oracle.com/technology/products/id_mgmt/oxp/index.html) (version 9.1.0.1). This requires [Oracle Database 10g](http://www.oracle.com/technology/products/database/oracle10g/index.html) version 10.2.0.4 on any platform.

Since the distribution images from Oracle still ship with 10.2.0.1, that means I’ve got to install the latest mega-patchset: which happens to be **6810189**. This is a nearly 1 Gb file when compressed. Before unzipping I installed a fresh copy of 10.2.0.1 on a fully updated [CentOS 4.7](http://www.centos.org) virtual machine following [this](http://eldapo.lembobrothers.com/2007/03/29/oracle-database-10g-install-and-upgrade/) “old” procedure.

The only surprise I had during the initial install was an error message to the effect that the installer couldn’t find `libaio`. I did a “yum install” and pulled that down (this VM had been used to host 10g previously, so it should have already had all the prereq software on it). After installing the library, it continued to bark at me about the version on the machine (which was newer than what the installer was looking for), so I just did a user verify and had it continue.

After installing the database I shut it down (along with emctl, isqlplusctl and lsnrctl) and then turned to the patchset. After unzipping it, I ran the installer and responded to the usual prompt to run root.sh in order to reset permissions on the installation. Once the installer was done I restarted lsnrctl.

The final task is to run the dbua (DataBase Upgrade Assistant) to complete the upgrade. This runs for a long time, but saves a lot of easy to miss steps that would be required for a manual upgrade. Which makes it worth every minute.

Copyright 2004-2016 Philip Lembo
