1.) Would like to become strong with PowerShell and type fluently and learn more code.
2.) Get a better understanding of being a Server Manager and learn better problem solving skills.
3.) Better Understanding of all kinds of configurations throughout all VMs. 

In This lab, first, I configured VMS, mgmt01, ad01, wks01 and fw01. Gave them IP addresses and gave them connection using pfsense.
Added A records and PTR records for each VM on my management virtual machine. 
Successful Pings and Successful NsLookup.

Issues I had: 

Adding my ad01 to mgmt01 server manager.
Was using local domain and not my own domain with admin abilities. 
sconfig wasn't working so I manually added IP address and DNS server IP.
