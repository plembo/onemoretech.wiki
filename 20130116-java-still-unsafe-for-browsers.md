title: Java still unsafe for browsers
link: https://onemoretech.wordpress.com/2013/01/16/java-still-unsafe-for-browsers/
author: lembobro
description: 
post_id: 4062
created: 2013/01/16 22:55:25
created_gmt: 2013/01/17 02:55:25
comment_status: closed
post_name: java-still-unsafe-for-browsers
status: publish
post_type: post

# Java still unsafe for browsers

Not much to say here. Oracle [issued a patch](https://blogs.oracle.com/security/entry/security_alert_for_cve_2013) for Java 7 on Sunday (that got pushed out to clients directly and downstream from Red Hat and others over the last couple of days) but [US CERT](http://www.kb.cert.org/vuls/) is [still warning](http://www.kb.cert.org/vuls/id/625617) that it's best not to enable it in your browser _unless absolutely necessary_. 

> Oracle Security Alert CVE-2013-0422 states that Java 7 Update 11 addresses this (CVE-2013-0422) and an equally severe, but distinct vulnerability (CVE-2012-3174). Immunity [?] has indicated that only the reflection vulnerability has been fixed and that the JMX MBean vulnerability remains. Java 7u11 sets the default Java security settings to "High" so that users will be prompted before running unsigned or self-signed Java applets. Unless it is absolutely necessary to run Java in web browsers, disable it as described below, even after updating to 7u11. This will help mitigate other Java vulnerabilities that may be discovered in the future. 

[Metasploit's](http://www.metasploit.com/) founder, H.D. Moore, is just as blunt in his assessment that, given its track record so far, Oracle _is probably 2 years away from getting its Java security house in order_.

Copyright 2004-2019 Philip Lembo
