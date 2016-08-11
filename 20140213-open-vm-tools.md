title: open-vm-tools
link: https://onemoretech.wordpress.com/2014/02/13/open-vm-tools/
author: phil2nc
description: 
post_id: 7006
created: 2014/02/13 17:14:43
created_gmt: 2014/02/13 22:14:43
comment_status: closed
post_name: open-vm-tools
status: publish
post_type: post

# open-vm-tools

Had occasion to run systemctl "list-unit-files - -type=service" and saw "vmtoolsd enabled", and thought "wha?".  The [Open Virtual Machine Tools](http://open-vm-tools.sourceforge.net/) are an open source release of [VMware](http://www.vmware.com) Tools maintained by the VMware developers. Almost all recent Linux distributions include this software package and service. That includes the Live DVD for Fedora. This is a nice gift to the free software community, and can make the lives of admins like me a bit easier because it means we don't have to take the extra step of installing the proprietary VMware Tools when installing new guests (although I've read that the non-free version is supposed to have features not available in the free one). But if your system isn't going to be a guest on a VMware platform like ESX, Workstation or Player it's just one more unnecessary service to use CPU cycles and memory. 
    
    
    systemctl stop vmtoolsd
    systemctl disable vmtoolsd
    

Now I feel better.

Copyright 2004-2016 Philip Lembo
