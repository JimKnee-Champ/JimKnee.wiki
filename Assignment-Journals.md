8/29/2019
Lab 1 
LAN + Wan: wide vs local

Workstation ip: 10.0.5.100 = private ip, can't connect directly to the internet. 
172.16, 192.168 are also private
Connect to 10.0.5.0/24, the network the workstation is on
/24 = cidr notation, 24 bits reserved for the network, 255.255.255.0
Network vs host address
.255 = broadcast address, the highest possible value for a host address is reserved for the broadcast address. 
fw01-studentX = firewall, the gateway address, the router. Address = 10.0.5.2
10.0.17.1xx = router to wan connection
Wan net address: 10.0.17.0/24
Default gateway out of wan, to fwsys255: 10.0.17.2
192.168.4.52 = connection between out of wan router and access to internet facing router.
2 virtual adapters to config
Work in vsphere
AD - active directory

Vspshere relevant info in the second tab that looks like paper.
Logging in entails a seen user name, and a password which will not be visually shown. 
Vsphere needs to have the workstation (wsk) connected via LAN, browse networks to do that.

Assign LAN and WAN to specific interfaces, em0 and em1. 
Then, set interface IP addresses relative to the network itself

input only the neccessary information, reject or no any other options. 

for the VM of the workstation, configure it to have the name you want it to have, and then configure its IP settings according to the network you wish to/do belong to. 
alter IP properties of the workstation ethernet via the control panel, network and sharing center, select ethernet, properties, and then under network select ipv4. that will alow you to manually set the ip address to be used and the dns to go through. 

after that go to the ip address of your firewall via chrome, entering it into the search bar, and then configure the following settings as such:
System Wizard: General Information
Hostname: fw1-yourname
Domain: yourname.local
System Wizard:  Configure WAN Interface
RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
System Wizard:  Set Root Password










Em0: wan, a1:f1
Em1: lan
All info was inputted correctly, but due to being logged in on multiple accounts at once, it was too slow to operate. Shutting down and repowering the VM allowed the search for the 10.0.5.2 ip to function and finish the assignment. 
Tracert - h (#) (domain name) = trace the route to the domain via a maximum of (#) hops. 

confusion: the firewall itself, its interface and method of interaction, were all very perplexing to start out with. i can see why it would be constructed that way, as its needed to do so much more than just what we've accomplished so far, but it can still feel daunting to someone who doesn't know their way around it. 

