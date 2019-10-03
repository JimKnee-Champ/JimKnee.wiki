


Wks01- 10.0.5.100
10.0.5.0/24: network address
10.0.5.2 - default gateway
Wan net address: 10.0.17.0/24
Default Gateway out of wan, to fw:10.0.17.2
192.168.4.52 = connection between out of wan router and access to internet facing router.

System
User
Password
opnSense
root
Ch@mpl@1n!19
centos
root
Ch@mpl@1n!19
Windows
set by student
set by student


To add fw01, open actions: edit settings: set adapters to correct wan and lan, also em0 and em1
First to WAN, second to LAN-brendan
Reassign interfaces, select option 1, don't config vlans, WAN should be em0 and lan should be em1
Don't select anything unnecessary
Set interface ip address, select 2, select2 again for WAN, no dhcp, use 10.0.17.122/24, found at this link
https://docs.google.com/spreadsheets/d/1lW2oiqzIxkqnuZGS8D9r3keBFyc6Djp0AeZB-y4sfqw/edit#gid=1826410602
Set upstream gateway to 10.0.17.2
Use gateway as ipv4 name server (10.0.5.2)
No for ipv6 and dhcp, bypass ipv6,no http for gui
Select 2 and then 1 to configure the LAN ip address
Same optional refusals as last time, lan ip address is 10.0.5.2/24
No upstream gateway, no dhcp, no ipv6,no enabling dhcp, no reverting http

Config win10-brendan, using the physical/gui interface. Navigate to the ethernet adapter to make these changes
Net adapter1: LAN-brendan
Lan-brendan: 10.0.5.100,255.255.255.0, default gateway is 10.0.5.2, preferred dns of 10.0.5.2,
Rename to wks01-brendan, restart to enable

Use the wks01 station and chrome or IE or edge to access the firewall. Type 10.0.5.2 into the web browser/search bar
Navigate to fw01's IP LAN IP address … 10.0.5.2, Use the same password you used when logging into the OpnSense console, The following are screens where you need to change the default.
System Wizard: General Information
Hostname: fw1-brendan
Domain: brendan.local
System Wizard: Configure WAN Interface
RFC1918 Networks: Uncheck "Block private networks from entering via WAN"
System Wizard: Set Root Password

Up to you. If you set it you need to remember it.
test… you should now be able to ping fw01 to champlain.edu through option 8
test… workstation should also be able to ping to the internet
https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit - tells you how to add an admin account on windows, be sure not to be logged in on too many places at once to slow things down. 