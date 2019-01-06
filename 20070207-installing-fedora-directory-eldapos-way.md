title: Installing Fedora Directory eldapo's way
link: https://onemoretech.wordpress.com/2007/02/07/installing-fedora-directory-eldapos-way/
author: lembobro
description: 
post_id: 743
created: 2007/02/07 15:15:00
created_gmt: 2007/02/07 15:15:00
comment_status: open
post_name: installing-fedora-directory-eldapos-way
status: publish
post_type: post

# Installing Fedora Directory eldapo's way

A colleague (the infamous [Gary Utz](http://garyutz.com/), “Worlds Greatest SysAdmin”) has been asked to install Fedora Directory on a Red Hat Enterprise 3 VMWare guest, and needs some guidance on how to approach it. Since he’s been my lifeline in more tight spots than I can remmember, there wasn’t any question that I would help.

So here, for both him and my vast Internet audience (both of you), is my own take on how to install Fedora Directory on Red Hat Enterprise Linux.

**Note to The Experienced**  
First, if you happen to be an experienced Netscape/Sun Directory admin, keep in mind that the Red Hat team has been through 4 minor version updates since the purchase of Netscape Directory 6. There **are** differences in the Red Hat product that you should keep an eye out for.

#### System Minimums

Minimum system requirements to install and run Fedora Directory are simple. First, although you can try to compile from source for other platforms, at the moment binary packages are only available in rpm format for [Red Hat Enterprise](http://www.redhat.com) and [Fedora Linux](http://fedora.redhat.com). As a RHEL clone, [CentOS](http://www.centos.org) works fine too and is highly recommended at least for test environments (it’s what I use in my home lab). You’ll need at least 1 Gb RAM and 1.5 Gb swap. CPU should be above 1 GHz. Dual core, or dual CPUs, are better than single core. Like all LDAP servers, FDS is a cycle hog. The software itself needs about 300 Mb of space when it first installs, last time I checked, but I’d give it at least 1 Gb because once you start running you’re going to need it for the database files.

#### Get the Software

To begin, you need to download the appropriate rpm from [Fedora Directory Project Download](http://directory.fedora.redhat.com/wiki/Download). The latest as of this writing is v1.0.4, and is available for every Red Hat platform starting with Fedora Core 2/RHEL 3 and up to Fedora Core 6. Starting with Fedora Core 4 there is also a version for x86_64. For Red Hat Enterprise 3, you need to use the Fedora Core 2/RHEL 3 version, for Red Hat Enterprise 4 the Fedora 3/RHEL4 version and so on.

These rpms all install to /opt. Sorry, but that’s how it is. The next version (1.0.5?) may change that to an install into the base filesystem in accordance with the latest “Filesystem Hierarchy Standard” specification. For more, see the the notes on [FHS Packaging](http://directory.fedora.redhat.com/wiki/FHS_Packaging). For now, DO NOT try to change this by recompiling with the srpm. It won’t work. Believe me, I’ve tried.

#### Installing the RPM

Before installing the rpm, you’ll need to check on a couple of major system dependencies and install the required software, these are:

1\. Red Hat’s version of the Apache web server (use Red Hat’s rpm for `httpd-server`).

2\. Sun’s Java 1.4 or above (I use Sun’s J2SE SDK 1.5 rpm for this, off [java.sun.com](http://java.sun.com), which installs to /usr/java/jdk1.5.0_x). You can use the alternatives system for configuring Java (see [my article](http://www.lembobrothers.com/~philip/articles/fc008.html) on how to do this).

Installing the rpm is as easy as doing a

`rpm -Uvh fedora-ds-1.0.4-1.RHEL3.i386.opt.rpm`

to install the latest version for Red Hat 3, for example.

This will put the setup binaries and utilities under /opt/fedora-ds.

#### Gather Further Requirements

Next, you need to go over to /opt/fedora-ds and execute the `idsktune` utility as root in order to determine what needs to be done in preparation for setup.

Pay close attention to what it reports. I would recommend executing like this, `idsktune >idsktune.log` so that you can scroll through the output in a text editor.

Take care of the package dependancies first. Most should be easily cured with up2date (or if you’re blessed with installing on [CentOS](http://www.centos.org) or [Fedora Core](http://fedora.redhat.com), yum).

In addition to some additional software, you will probably also need to make some kernel configuration changes.

Everything I’m about to say on that, and more, is contained in an article on [Peformance Tuning](http://directory.fedora.redhat.com/wiki/Performance_Tuning) up on the Fedora Directory Wiki, which I consider essential reading.

At a miniumum you’re going to want/need to:

1\. Increase the number of local ports available with

`echo "net.ipv4.ip_local_port_range = 1024 65000" >> /etc/sysctl.conf`

and running `/sbin/sysctl -p` to effect the change.

2\. Make the following changes to the number of available files and file descriptors available:

`echo "fs.file-max = 64000" >> /etc/sysctl.conf`  
`echo "* soft nofile 8192" >> /etc/security/limits.conf`  
`echo "* hard nofile 8192" >> /etc/security/limits.conf`

Effect these changes by a `sysctl -p` and a `ulimit -n 8192`.

#### Running Setup

Do this with a `/opt/fedora-ds/setup/setup` as root.

Before getting into the details of how to respond to the prompts, here are some quick design pointers that may be of some help in getting the overall picture:

1\. Red Hat Directory, like it’s predecessors from Netscape and Sun, consists of two parts, an Administration Server and at least one Directory Server. The Administration Server provides access to the Directory environment via the Directory Console, a gui managment utility that connect over http on a custom port. It stores its configuration in the first Directory installed. Red Hat has modified the code so that the Admin Server now uses the system httpd binary and system Java.
* I used to set up the initial Directory instance on a non-standard port and make it the configuration directory for that machine. This allowed me to start, stop, delete and create additional user and application directory instances using the gui console, which can be a real time saver for a neophyte. In the interests of simplicity I now put the initial instance on port 389 and let it serve double-duty as my primary user directory. 

2\. For clarity I also used a function-based directory instance naming scheme, “slapd-[hostname]-admin” for the Administration Server directory and “slapd-[hostname]-user”, for first Master user directory if these are separate. This is alot more descriptive than the “slapd-[hostname]1”, the default. Where there’s only one directory instance on the box (which is how I usually set things up nowadays), I just leave off the “-admin” or “-user” qualifier.

3\. Apart from the above, the defaults presented by the installer are actually pretty reasonable.

#### Step-by-Step

The Fedora Directory installer is still (thank God) curses based. That means you don’t need to fire up X to use it, and the install proceeds pretty briskly along without the usual hesitation (and smearing) that those of us who have to install the latest Sun and Oracle directories have to deal with (there is actually a way to do both of the latter from the command line, but the interfaces are … clumsy).

Copyright 2004-2019 Philip Lembo
