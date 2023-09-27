DHCP Relay Agent: Is a network device service that forwards DHCP client requests from one network segment to a DHCP server, located on another network segment. This is useful for large networks with multiple subnets where DHCP servers are not reachable by DHCP clients. 

DHCP Reservation: Is a feature in DHCP servers that allows you to reserve a specific IP address for specific devices based on their mac address. When it's configured, the DHCP server always assigns the reserved Ip address to the device with the same MAC address. Mostly used for things like printers or any devices that need a predictable IP address assignment.

DHCP Options: Are additional parameters that DHCP servers can provide to DHCP clients with basic network configuration information.

One issue I had in this lab was I created a file name /etc/dhcp/dhcp.config when I was suppose to edit a file called /etc/dhcp/dhcp**d**.config. I learned I should really look at what commands are correct and what files are correct. 