Vyos Commands I used for the LAB 1.1:

Setting the System Hostname:

_configure
set system host-name fw1-amin
commit
save
exit (keep exiting untill it logs you out, then sign in with the set system host name.)

Set Interfaces:

configure
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 description AMIN-DMZ
set interfaces ethernet eth2 description AMIN-LAN

Now, complete IP configuration:

set interfaces ethernet eth0 address 10.0.17.116/24
set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth2 address 172.16.150.2/24

Now after you've configured, check your work:

show interfaces

Gateway and DNS:

configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save 

Pinging:

ping google.com or ping -c1 google.com for one packet. 

Configure fw01 for NAT and DNS Forwarding on fe01:

configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save

After it is complete type: show nat source rule 10 <enter>

____

Next, tell fw01 to forward DNS requests from the DMZ interface:

set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save

Now you should be able to ping resolve DNS (ping 8.8.8.8)****


