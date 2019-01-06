title: Comparing lists with List::Compare
link: https://onemoretech.wordpress.com/2010/09/28/comparing-lists-with-listcompare/
author: lembobro
description: 
post_id: 121
created: 2010/09/28 11:55:18
created_gmt: 2010/09/28 11:55:18
comment_status: open
post_name: comparing-lists-with-listcompare
status: publish
post_type: post

# Comparing lists with List::Compare

Had to come up with a list of users on a medium-sized OID (Oracle Internet) directory who _were not_ in any of a particular set of LDAP groups. Check out my solution using [List::Compare](http://search.cpan.org/~jkeenan/List-Compare-0.37/lib/List/Compare.pm) for [perl](http://perl.org) after the jump.  
  
Going in I knew this would require generating a couple of lists: (a) all user entries on the directory; and (b) all uniquemembers in the subject groups. The latter would get sorted unique (using UNIX **sort -u**). Both lists would need to be trimmed of dn elements so only the RDN values remained (dn: or uniquemember: cn=exampleuser,cn=users,dc=example,dc=com to exampleuser, using [perl as a text editor](http://www.google.com/cse?cx=017549949717252601920%3Azc81fpu4vgq&ie=UTF-8&q=%22perl+as+a+text+editor%22&sa=Search&siteurl=eldapo.lembobrothers.com%2F)) and transformed to lower case (because OID makes all uniquemember dns lower case by default).

The last thing I’d need to do is actually compare the two lists. I had a vague notion about using UNIX **diff** for this, or maybe [Kartik Subbarao’s](http://kartiksubbarao.com/) [ldifdiff.pl](http://search.cpan.org/~gbarr/perl-ldap-0.33/contrib/ldifdiff.pl), but wasn’t really sure about the mechanics. Then I happened on [this article](http://www.perlmonks.org/?node_id=339812) over on [Perl Monks](http://www.perlmonks.org), describing the use of [Jim Keenan’s](http://use.perl.org/~kid51/) [List::Compare](http://search.cpan.org/~jkeenan/List-Compare-0.37/lib/List/Compare.pm) module for [perl](http://perl.org).

Here’s the code I came up with do do the job, using List::Compare’s `get_unique` method:
    
    
    #!/usr/bin/perl 
    # cmplists.pl Read in two files and compare
    # Created 9/28/10 by P Lembo
    #
    use strict;
    use List::Compare;
    	
    my $HOME = $ENV{'HOME'};
    	
    my $infile1 = "$HOME/prod_users.txt";
    my $infile2 = "$HOME/prod_grpmems.txt";
    my $outfile = "$HOME/prod_not_grpmems.txt";
    	
    open FH1, "<$infile1" or die $!;
    open FH2, "<$infile2" or die $!;
    open FH3, ">$outfile" or die $!;
    	
    my @Llist = <FH1>;
    my @Rlist = <FH2>;
    	
    my $lc = List::Compare->new(\@Llist, \@Rlist);
    	
    my @Lonly = $lc->get_unique;
    	
    foreach my $item(@Lonly) {
        print $item;
        print FH3 $item;
        
    }
    	
    close FH3;
    close FH2;
    close FH1;
    	
    __END__;

Copyright 2004-2019 Philip Lembo
