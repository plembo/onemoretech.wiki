title: pfSense firewall router
link: https://onemoretech.wordpress.com/2014/11/21/pfsense-firewall-router/
author: phil2nc
description: 
post_id: 8868
created: 2014/11/21 10:25:17
created_gmt: 2014/11/21 15:25:17
comment_status: closed
post_name: pfsense-firewall-router
status: publish
post_type: post

# pfSense firewall router

The new [pfSense](https://www.pfsense.org) firewall/router has been in service since Monday. A pic below.  ![my-pfsense-router](https://onemoretech.files.wordpress.com/2014/11/my-pfsense-router.jpg?w=300) The new unit is 2nd from left. This was taken on Monday. The basic hardware is the same as the $500 [VK-T40E](http://store.pfsense.org/VK-T40E/) from the [pfSense Store](http://store.pfsense.org), except without the support or expert fine tuning of the configurtion. Oh, and the case for mine is black (I tried both black and red but found the black did a better job of dissipating heat -- not sure why). Full specs: [PC Engines APU1c4](http://www.pcengines.ch/apu1c4.htm) [MyDigitalSSD Super Boot Drive SATA III 32Gb mSATA](http://www.amazon.com/gp/product/B00KBZO63Q/ref=oh_aui_search_detailpage?ie=UTF8&psc=1) [Atheros 9280 mPCI-e WLAN Card](http://www.amazon.com/gp/product/B00ENECHZ0/ref=oh_aui_search_detailpage?ie=UTF8&psc=1) [Enclosure 3 LAN, USB, Black](http://www.mini-box.com/Enclosure-1d2-Alix-2-blk) 2x [Wireless Antenna SMA reverse +5dBi](http://www.mini-box.com/Wireless-Antenna-SMA-reverse-5dBi) 2x [Cable I-PEX reverse SMA](http://www.mini-box.com/Wireless-Pigtail-Antenna-PIGSMA-Triband) [PfSense 2.1.5 RELEASE](https://blog.pfsense.org/?p=1401) [24W Power Adapter](http://www.mini-box.com/24w-12v-2A-AC-DC-Power-Adapter) Total cost was only around $250, but many uncompensated hours were put into the configuration, so the real "cost" was probably close to the pfSense Store version -- except without the year's worth of support. In addition to the services that ship with pfSense I added the BIND package so the firewall could become the new primary name server for our home network. The stock DHCP server hands out IP addresses to internal clients on both the wired and wireless networks. The unit is also configured as a wireless acess point using the add-on Atheros card. The main point of this, of course, is to finally have a firewall in place that will get regular security updates. In my opinion the lack of updates for all but the newest (at any given time) consumer devices is a huge problem. The only practical alternative to rolling your own along the lines I did here would be to go out and buy new hardware every year. Even then there's no guarantee that updates for new devices will be forthcoming in a reasonable amount of time, if at all.

Copyright 2004-2019 Philip Lembo
