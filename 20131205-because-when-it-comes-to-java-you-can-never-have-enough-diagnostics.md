title: Because when it comes to java, you can never have enough diagnostics
link: https://onemoretech.wordpress.com/2013/12/05/because-when-it-comes-to-java-you-can-never-have-enough-diagnostics/
author: phil2nc
description: 
post_id: 6734
created: 2013/12/05 22:56:28
created_gmt: 2013/12/06 03:56:28
comment_status: closed
post_name: because-when-it-comes-to-java-you-can-never-have-enough-diagnostics
status: publish
post_type: post

# Because when it comes to java, you can never have enough diagnostics

Trying to track down what may be a memory leak in a Java app, or just some really awful misconfiguration by me. On good advice I've now added jmxremote everywhere.  In its most bare bones implementation, jmxremote gets enabled by adding the following to your JAVA_OPTS: 
    
    
    -Dcom.sun.management.jmxremote
    

This will let you launch [jconsole](http://docs.oracle.com/javase/7/docs/technotes/guides/management/jconsole.html) and other tools in a local X session (we usually use VNC to remote onto a box and launch jconsole from there) to get a good look inside a running JVM. To access from a remote workstation or server, add the following as well: 
    
    
    -Dcom.sun.management.jmxremote.port=1099
    -Dcom.sun.management.jmxremote.ssl=false
    -Dcom.sun.management.jmxremote.authenticate=false
    -Djava.rmi.server.hostname=myhost.example.com
    

Of course the above lines would be set out on the same line, separated only by a single whitespace between each term. The port shown is just for demonstration purposes, any free port above 1000 will do. The last line is actually very important on Linux systems, as Java sometimes gets confused about its home address (people often have trouble when things try to connect via the lo interface, rather than one with an actual, routable, IP address).

Copyright 2004-2019 Philip Lembo
