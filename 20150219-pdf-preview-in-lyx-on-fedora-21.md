title: PDF preview in LyX on Fedora 21
link: https://onemoretech.wordpress.com/2015/02/19/pdf-preview-in-lyx-on-fedora-21/
author: phil2nc
description: 
post_id: 9319
created: 2015/02/19 01:10:08
created_gmt: 2015/02/19 06:10:08
comment_status: closed
post_name: pdf-preview-in-lyx-on-fedora-21
status: publish
post_type: post

# PDF preview in LyX on Fedora 21

[LyX](http://www.lyx.org/), an open source document processor front-end for [LaTeX](http://www.latex-project.org/), is a powerful writing tool. On [Fedora 21](https://getfedora.org/) the pdf preview feature needs a couple of extra packages to function.  Installing LyX and its supporting software is just a "yum install lyx" away. Although lots of LaTex "texlive" packages are loaded as dependencies, there are two needed by the pdf preview feature that still need to be installed: texlive-esint texlive-esint-type1 texlive-nomencl Note: The errors I got when I tried using the pdf preview before installing the above rpms were: LaTeX Error: File `esint.sty' not found LaTeX Error: File `nomenclsty' not found

Copyright 2004-2019 Philip Lembo
