* Install dependencies

`yum install -y samba samba-commons samba-client cups-libs`

* Create directory to share

`mkdir -p /home/sambashare -m 775`

* Create group for samba users

`groupadd sambausers`

* Create and add some members to samba group

`useradd samba1 -G sambausers`

`useradd samba2 -G sambausers`

* Create samba passwords for samba users:

`smbpasswd -a samba1`

`smbpasswd -a samba2`

* Change owner of shared folder to samba users group:

`chgrp -R sambausers /home/sambashare`

* Grant everybody RWX access (note: this is not a security flaw, you can set proper permissions for the share in samba conf)

`chmod -R 777 /home/sambashare`

* Install semanage:

`yum -y install policycoreutils-python`

* SELinux configuration

`chcon -R -t samba_share_t /home/sambashare/`

`semanage fcontext -a -t samba_share_t /home/sambashare/`

`setsebool -P samba_enable_home_dirs on`

* Samba configuration: backup existing configuration (with preserve flag):

`cp -p /etc/samba/smb.conf /etc/samba/smb.conf.backup`

* Edit samba conf:

`vi /etc/samba/smb.conf`


> [sambashare] 
>
> comment = shared-directory
>
> path = /home/sambashare
>
> public = no
>
> valid users = @staff
>
> writable = yes
>
> browseable = yes
>
> create mask = 0755

* Extra stuff (but not always necessary).

> interfaces = lo eth0 eth1 192.168.56.0/24

> hosts allow = 127. 192.168.56.

> workgroup = MYGROUP

* Make sure /etc/services contains:

> netbios-ns 137/tcp # netbios name service
> 
> netbios-ns 137/udp # netbios name service
> 
> netbios-dgm 138/tcp # netbios datagram service
> 
> netbios-dgm 138/udp # netbios datagram service
> 
> netbios-ssn 139/udp # netbios session service
> 
> netbios-ssn 139/udp # netbios session service

* IPTables configuration: Open TCP ports 137, 138, 139, 445 

`vi /etc/sysconfig/iptables`

> -A INPUT -s 192.168.56.0/24 -m state --state NEW -p tcp --dport 137 -j ACCEPT
>
> -A INPUT -s 192.168.56.0/24 -m state --state NEW -p tcp --dport 138 -j ACCEPT
>
> -A INPUT -s 192.168.56.0/24 -m state --state NEW -p tcp --dport 139 -j ACCEPT
>
>-A INPUT -s 192.168.56.0/24 -m state --state NEW -p tcp --dport 445 -j ACCEPT

`/etc/init.d/iptables restart`

`iptables -nL`

* Restart SMB and NMB services

`/etc/init.d/smb start`

`/etc/init.d/nmb start`

* Start both services on system startup:

`chkconfig smb on`

`chkconfig nmb on`

* Connect from windows in run:

`\\ip\`

* Connect form Linux:

`smbclient //ip-samba-server/sharedDirectory -U username`

* Mount on linux:

`mount -t cifs //samba-server-ipaddress/shared-directory-name -o username=USERNAME /mnt/`

http://sharadchhetri.com/2013/02/17/how-to-install-and-configure-samba-server-in-centos-6/