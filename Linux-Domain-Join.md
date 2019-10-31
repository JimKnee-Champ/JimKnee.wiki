On web01:
sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd
realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
realm list

Realm join --user=brendan.mckenna-adm@brendan.local brendan.local
Realm list
From here on out, you can ssh to the web01 server from ad using @web01, and can do so using named accounts(like alice and bob)
