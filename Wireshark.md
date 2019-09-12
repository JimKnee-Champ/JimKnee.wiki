For a deeper look into dns
Log into admin account from wks01, using @brendan to log into domain, and #Bman9898 as password. 
192.168.4.223 is the ip for software acquisition, and it can be found specifically in the software folder. 
In run as admin command prompt, run ipconfig /flushdns

Install wireshark, accepting all prompts. 
Run wireshark on ethernet 0

For non existent site, do anything without a dot at the end, like fref_sled
For local site, fw01-brendan works
For remote site, champlain.edu works.

To find the authoritive name server for a domain, do nslookup (domain.whatever) EX: nslookup champlain.edu
