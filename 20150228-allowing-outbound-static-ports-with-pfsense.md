title: Allowing outbound static ports with pfsense
link: https://onemoretech.wordpress.com/2015/02/28/allowing-outbound-static-ports-with-pfsense/
author: phil2nc
description: 
post_id: 9413
created: 2015/02/28 15:02:24
created_gmt: 2015/02/28 20:02:24
comment_status: closed
post_name: allowing-outbound-static-ports-with-pfsense
status: publish
post_type: post

# Allowing outbound static ports with pfsense

Someone here had to set up a VPN connection using [Logmein Hamachi](https://secure.logmein.com/products/hamachi/), but kept getting timed out due to the software switching to a relay server. Remedy follows.  A quick search of the [Hamachi](http://community.logmein.com/t5/Hamachi/bd-p/Hamachi) support forum revealed [the solution](http://community.logmein.com/t5/Hamachi/Hamachi-PfSense-firewall/td-p/60454) to this problem. Like many VPN services, Logmein Hamachi likes to communicate using static ports. But by default [pfSense](https://www.pfsense.org) automatically randomizes all outgoing port traffic, to reduce the risk of internal hosts being identified by outsiders. While pfSense's behavior is reasonable, if you need to use a VPN service like Logmein Hanachi you're going to have to change that default behavior. The way to do that is outlined in the pfSense wiki [here](https://doc.pfsense.org/index.php/Static_Port). Basically the procedure described requires going into Firewall... NAT, selecting "Manual Outbound NAT rule generation" and hitting save. Then you need to select the particular rule that needs to be set to static, for example "Auto created rule - LAN to WAN", and hit edit. Once in the rule, check the "Static-port" box under "Translation", and save to commit.

Copyright 2004-2019 Philip Lembo
