title: Tweaks before tweaks for Fedora 20
link: https://onemoretech.wordpress.com/2014/05/15/tweaks-before-tweaks-for-fedora-20/
author: phil2nc
description: 
post_id: 7637
created: 2014/05/15 20:32:55
created_gmt: 2014/05/16 00:32:55
comment_status: closed
post_name: tweaks-before-tweaks-for-fedora-20
status: publish
post_type: post

# Tweaks before tweaks for Fedora 20

The Gnome developers just keep moving the target on me. All I wanted to do was see icons on my context menus.  You use to be able to just toggle a couple of keys using gsettings. Now you have to overwrite a whole key 
    
    
    gsettings set org.gnome.settings-daemon.plugins.xsettings overrides "{'Gtk/ButtonImages': , 'Gtk/MenuImages': }"
    

(the keys you used to toggle were menus-have-icons and buttons-have-icons under org.gnome.desktop.interface, but they've been stripped out of the schema).

Copyright 2004-2019 Philip Lembo
