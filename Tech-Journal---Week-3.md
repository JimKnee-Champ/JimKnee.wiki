Linux stuff

Edit network settings for dhcp01, setting the network to the sys255lan. 

I powered the system off and then on after making the change. 

Launch dhcp01 console


User is root

Password to logon is Ch@mpl@1n!19

Ifconfig to see IP info

Interface name: ens192

Desired settings:

Setting
Value
IP Address and Netmask 10.0.5.3/24

Gateway 10.0.5.2

DNS 10.0.5.5

Search Domain brendan.local

Hostname dhcp01-brendan
/etc/sysconfig/network-scripts - location of interface specific settings, specifically a file named ifcfg-yourinterfacename, which is ifcfg-ens192
Cd /etc/sysconfig/network-scripts, followed by the ls command. 

Nmtui - brings up the GUI instead of the command line. Seemingly can be entered anywhere, though I did it within the network scripts folder. 
Edit connection Ens192
Set ipv4 connection to manual, change the settings to match network/above box. 
hostnamectl set-hostname yourhostnamehere, or hostnamectl set-hostname dhcp01-brendan - to change the hostname to the desired value

systemctl restart network - to restart the network and allow changes to apply

Can also change hostname in nmtui, scrolling down to edit hostname.

After all settings have been configured, type exit, and then login again, the username still being root. Password also remains unchanged, but upon successful login, the hostname and relevant info will have been changed. 


Useradd brendan

Passwd brendan

Password is bman1999

Usermoad -aG wheel brendan

Exit
Brendan
Enter password
Sudo -i, enter password again. 
This series adds you as a linux  local admin and member of the wheel group. 





how to add an A and PTR record for dhcp01 to the DNS configuration on ad01: 

Logon to ad01, navigate to dns in server manager, right click the available option (ad01brendan) and select dns manager. Go to forward lookup zone for your domain (brendan.local, not the mcds), add a new (A or AAAA record), set up as follows: dhcp01-brendan, create associated ptr record, ip address 10.0.5.3

Can remote access from the AD admin account. 

Ssh brendan@dhcp01-brendan

Man hier - manual for file system hierarchy
Cd ~
Mkdir sys255
Cd sys255
Yum install tree
Sudo yum install tree
Groups
Sudo -i - extends the length of time you can execute things as a root/admin. 
