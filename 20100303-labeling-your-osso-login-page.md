title: Labeling your OSSO login page
link: https://onemoretech.wordpress.com/2010/03/03/labeling-your-osso-login-page/
author: lembobro
description: 
post_id: 184
created: 2010/03/03 15:20:32
created_gmt: 2010/03/03 15:20:32
comment_status: open
post_name: labeling-your-osso-login-page
status: publish
post_type: post

# Labeling your OSSO login page

Just a simple little trick that may make you look like a genius to the uninitiated: sticking an environment name on your Oracle 10g AS SSO banner page.

All you have to do is edit the following file on your SSO server:

`$ORACLE_HOME/j2ee/OC4J_SECURITY/applications/sso/web/pages/header.jsp`

Right about here (starting at line 67 in an unmodified header.jsp file, new stuff in bold):

`</FONT>  
</TD>  
**<TD ALIGN=”RIGHT”>  
<div align=”right”><FONT FACE=ARIAL><strong>PRODUCTION</strong></FONT></div>  
</TD>**  
</TR>  
</TABLE>  
</DIV>  
<!– end header –>`

Copyright 2004-2019 Philip Lembo
