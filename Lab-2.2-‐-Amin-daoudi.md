Deliverable 5.  Tech Journal Entry
Augment your documentation to include how to change a vyos password
If you've not done so in your SYS classes, make sure to document how to use ssh keybased authentication.  Make this happen from mgmt01 to at least web01 or log01.
Address how to log authpriv messages on linux systems
Augment your rsyslog documentation to cover the new drop in file configuration on the server as well as the changes to the web01 client to forward authentication events.
Describe how to forward authentication events from vyos to a remote syslog server
Make sure to capture any difficulties or observations as reflections



To change vyos passwd you need to type these commands:

configure

set system login user username authentication plaintext-password 'new_password'

set system login user admin authentication plaintext-password 'new_password'

commit

save

reboot then try your new passwd.

For ssh keybased authentication, I typed this command:

ssh-keygen -t rsa -b 2048 

This genererates a ssh keybased authentication.

Next:

On your fw01 type these commands for authpriv:

set system syslog host 172.16.50.5 facility authpriv level info
commit
save
Then you're done.