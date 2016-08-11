title: Mercurial Cheat Sheet
link: https://onemoretech.wordpress.com/2013/05/17/mercurial-cheat-sheet/
author: phil2nc
description: 
post_id: 4808
created: 2013/05/17 16:02:59
created_gmt: 2013/05/17 20:02:59
comment_status: closed
post_name: mercurial-cheat-sheet
status: publish
post_type: post

# Mercurial Cheat Sheet

Another page that would rather be hosted on a wiki. These are my notes on how to do various things in [Mercurial](http://mercurial.selenic.com/).  A [Mercurial](http://mercurial.selenic.com/) cheat sheet. Written for a non-expert for non-experts. This is a work in progress. Check back later to see what's new! 

### DEALING WITH MISTAKES

For expert advice, take a look at [Finding and Fixing Mistakes](http://hgbook.red-bean.com/read/finding-and-fixing-mistakes.html), chapter 9 in [Mercurial: The Definitive Guide](http://hgbook.red-bean.com/) by Bryan O'Sullivan. To roll back an "accidental" change after a commit: 
    
    
    hg rollback
    

To undo a change to a file before you've committed: 
    
    
    hg revert filename
    

The above works with wildcards, but I wouldn't.. To back out the last changeset committed: 
    
    
    hg backout -m 'Back out this change' tip

Copyright 2004-2016 Philip Lembo
