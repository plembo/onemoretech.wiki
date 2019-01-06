title: Virtual Machines and usbfs
link: https://onemoretech.wordpress.com/2009/01/05/virtual-machines-and-usbfs/
author: lembobro
description: 
post_id: 406
created: 2009/01/05 08:21:42
created_gmt: 2009/01/05 08:21:42
comment_status: open
post_name: virtual-machines-and-usbfs
status: publish
post_type: post

# Virtual Machines and usbfs

Some time ago I [wrote a post](http://eldapo.lembobrothers.com/2008/08/19/palm-sync-to-outlook-on-a-vmware-guest/) on getting Palm sync to work in a Windows guest on a CentOS/RedHat Enterprise host. Ironically, the [main source](http://ubuntuforums.org/archive/index.php/t-294820.html) for that article was the [Ubuntu Forum](http://ubuntuforums.org): proving that Linux is, after all, still Linux, no matter who distributes it. Since moving to [Ubuntu](http://www.ubuntu.com) Intrepid Ibex (8.10), I’ve found this needs some updating.

While under Hardy Heron (8.04) inserting the following line in mountkernfs.sh, at a point just after the /proc filesystem is mounted (note line continuation character is for this narrow column space only, in real life this would all be on one line)

`domount usbfs "" /proc/bus/usb usbdevfs -onoexec,nosuid,nodev,  
devgid=46, devmode=664`

under Intrepid, what’s needed is the following line in /etc/fstab

`none /proc/bus/usb usbfs devgid=46,devmode=666 0 0</code

to cause the deprecated usbfs filesystem, relied upon by some virtualization software (VMware and VirtualBox, to name two) for usb connectivity, to be automatically mounted.

(Note gid 46 is the plugdev group)

Picked up this update from [here](http://ubuntuforums.org/archive/index.php/t-946268.html).

Note: For making Palm sync work with a virtualized Win XP machine, all I had to do was add the line detailed above to my /etc/fstab. It turns out that a “blacklist visor” statement is already included in /etc/modprobe.d/libpisock9 for Ubuntu 8.10 (don’t think it was under 8.04). Of course, I already had added the necessary `usb.generic.SkipSetConfig = "TRUE"` to my .vmx file.

Copyright 2004-2019 Philip Lembo
