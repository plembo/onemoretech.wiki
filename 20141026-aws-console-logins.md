title: AWS Console logins
link: https://onemoretech.wordpress.com/2014/10/26/aws-console-logins/
author: phil2nc
description: 
post_id: 8738
created: 2014/10/26 18:29:31
created_gmt: 2014/10/26 22:29:31
comment_status: closed
post_name: aws-console-logins
status: publish
post_type: post

# AWS Console logins

Need to post this to keep it straight.  If you want to log in to Amazon Web Services (AWS) console as the account owner (root), go to https://console.aws.amazon.com Then provide your account ID (usually your e-mail address) and password. In the event you'd already signed in as a user on an existing account and get the screen with that account name in the "Account" field, click on the link entitled "Sign in using root account credentials." If you want to log in as a user created in the the AWS IAM console, use this url instead: 
    
    
    https://[accountname].signin.aws.amazon.com/console
    

for example, https://example.signin.aws.amazon.com/console , providing the user ID (not an e-mail address) and password assigned in IAM.

Copyright 2004-2019 Philip Lembo
