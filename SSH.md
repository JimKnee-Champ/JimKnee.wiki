To disable root login, edit the sshd_config folder in /etc/ssh/sshd_config
Command: nano sshd_config, while it /etc/ssh

Edit the line #PermitRootLogin yes
It should end as 

PermitRootLogin no

Specifically note the deletion of the #, and the fact that it has its own line separated by spaces from the rest. 
Restart the service with systemctl restart sshd. 

If you try to ssh in as root, it will fail. Can still use sudo when logged in as user. 
