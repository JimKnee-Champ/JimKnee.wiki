File Permissions
Id - lists what groups you are a part of

Ssh into dhcp01 from ad01 for this

Sudo useradd (username)

Useradd bob, alice, charlie

Passwd (username) to get passwords for them

Passwd for bob: bman1999

Permissions: users are created, group created with name equal to user. Permissions are set in groups of 3, rwx, beginning with root, then current user/referenced user, then “other”

This is then mirrored in those given titles instead of being assumed. So it will go something like

Rxwr--r--  root accounting

Other is not mentioned because of the implication. 

Create group accounting:

Groupadd accounting

Usermod -aG accounting (users)  #bob and alice, not charlie

Usermod -aG (group name) (username)


Mkdir /accounting # stored in root folder

Su - (user) # logs you in as another user

Alice creates file

Alice has permissions, and alice group has permissions, but other users lack the specific permissions she has. 

X permission for directory means you can view the directory


Ls -ld: list permissions of directory and not its contents

Changing ownership of directories and groups

Ls -ld (directory)

Chgrp (groupname) (directory) 

Applies groupname to directory


Assume  chgrp accounting /accounting/

The file is now owned by the accounting group and root(which every file and directory always is, unless im mistaken). Any changes to the accounting group will result in changes for all members of the accounting group. This is kinda like functions in programming, where you can make cascading changes instead of a bunch of individual ones. 
All members of accounting now have permissions for /accounting, but they have the permissions set for the group. This may not change anything, or it may change everything.

To change group permissions

As root:

Chmod g+(desired permissions from r,w,x) (directory name)

Chmod g+w /accounting/

Chmod o(for other)-(desired permissions to be removed from r,w,x) /accounting/

Note the MINUS sign -(-)- 
R:  	4
W: 	2
X:  	1

If you want a file to be able to be edited by the users of a group, you need to change the group ownership of the file or folder or directory. 


Can also use chmod ### (filenameor directory) where each number is 1-7 for different permissions for the three different groups.  User group other

Chmod 700 would give user full permissions but deny any to the group or other.


Chgrp marketing /marketing

Chgrp fred /marketing/newproducts.txt

Chmod 774 /marketing/newproducts.txt


Chgrp management /management/

Chgrp management /management/bobreview.txt

Chmod 770 /management/bobreview.txt



Create a new user called fred and two new groups called marketing and management


Bob and Fred should be in the Marketing Group

Alice should be in the management group

Create directories /marketing and  /management

Solve the following file access control issues.

 Only the marketing group should have access to a file you create called /marketing/newproducts.txt

Bob and fred should be able to both see newproducts.txt but only Fred should be able to modify the file.

Alice is the manager.  The new file, /management/bobreview.txt should only be accessible to Alice and the management group

