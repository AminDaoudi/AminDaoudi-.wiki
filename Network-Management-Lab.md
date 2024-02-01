In this lab, I configured SNMP services on fw01, web01 and ad01.  I also configured a network monitoring system called nmon01, where I queried my systems for SNMP properties.

In the start of the lab, i configured fw01s SNMP service by enabling SNMP on Pfsense. After doing this i restarted snmp so the system updates it. 

Then, i simply configured a vm box called nmon01 with specific ips (10.0.5.11/24) and added dns server and domain name so it is connected and able to ping. Then i installed snnp on this box.

Then I installed snmp/snmp server for web01 box

Then on server manager on mgmt01, i have already added AD01 as another server. Added snmp roles and features so snmp tools could work.


Issues I encountered.

When trying to run a nslookup for my web01 box, it kept saying unknown host. So after a while, i realised that my web01 box was not on the .local domain, so i simply changed it in my nmtui, restarted the network and then i was able to get a successfull nslookup for web01.

Everything else was working properly.