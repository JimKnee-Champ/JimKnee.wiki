Server core/Remote administration tools
On ad02, select group policy management
Go to domains > brendan.local > sys255 > groups
Right click the white field, then select create a New GPO and link it here, name it after the S drive (S Drive)
Right click the GPO, select edit, navigate to User Configuration -> Preferences -> Windows Settings -> Drive Maps
Right click drive maps, select new drive, will be taken to new drive properties
From the drop down bar at the top, select create (started at update for me)
I assume he means the C drive and not the S drive, as these computers do not have S drives
Location: \\fs01-brendan\Sales
Use: S
Show this drive and show all drives
Check reconnect box near location/drive letter
Swap to common tab, check run in logged on user’s security context
Go to Common > Item-level targeting > New item > Security group
Add Sales-Users, select primary group
Apply and ok


Turn on network and file sharing

Log in to alice@brendan.local
Run cmd
Gpresult /r
