For configuring rsyslog services, i first allowed UDP and TCP 514 for syslog traffic permanently: 

sudo firewall-cmd --state  (firewall status)
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --reload
sudo systemctl enable firewalld (incase it is not enabled)
sudo firewall-cmd --list-all   (displays all active firewall rules witch should include 514 tcp/udp)

Modify the file /etc/rsyslog.conf  : 
right under #Provides UDP syslog reception, just delete the number sign and add a dollar sign to replace it. 
right under #Provides TCP syslog reception, do the same thing.

systemctl reset firewalld (incase it doesn't work)

Then we will check to see if rsyslog is listening:

netstat -tupan | grep 514

If that works then everything went well!

