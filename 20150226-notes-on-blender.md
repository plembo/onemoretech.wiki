title: Notes on Blender
link: https://onemoretech.wordpress.com/2015/02/26/notes-on-blender/
author: phil2nc
description: 
post_id: 9378
created: 2015/02/26 17:14:10
created_gmt: 2015/02/26 22:14:10
comment_status: closed
post_name: notes-on-blender
status: publish
post_type: post

# Notes on Blender

[Blender](http://www.blender.org/) is a professional class 3D animation software that's open source and completely free. Some notes below on using it with [Fedora](http://getfedora.org) 21\.  Installation First of all, don't use the Fedora package for Blender if you want to do video editing with it. For legal reasons, the build of the software that comes with the package is not compiled to use the standard full-featured [ffmpeg](https://www.ffmpeg.org/) utility for video playback and format conversion. As a result it won't work as a video editor for formats like .mov, .mp4, etc. Fortunately, installing and maintaining Blender on Fedora is simple and straightforward. Just download the latest stable binary archive from [here](http://www.blender.org/download/) and then unarchive to somewhere accessible to all your users, like /opt/blender. For Gnome Shell desktops put a blender.desktop file like this under /usr/share/applications: [code language="bash" gutter="false"] [Desktop Entry] Name=Blender Comment=3D Modelling Editor Exec=blender Type=Application Icon=blender.png Terminal=false StartupNotify=false Categories=AudioVideo;VideoModelling; [/code] Copy the blender.png icon from /opt/blender/icons/48x48/apps to /usr/share/pixmaps and then symlink the /opt/blender/blender executable to /usr/local/bin/blender. Configuration Surprisingly, the default settings for Blender are fairly usable. Animation pros will create multiple alternative configurations using .blend files, so far I've stuck to the default unless making changes make it easier to follow a tutorial or howto.

Copyright 2004-2016 Philip Lembo
