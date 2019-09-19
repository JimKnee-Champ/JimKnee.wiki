Lab 04

All contact with the centos server, dhcp01, should be done through either Putty or ssh from ad01. 

To allow this, change the IE enhanced security config in the local server section of server manager on ad01. Set admins to off and users to on. 


Navigate to the putty website, and install the 64bit version. 

Run the putty application, which should be within the program files folder(not x86)

Enter the dhcp info into the hostname/ip address field, and the saved sessions field (dhcp01-brendan)

Dhcp passwd: bman1999

Dhcp username: brendan

Run sudo yum install dhcp

Use sudo -i to become the system admin, then open the dhcp config file with vim or nano.

nano /etc/dhcp/dhcpd.conf


Enter exactly, starting beneath the last hashtag:

Subnet 10.0.5.0 netmask 255.255.255.0 {

(tab key)option routers 10.0.5.2;

(tab key)option subnet-mask 255.255.255.0;

(tab key)option domain-name “brendan.local”;

(tab key)option domain-name-servers 10.0.5.5;

(tab key)range 10.0.5.100 10.0.5.150;

}

Ctrl +x and Y will save the changes to the document. 


Systemctl start dhcpd

Systemctl enable dhcpd (enables the service to start on boot)

The “firewall-cmd --list-all” option shows the default firewall that allows dhcpv6-client

Firewall-cmd --add-service=dhcp --permanent (output should say success)

Firewall-cmd --reload

Services when listing all should now mention dhcp

Exit twice to leave root and then putty.

Enter wks01, go to adapter settings

Select properties and then ipv4 properties

Set to obtain ip address and dns server address automatically

Should be able to see the dhcp information in the command line with ipconfig /all, specifically in the second and third 
portions of the output. 

Using putty to enter dhcp again, using the sudo cat /var/log/messages | grep wks01-brendan

Will output all the results from that file that mention the workstation. 

Using wireshark and cmd, run a capture where you release your current ip address given via dhcp, and then renew it.

Ipconfig /release releases the dhcp given ip address.

Ipconfig /renew to attempt to retrieve a new one


Changing default lease time

in nano, you edit the dhcpd.conf file, and add two lines: default-lease-time 3600
And max-lease-time 14400
