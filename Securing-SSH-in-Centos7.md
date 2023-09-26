What I did to secure SSH was I opened the SSH configuration file sshd_config with the text editor vi(vi /etc/ssh/sshd_config).
Then, on the line PermitRootLogin, yes, I replaced the word Yes with the word No.
Then I saved the file(:q!) <---- Command to save the vi or vim file on centos7.
Finally, I restarted the service using the command systemctl restart sshd. And all was successful!