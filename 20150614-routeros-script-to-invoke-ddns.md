title: RouterOS script to invoke DDNS
link: https://onemoretech.wordpress.com/2015/06/14/routeros-script-to-invoke-ddns/
author: phil2nc
description: 
post_id: 9815
created: 2015/06/14 23:57:52
created_gmt: 2015/06/15 03:57:52
comment_status: closed
post_name: routeros-script-to-invoke-ddns
status: publish
post_type: post

# RouterOS script to invoke DDNS

One of the nice features of pfSense is that it includes an applet that updates your chosen Dynamic DNS (DDNS) provider with the current external IP of your network. Mikrotik has an experimental module that is supposed to update BIND servers that have dynamic updates turned on, but no DDNS client, leaving those who need this feature to use RouterOS's scripting engine to get the job done.  To say that the [scripting engine](http://wiki.mikrotik.com/wiki/Manual:Scripting) in RouterOS was powerful would be stretching reality a bit too far. I'd say instead that it's "serviceable" in a non-programmer kind of way. As far as I've been able to determine it doesn't have a lot of things you'd want in a programming environment. It doesn't have regular expressions, for example. It does have loops and conditionals, as well as the ability to launch router commands. That puts it on a par with DOS or Windows shell scripting, mostly (you _can_ install perl or python on Windows, where you can extend RouterOS in that way). The end result of my efforts was a script that worked with my domain registrar. I named the file vpn-ddns.rsc as the url that I was most interested in keeping current was my VPN entry point. [code language="bash" gutter="false"] # Set local variables. If you want to update subdomain.example.com, # put in "subdomain" under subdomain and "example.com" in the domain # variable. If you want to update just example.com with no subdomain, # enter in "@" for the subdomain. :local password "9e8tj83lknA7..." :local subdomain "vpn" :local domain "example.com" # Get Public IP /tool fetch url="http://bot.whatismyipaddress.com/" mode=http dst-path=pubIP.txt :local currentIP [/file get pubIP.txt contents] :log info "Current Public IP is:$currentIP" # Update provider's DDNS :local adminurl "https://dynamicdns.park-your-domain.com/update\3Fhost=$subdomain&domain=$domain&password=$password&ip=$currentIP" /tool fetch url=($adminurl) mode=http dst-path=vpn-ddns.xml :log info "DNS Successfully Updated" [/code] This script, with some minor changes, is the same as that presented in a forum post entitled [namecheap.com dynamic dns](http://forum.mikrotik.com/viewtopic.php?t=63738). The primary changes I made were to replace the dummy data with my real Dynamic DNS account info, including the subdomain. I also defined the name of the file that fetch produces when it runs, naming it "vpn-ddns.xml" (the original code output an xml file named for the fetched url).

Copyright 2004-2019 Philip Lembo
