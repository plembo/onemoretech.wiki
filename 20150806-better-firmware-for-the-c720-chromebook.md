title: Better firmware for the C720 Chromebook
link: https://onemoretech.wordpress.com/2015/08/06/better-firmware-for-the-c720-chromebook/
author: phil2nc
description: 
post_id: 9999
created: 2015/08/06 19:04:59
created_gmt: 2015/08/06 23:04:59
comment_status: closed
post_name: better-firmware-for-the-c720-chromebook
status: publish
post_type: post

# Better firmware for the C720 Chromebook

Acer's [C720 Chromebook](http://www.chromium.org/chromium-os/developer-information-for-chrome-os-devices/acer-c720-chromebook) is my favorite armchair computing platform -- at least since I installed [Fedora](https://getfedora.org) on it [last May](https://onemoretech.wordpress.com/2014/05/15/fedora-20-on-the-acer-c720/). Well, now it's even better: it has been reflashed with the most excellent custom firmware from [John Lewis](https://johnlewis.ie/custom-chromebook-firmware/rom-download/).  Updating the Chromebook's firmware with Mr. Lewis's custom ROM couldn't be easier: he provides a simple script shell script that verifies the hardware you're using and then installs the appropriate ROM for that machine. Google's decision to use open source [coreboot](http://www.coreboot.org/Welcome_to_coreboot) with a [SeaBIOS](http://www.coreboot.org/SeaBIOS) payload (the same BIOS used by the [KVM hypervisor](http://www.linux-kvm.org/page/Main_Page)) as the firmware for its Chromebook hardware provided the opportunity for independent developers to create custom ROMs that could be loaded in place of Google's own, essentially turning the device into a good, old-fashioned laptop able to run any Linux distribution (or Windows). Given that opening, John Lewis has created firmwares for over a dozen Chromebook models. While I'd been able to upgrade my C720 over-the-wire using Fedora's fedup utility, its custom Google firmware prevented booting from a usb stick with any version after Fedora 20. That has complicated system recovery and caused me to put off any thoughts of re-imaging. John Lewis's custom firmware changes all that. After flashing with the latest full version of the firmware I can now boot the latest versions of several distributions, including Fedora 22.

Copyright 2004-2019 Philip Lembo
