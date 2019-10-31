Change web01(DHCP) to the sys255 lan network
Boot up
User: root
Password: Ch@mpl@n!19

Nano /etc/ssh/sshd_config
Scroll down with arrow keys, change field of #PermitRootLogin to PermitRootLogin no(note the no hashtag and lowercase no)

Nmtui, edit a connection, en192, set IP to 10.0.5.4 and above settings
Systemctl restart network
Systemctl restart sshd
Exit, then log in again and changes will have taken place
Boot ad
Enter dns manager, go into reverse lookup zones, and add a new ptr record for 10.0.5.4, setting the name to web01-brendan.brendan.local
Powershell: ssh 10.0.5.4@web01-brendan
Passwd: #Bman1999

In web01, run sudo yum install httpd, say yes
https://firewalld.org/documentation/howto/open-a-port-or-service.html
Firewall-cmd --permanent --zone=public --add-port=80/tcp (and then 443/tcp)
Run systemctl restart firewalld.service

Enter wks01, manually configure IP to be a part of the network
In DNS in AD, go to dns manager, than brendan.local in forward lookup zone, then create a new A or AAAA record, name it web01-brendan, set the ip to 10.0.5.4 and create a PTR record. Check and uncheck the ptr record after right clicking it. 
In wks01, enter web01-brendan/ into a web browser

In web01, cd to /etc/httpd/conf.d
Rm welcome.conf
Cd /var/www/html
Echo “welcome message” > index.html
Systemctl restart httpd


Sudo yum install php
Systemctl restart httpd
