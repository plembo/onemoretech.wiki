title: Autoconf, the forgotten utility
link: https://onemoretech.wordpress.com/2015/03/11/autoconf-the-forgotten-utility/
author: phil2nc
description: 
post_id: 9458
created: 2015/03/11 10:14:44
created_gmt: 2015/03/11 14:14:44
comment_status: closed
post_name: autoconf-the-forgotten-utility
status: publish
post_type: post

# Autoconf, the forgotten utility

As a sysadmin I used to take a lot about the process of building applications for granted. Now that I've "graduated" into enterprise architecture that's often hard to do. [Autoconf](https://www.gnu.org/software/autoconf/) is one little utility that was true for.  From the Introduction: 

> Autoconf is an extensible package of M4 macros that produce shell scripts to automatically configure software source code packages. These scripts can adapt the packages to many kinds of UNIX-like systems without manual user intervention. Autoconf creates a configuration script for a package from a template file that lists the operating system features that the package can use, in the form of M4 macro calls. 

Autoconf is one part of the GNU build system. Other pieces include Automake, Gnulib, and Libtool. At the end of the day, of course, everything winds up at the business end of a [make](http://www.gnu.org/software/make/) command. The work done by autoconf is in large part responsible for a successful build using make. The [Manual](https://www.gnu.org/software/autoconf/manual/index.html) for autoconf is a big document in any of its many formats (392 pages in the PDF version). That's a lot of information. Unlike much of the documentation in the open source world, it's actually quite well written, clear and contains a good number of examples. The nice thing about it is that, probably more than many other manuals, the one for autoconf provides a very thorough understanding of the software build process -- which can be invaluable for those times when things go wrong.

Copyright 2004-2016 Philip Lembo
