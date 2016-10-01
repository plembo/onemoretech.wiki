# Cacti Total Bandwidth

There are a lot of links on the Internet that purport to give a solution to a simple problem: Graphing total bandwidth consumed in Cacti. The problem is that most of those links are to solutions that are either: outdated, too clever by half or simply incomprehensible mostly due to their cryptic nature.

After trying a couple of plugins and a recommended template I discovered that most unofficial plugins are incompatible with the latest version of Cacti that I have (currently v0.88). They not only don't work, but they break some of the shipping features of Cacti core.

After searching for days, I finally found one post that gave me a clue:

http://serverfault.com/questions/359918/how-to-add-total-to-cacti-graph

After reading it and then some experimentation, I came up with this recipe:

1\. Graph Templates... check "Interface - Traffic (bits/sec, Total Bandwidth)" and then Duplicate.
2\. Edit template to rename:
```   Name: Interface - Total Bandwidth Consumed
   Title: [host_description - Total Bandwidth Consumed
```
3\. Click "Add" on taskbar at top.
4\. Fill in fields as follows:
```
   Data Source: None
   Color: None
   Opacity: Grayed out
   Graph Item Type: GPRINT
   Consolidation Function: AVERAGE
   CDEF Function: Total All Data Sources
   Value: blank
   GPRINT Type: Normal
   Text Format: Total Amount
   Insert Hard Return: checked
```
5\. Click "Create".
6\. New Graphs... Graph Templates
    Create: Interface - Total Bandwidth Consumed
    "Create"
7\. Graph Management... Interface - Total Bandwidth Consumed. Configure data sources:
```
   Inbound Data Source: yourgatewayinterface* (traffic_in)
   Outbound Data Source: yourgatewayinterface (traffic_out)
```
8\. Check Graphs.

*On my Mikrotik router the factory settings name this "ether1-gateway".
