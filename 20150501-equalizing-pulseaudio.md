title: Equalizing PulseAudio
link: https://onemoretech.wordpress.com/2015/05/01/equalizing-pulseaudio/
author: phil2nc
description: 
post_id: 9637
created: 2015/05/01 17:30:43
created_gmt: 2015/05/01 21:30:43
comment_status: closed
post_name: equalizing-pulseaudio
status: publish
post_type: post

# Equalizing PulseAudio

There are two audio equalizer options for users of PulseAudio. The "hasn't been updated since 2010" [pulseaudio-equalizer](https://code.launchpad.net/~psyke83/+junk/pulseaudio-equalizer) package, and the "oh, surprise it's not really ready yet" [qpaeq](http://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/Equalizer/). On Fedora, at least, both are pretty broken and representative of the "looks good but doesn't work" philosophy too common for the Linux desktop nowadays (the very philosophy that caused me to leave Windows to begin with, and to never really give Mac a try).  I recently installed the pulseaudio-equalizer package on Fedora 21, thinking it might be nice to have the ability to, well, do equalization of my audio inputs. The rpm installed just fine, but my audio output stopped working after I fired it up and applied a preset. With qpaeq my experience was similar. The yum package manager installed the pulseaudio-qpaeq package alright, along with its dependencies. But when I ran it from a console (the package doesn't include a .desktop file for a menu item), I got an error [code language="bash" gutter="false"] There was an error connecting to pulseaudio, please make sure you have the pulseaudio dbus module loaded, exiting... [/code] Oh, so helpful. Failing to find anything about qpaeq in the Fedora doc and fora, I searched around a bit and came across [this thread](http://ubuntuforums.org/showthread.php?t=2249598) regarding using it on Ubuntu 14.04 LTS. Turns out what I needed to do first was load a couple of PulseAudio modules via the command-line (as a regular user, not as root or sudo root): [code language="bash" gutter="false"] pactl load-module module-equalizer-sink pactl load-module module-dbus-protocol [/code] After that qpaeq would run, although the presets selector was blank and didn't allow you to select anything. Basically more negative advertising for [Freedesktop.org](http://www.freedesktop.org/), where half done software gets thrown against the wall to see if it sticks. Honestly, sometimes I wonder if their budget isn't substantially underwritten by a Steve Ballmer trust -- because what they're doing is making Linux as dysfunctional as Windows. Note: In the process of exploring this I confirmed that doing a "pulseaudio -k" as root is still not a good idea (it may require you to reboot). Doing it as your logged in user isn't very wise either, because it will probably result in your having to log out and back in again.

Copyright 2004-2016 Philip Lembo
