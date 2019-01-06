title: pdfshuffler
link: https://onemoretech.wordpress.com/2012/03/10/pdfshuffler/
author: lembobro
description: 
post_id: 2322
created: 2012/03/10 16:19:02
created_gmt: 2012/03/10 20:19:02
comment_status: closed
post_name: pdfshuffler
status: publish
post_type: post

# pdfshuffler

[PDF-Shuffler](http://sourceforge.net/projects/pdfshuffler/) looks pretty interesting. Just installed. Read on for my fancy dependency tree footwork. 

> PDF-Shuffler is a small python-gtk application, which helps the user to merge or split pdf documents and rotate, crop and rearrange their pages using an interactive and intuitive graphical interface. It is a frontend for python-pyPdf.

Because the pdfshuffler package showed up on an EPEL search from a Scientific Linux 6 machine, you'd think all the dependencies would be covered. No such luck. Turns out that pypoppler for RHEL 6 is a dependency, but unlike pdfshuffler, isn't in the stable EPEL repo. It's only in testing. To get around this I temporarily enabled epel-testing.repo to install that package and then was able to get pdfshuffler up and running.

Copyright 2004-2019 Philip Lembo
