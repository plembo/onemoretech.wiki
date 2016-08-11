title: qemu cheatsheet
link: https://onemoretech.wordpress.com/2011/08/30/qemu-cheatsheet/
author: lembobro
description: 
post_id: 936
created: 2011/08/30 15:28:59
created_gmt: 2011/08/30 19:28:59
comment_status: closed
post_name: qemu-cheatsheet
status: publish
post_type: post

# qemu cheatsheet

This is based on the [howto](http://fedoraproject.org/wiki/How_to_use_qemu) appearing in the [Fedora Project wiki](http://fedoraproject.org/wiki).  Create a new [qemu](http://wiki.qemu.org/Main_Page) image: `
    
    
    qemu-img create -f vmdk test1.img 10G

` (notice this command line creates an image in vmdk, [VMware](http://www.vmware.com), format, for compatibility -- qcow2 is the native format) Install an O/S from CD (or DVD): `
    
    
    qemu -cdrom /dev/cdrom -hda test1.img -boot d -m 512

` Start up an installed O/S: `
    
    
    qemu test1.img -boot c -m 1024

` If no network options are specified qemu will emulate an Intel e1000 PCI network card in user mode that bridges to the host's network interface. User mode will allow outgoing connections from the guest, but blocks incoming ones from outside. There's a nice article on [QEMU Networking](http://en.wikibooks.org/wiki/QEMU/Networking) that shows how to go beyond the defaults, like using TAP interfaces to permit outside access to the guest.

Copyright 2004-2016 Philip Lembo
