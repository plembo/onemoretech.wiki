title: converting documents with unoconv
link: https://onemoretech.wordpress.com/2011/10/06/converting-documents-with-unoconv/
author: lembobro
description: 
post_id: 1227
created: 2011/10/06 16:47:57
created_gmt: 2011/10/06 20:47:57
comment_status: closed
post_name: converting-documents-with-unoconv
status: publish
post_type: post

# converting documents with unoconv

If it can be read by [OpenOffice](http://www.openoffice.org) (or its more up-to-date forked cousin, [LibreOffice](http://www.libreoffice.org)), [unoconv](http://linux.die.net/man/1/unoconv) can convert it into another format -- by default pdf. That's because unoconv actually uses OpenOffice as a service to do its work.  There are a few prereqs. Most importantly, the base openoffice package, of course. Then there are these additional openoffice packages: openoffice.org-pyuno I also had these installed already, that may be installed as depends to the above: openoffice.org-headless openoffice.org-ure python-openoffice Finally, unoconv itself: unoconv If all you want to do is convert a .doc file to .pdf, use this simple syntax: 
    
    
    unoconv test.doc

Could anything be simpler? I don't think so.

Copyright 2004-2019 Philip Lembo
