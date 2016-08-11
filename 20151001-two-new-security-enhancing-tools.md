title: Two new security enhancing tools
link: https://onemoretech.wordpress.com/2015/10/01/two-new-security-enhancing-tools/
author: phil2nc
description: 
post_id: 10158
created: 2015/10/01 11:23:07
created_gmt: 2015/10/01 15:23:07
comment_status: closed
post_name: two-new-security-enhancing-tools
status: publish
post_type: post

# Two new security enhancing tools

Well, not exactly new to a lot of folks, just to me. The [Disconnect Private Search](https://disconnect.me/) and [uBlock Origin](https://github.com/gorhill/uBlock) are now the latest additions to my short list of must-have plugins for Firefox and Chrome.  I ran across Disconnect when taking the latest [Tor Browser Bundle](https://www.torproject.org/projects/torbrowser.html.en) out for a spin. Previously Tor had used IxQuick's StartPage for its default search, but I had recently become concerned about continuing to use it after reading some statements by its U.S. spokesperson. In addition, although IxQuick had made great strides at solving some annoying issues with page redirection (such as when accessing videos), most of the denizens of Casa Lembo had already gone back to using Google. [Tor's replacement](disconnect-is-the-new-default-search-provider-on-the-tor-browser/) of StartPage with Disconnect resolved those problems for me. Switching from AdBlock Edge to uBlock Origin for my browsers wasn't nearly as exciting. The developer of AdBlock Edge had [announced in July 2015](https://bitbucket.org/adstomper/adblockedge) that he was discontinuing development of his product in favor of referring users to uBlock Origin. The most important thing you need to know about uBlock Origin before going out to install it is that it is what I'll call a "reverse-fork". Like MariaDB, which is a fork of MySQL by the original developer of MySQL, uBlock Origin is a fork of uBlock by the latter's original developer -- hence the name uBlock _Origin_, for "Original". I'll spare you the OSI 8th Layer background and simply caution that the uBlock you want is uBlock Origin by the original developer, Raymond Hill. The plugins for each product are here: **Firefox** [Disconnect Search (address bar) for Firefox](https://addons.mozilla.org/en-US/firefox/addon/disconnectsearch/) [Disconnect Search for Firefox](https://addons.mozilla.org/en-US/firefox/addon/disconnect-search/?src=ss) Note: I recommend installing both Disconnect plugins for Firefox, the first allows use of Disconnect for address bar lookups, the second provides a toolbar applet that reports search privacy related statistics. When installing the address bar plugin check off that you want Disconnect to be the new default (you can always go into the Search settings [uBlock Origin for Firefox](https://addons.mozilla.org/en-us/firefox/addon/ublock-origin/) **Chrome** [Disconnect Search for Chrome](https://chrome.google.com/webstore/detail/disconnect-search/hmobfennjmjnkdbklhcnnfbhfibedgkk?hl=en) Disconnect for Chrome presents a toolbar applet that allows you to select it as the default search for address bar lookups. This overrides whatever is already configured in Chrome's settings. [uBlock Origin for Chrome](https://chrome.google.com/webstore/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm?hl=en) The short version of how Disconnect Private Search benefits web browsers can be found in [their FAQ](https://disconnect.me/help#private-search): 

> Disconnect Private Search protects your privacy in four ways: 
> 
>   * Search queries are routed through Disconnect’s servers, which makes the queries look like they’re coming from Disconnect instead of your computer.
>   * Search engines are prevented from passing keywords to the sites you visit from search results pages.
>   * All queries are encrypted, which prevents your ISP and eavesdroppers in your network from seeing them.
>   * Disconnect doesn’t keep track of your personal information, or what you search for.

The case for uBlock Origin is also compelling, as presented in this snippet from its [Github wiki](https://github.com/gorhill/uBlock/wiki/Notes-on-media-coverage-of-uBlock-Origin): 

> uBlock is uncompromisingly pro-user interests, and as such its default installation is to block ads, trackers, malwares, etc.[1] As of writing, uBlock's default installation consists of loading into memory over 46,000 network filters and over 34,000 cosmetic filters. Such a high amount of filters will cause uBlock to block more than any of the other blockers when used with their default settings -- and as a result it's more likely web pages will load faster with uBlock.

Copyright 2004-2016 Philip Lembo
