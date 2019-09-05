Lab02
9/5/2019

Configure ad01(active directory) to be operating on the user LAN instead of a WAN. 

Launch AD01

Default config, no product key (do later) and create strong admin password

Password: #Bman9898

Send ctrl + alt + del to log in

Enable the following settings in Local Server Manager:

IP Address:  10.0.5.5

Netmask: 255.255.255.0

Gateway 10.0.5.2 (Make sure fw01 is running).

DNS 10.0.5.2

Allow PC to be discoverable if possible

UTC-5:00 US+Canada

Compname: ad01-brendan

You change these features mostly through interacting with the ethernet adapter, as with last time. 


Reboot to make features take effect.

From server manager, select manage, then add roles and features. 

Select Active Directory Domain Services(in server roles)->Add Features.  Pick Active Directory Domain Services(check the box next to it). Next prompt is in the second to last box, confirmation, and you want to select the box at the top that restarts if required. Confirm, and then install. 

This process is lengthy, it'd be a good idea to do this first when configuring a network so as to have free time to work on other aspects of setup. 

After it is finished, without notifying you it will require your input to promote the server. 

Promote, add a new forest, name it brendan.local

DSRM Password: #Bman1999

An error will show, but that is fine because this is only relevant to a local network.

Continue through the next few pages, not editing any of the information, until you get to the install process. 

Another lengthy reboot, and opportunity for optimization elsewhere. 


After reboot, go to server manager, DNS, then right click the name for your setup and select DNS manager. 

Go to forward lookup for your domain/name, just using the local version and not the one with many characters preceding it.
 
An entry exists for ad01, but not fw01. 

Right click area inside of folder, choosing create new host (A or AAAA)

Input the information for your firewall, using fw01-brendan and the firewall ip address (10.0.5.2)

Create the PTR record by clicking the box immediately beneath the input fields.

This allows hostnames to be translated to IP addresses, ie google to 8.8.8.8, but not the inverse. 


Right click reverse lookup zones, click new zone, select default information until asked about the specific zone you wish to reverse lookup, input the firewall Ip information up to the point that it lets you (10.0.5). Finish by defaulting through dialog boxes till exit. 

Right click fw01 in your local folder, and uncheck and recheck and apply the properties of the PTR pointer each time, ending with it checked and applied. 

If you wish, you can refresh to see the new sections under the reverse lookup zones folder. 


The next step is creating a named domain admin, and a non privileged named user account. 

Go back to server manager, AD DS section, right click your section and select active directory users and computers option. 
Under your users folder, add a new user by right clicking the area inside the folder and selecting the option. New > User
First name, last name, (ADM) after the full name in the full name section, separated by a space.  

Logon name should be lowercase, first.last-adm, @brendan.local

Password: #Bman9898

Not required for this user to change password on login. 

Add this user to domain admin group, right click on user, add group, search for domain and it will be one of the listed groups. 

Create another user, without adding (ADM) or adding them to the domain admin group. 

Pass: the same. 

Edit wks01 to use the dns. 

Enter the ethernet adapter, go to its properties for ipv4, and set the dns server to the newly created one at 10.0.5.5

Dns is not yet fully configured on the workstation, so some features fail, but we are able to do certain DNS conversions.
 Nslookup and ping are relevant commands. 

In workstation, edit the name, even if you already have, and the domain, via the control panel, system and security, system, and change settings in the larger section of the screen. Change name to wks-firstname, and the domain to firstname. (wks-brendan, domain: brendan)

Enter admin information that you should be prompted for. 

After this, restart the workstation. 
