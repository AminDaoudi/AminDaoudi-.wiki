This lab, I set the correct date for EST time on virual machine's rw01, web01 and log01. 

For ubuntu Commands: date
logger -t test whattimeisit
sudo cat /var/log/syslg | grep whattimeisit

Centos7: 
logger -t test timeloneweb01
sudo cat /var/log/messages | grep timelonweb01

systemctl restart rsyslog

Type same commands again. Those work for both web01 and log01. 