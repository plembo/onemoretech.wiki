title: Learning Oracle Access Manager
link: https://onemoretech.wordpress.com/2010/12/20/learning-oracle-access-manager/
author: lembobro
description: 
post_id: 96
created: 2010/12/20 15:50:22
created_gmt: 2010/12/20 15:50:22
comment_status: open
post_name: learning-oracle-access-manager
status: publish
post_type: post

# Learning Oracle Access Manager

Among the many neglected items on my task list is one reminding me to learn Oracle’s [Access Manager](http://www.oracle.com/us/products/middleware/identity-management/oracle-access-manager/index.html) (OAM) product.

Some notes on documentation and downloads follow after the jump.  
  
OAM is a Single Sign-On (SSO) solution acquired by Oracle with its takeover of Oblix. In the last 10g version (10.1.4.3.0) it is usually installed along with its companion Identity Manager, WebPass and Policy Manager (actually the latter two are installed before Access Manager) products. Agents called WebGates sit on remote web servers to intercept connections to protected urls.

The documentation for OAM 10g version can be found [here](http://download.oracle.com/docs/cd/E15217_01/index.htm).

The latest version, OAM 11g, has been re-written as a J2EE program (the original Oblix product was written in C++) to run on Oracle’s [Weblogic 11g](http://www.oracle.com/technetwork/middleware/weblogic/overview/index.html) application server.

Major changes in OAM 11g are covered best in [this](http://onlineappsdba.com/index.php/2010/09/01/changes-in-oracle-access-manager-11g-r1-11113/) article up on the [Online Apps DBA](http://onlineappsdba.com) site.

Some other good articles related to the product:

[Step-by-Step Installation of OAM, OIM, etc](http://onlineappsdba.com/index.php/2010/08/05/oracleidm-11g-step-by-installation-of-oam-oim-oaam-oapm-oin-111130-part-i-load-schema/) is a series of articles on installing [11g Fusion Middleware](http://www.oracle.com/us/products/middleware/index.html) components including OAM.

[Agents in OAM 11g WebGate](http://onlineappsdba.com/index.php/2010/09/09/agents-in-oam-11g-webgate-10g11g-ossomod_osso-accessgate-idm-domain-agent-aka-pep-policy-enforcement-points/)

OAM 11g is part of the latest Oracle Access and Identity Management mega-download, found [here](http://www.oracle.com/technetwork/middleware/downloads/oid-11g-161194.html).

A major prerequisite to installing OAM 11g is Oracle’s Weblogic 11g, here’s [the link](http://download.oracle.com/otn/nt/middleware/11g/wls1033_generic.jar) to the latest generic version suitable for running on 64-bit Linux.

Omnibus documentation for 11g Identity Management, including OAM, is [here](http://download.oracle.com/docs/cd/E14571_01/im.htm).

Weblogic 11g documentation is [here](http://www.oracle.com/us/products/middleware/index.html).

Copyright 2004-2016 Philip Lembo
